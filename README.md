# JSON Load

JSON Load is a small [Deno](https://deno.land/)-based pipeline for ingesting **gzipped JSON files** from disk, transforming rows with pluggable filters, and shipping batches to one or more outputs. It is aimed at **bulk ETL** workloads (many files, stateful ingestion) rather than tailing a few rotating logs—similar in spirit to observability routers like [Vector](https://vector.dev/) and [Fluent Bit](https://fluentbit.io/), with a narrower focus on file batches and [ClickHouse](https://clickhouse.com/)-style loading.

## Usage

### Prerequisites

- [Deno](https://deno.land/) 1.32.4 or newer
- A running **Redis** server (required for file queues and “already processed” tracking)
- **ClickHouse** reachable from this machine if you use the ClickHouse output plugin

### Configure

1. Clone this repository.
2. Edit [`src/config.js`](src/config.js): set `redis`, `logging`, and at least one entry under `datasets` with `inputs`, optional `filters`, and `outputs`.
3. Point the file input at a directory of `.json.gz` files (see the table under [Configuration reference](#configuration-reference)).

### Run

From the repository root, pass a comma-separated list of dataset names that exist in `config.js`:

```bash
deno run --allow-read --allow-write --allow-net --allow-env --allow-run src/jsonload.js --dataset=MY_CUSTOM_DATASET
```

Multiple datasets:

```bash
deno run --allow-read --allow-write --allow-net --allow-env --allow-run src/jsonload.js --dataset=MY_CUSTOM_DATASET,MY_SECOND_DATASET
```

Show the built-in usage line:

```bash
deno run --allow-read --allow-write --allow-net --allow-env --allow-run src/jsonload.js --help
```

### Compile (optional)

You can produce a standalone binary with Deno’s compiler, for example:

```bash
deno compile --allow-read --allow-write --allow-net --allow-env --allow-run -o jsonload src/jsonload.js
./jsonload --dataset=MY_CUSTOM_DATASET
```

---

## What it does

- **Datasets** label a logical stream: one source (e.g. a directory of logs) and its filters and outputs.
- The bundled **file input** scans paths recursively, uses **inotify** on Linux to pick up new files, and **skips files already ingested** using Redis-backed hashes.
- **Filters** transform batches of JSON records; **outputs** receive chunked batches (file, HTTP, ClickHouse, stdout).

## Core features

- Modular **input**, **filter**, and **output** plugins
- Load-once semantics with Redis-backed deduplication and queues
- Linux inotify for newly created files
- Configurable pacing to avoid exhausting open-file limits
- Chunking and flush intervals for outputs
- Implemented in vanilla JavaScript for Deno

## Inputs

Input plugins produce JSON records for filters and outputs. The included plugin reads **gzipped JSON** from local paths.

### Adding an input plugin

Each input is invoked per dataset. Export a `start(dataset)` function and forward records with `sendToFilters`:

```javascript
import { sendToFilters } from "../../filter.js";

export async function start(dataset) {
  const myStaticRecords = [{ foo: "bar" }, { bar: "foo" }];
  await sendToFilters(dataset, myStaticRecords);
}
```

Place custom inputs under `src/modules/inputs/` and register them in `src/config.js`.

## Filters

Filters are JavaScript functions that mutate each batch of records. They run in config order.

| Filter | Description | Configuration |
|--------|-------------|----------------|
| `select` | Keep only listed fields (dot paths supported). | `select: ['key', 'key.subkey']` |
| `drop` | Remove listed fields. | `drop: ['key', 'key.subkey']` |
| `replacevalue` | Map old values to new values per key. | `replacevalue: [{ key: { lookup: "newvalue" } }]` |
| `checksum` | Add a SHA-256 of each row under a key (IDs / dedupe). | `checksum: "my_id"` |

### Adding a filter plugin

Add a file under `src/modules/filters/`:

```javascript
export async function filter(params, records) {
  for (const record of records) {
    record.foo = "bar";
  }
  return records;
}
```

## Outputs

Supported built-in outputs: **file**, **http**, **clickhouse**, **stdout**.

### Adding an output plugin

Add a file under `src/modules/outputs/` and implement `emit`:

```javascript
export async function emit(dataset, data) {
  console.log(data);
}
```

Wire it up in `src/config.js` under `datasets.<NAME>.outputs`.

## Configuration reference

Global options in `src/config.js`:

| Key | Description | Required | Default |
|-----|-------------|----------|---------|
| `flushIntervalMS` | Minimum wait between chunk flushes to outputs (ms). | No | `10` |
| `logging.file.level` | File log level. | No | `INFO` |
| `logging.file.path` | Log directory. | Yes* | — |
| `logging.file.maxBytes` | Max log file size (e.g. `10mb`). | No | `10mb` |
| `logging.file.maxBackupCount` | Rotated files to keep. | No | `10` |
| `logging.file.format` | `default` or `json`. | No | `default` |
| `logging.console.level` | Stdout log level. | No | `DEBUG` |
| `logging.console.format` | `default` or `json`. | No | `default` |
| `redis.hostname` | Redis host. | Yes* | — |
| `redis.port` | Redis port. | Yes* | `6379` |
| `redis.auth` | Redis password string. | Yes* | `""` |
| `redis.db` | Redis database index. | No | `0` |
| `datasets.<NAME>.inputs.file.readMaxNumberOfFiles` | Concurrent file reads cap. | No | `50` |
| `datasets.<NAME>.inputs.file.path` | Root directory to scan recursively. | Yes | — |
| `datasets.<NAME>.outputs.<MODULE>.chunkSize` | Target batch size before emit. | No | `10mb` |
| `datasets.<NAME>.outputs.<MODULE>.flushIntervalMS` | Max time before emit if batch not full. | No | `10` |

\*Required for the default sample layout; match your deployment.

### Example dataset block

```javascript
datasets: {
  MY_CUSTOM_DATASET: {
    inputs: {
      file: {
        readMaxNumberOfFiles: 150,
        path: "/path/to/files/",
      },
    },
    outputs: {
      clickhouse: {
        chunkSize: "150mb",
        flushIntervalMS: 30000,
        host: "localhost",
        port: 9000,
        user: "default",
        password: "abc123",
        insertQuery: "INSERT INTO ...",
      },
      http: {
        chunkSize: "300mb",
        flushIntervalMS: 30000,
        url: "https://example.com/ingest",
        headers: {
          "X-Custom-Header": "value",
        },
        backlog: {
          maxRetryCount: 5,
          maxQueueSize: "1gb",
        },
      },
    },
    filters: {
      select: ["jsonkey", "some.subkey"],
    },
  },
},
```

Configure **`chunkSize`** and **`flushIntervalMS`** on each output module so batches flush predictably.

## Limitations

- Only the **file** input ships with the repo today (gzipped JSON under a watched tree).
- Vector and Fluent Bit are stronger fits for general log tailing and high-throughput observability pipelines; JSON Load is optimized for **many discrete files** and **stateful** “already loaded” behavior.

## License

See [LICENSE](LICENSE).
