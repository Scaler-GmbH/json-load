# JSON Load

JSON Load is a **[Deno](https://deno.land/)** application for building **JSON-centric ETL pipelines**. It watches directories for **gzipped JSON** files, queues and chunks records, applies **ordered filter plugins**, and emits batches to **output plugins**. The design borrows ideas from routers like **[Vector](https://vector.dev/)** and **[Fluent Bit](https://fluentbit.io/)**, but it is tuned for **many discrete files on disk** (bulk load) rather than tailing a few rotating logs.

Redis backs **processed-file bookkeeping** (and buffering metadata), **`inotify`** drives detection of newly eligible files, and a **modular plugin system** separates **inputs**, **filters**, and **outputs** so you can extend behavior without rewriting the core.

## Primary use case

Bulk **load**, **transform**, and **ship** gzipped JSON into systems such as **[ClickHouse](https://clickhouse.com/)**. With the bundled file input, already processed paths are skipped; new files are queued. You can throttle how many files are read at once to reduce pressure on OS limits (“max open files”).

## Core features

- Pluggable **input**, **filter**, and **output** modules (`src/modules/`).
- **Load once**, fan out to **multiple outputs** per dataset.
- Linux **`inotify`** for new-file discovery.
- **Chunking**, **flush intervals**, and **paced file reads**.
- Optional **checksum** filter for hashed row identifiers and lightweight de-duplication scaffolding.
- **Vanilla JavaScript** on the Deno runtime (external deps loaded from `deno.land/std` where used).

## Requirements

- **Deno** 1.32.4 or newer (recommended).
- A **Redis** server (required for coordination / queues).
- **ClickHouse** (only if you use the ClickHouse output plugin).

## Quick start

1. Clone the repository.
2. Edit **`src/config.js`** for Redis, logging, and your dataset definitions (see below).
3. From the repo root, run Deno against **`src/jsonload.js`**:

```bash
deno run --allow-read --allow-write --allow-net --allow-env --allow-run src/jsonload.js --dataset=MY_CUSTOM_DATASET
```

Use a comma-separated list for multiple datasets (e.g. `DATASET_A,DATASET_B`). Use `--help` for flags.

Optional: compile a standalone binary with [Deno’s compile options](https://docs.deno.com/runtime/manual/tools/compiler) once your permissions and imports are finalized.

---

## Concepts

### Datasets

A **dataset** is a labeled stream of records from one logical source—for example JSON logs under `/var/log/my-json-logs/*.json.gz`. Each dataset declares its inputs, filters, and outputs in `src/config.js`.

### Inputs

Input modules supply JSON records to the pipeline. The built-in **`file`** input walks a configured directory (recursively), respects prior processing state, and pushes batches toward filters via `sendToFilters`.

#### Adding an input plugin

Each input is invoked **per dataset**. Export `start(dataset)` and forward records using `sendToFilters`:

```javascript
import { sendToFilters } from "../../filter.js";

export async function start(dataset) {
  const myStaticRecords = [{ foo: "bar" }, { bar: "foo" }];
  await sendToFilters(dataset, myStaticRecords);
}
```

Place new inputs under `src/modules/inputs/` and register usage in config.

### Filters

Filters are async functions that transform batches of records. They run **in config order**.

| Filter           | Description | Example config |
|------------------|-------------|----------------|
| `select`         | Keep only listed paths (supports dotted keys). | `select: ['key', 'key.subkey']` |
| `drop`           | Remove listed paths. | `drop: ['key', 'key.subkey']` |
| `replacevalue`   | Map existing values under a key to new values. | `replacevalue: [{ key: { lookup: "newvalue" } }, { 'key2.subkey': { a: "b" } }]` |
| `checksum`       | Add a SHA-256 of each record under a chosen field (IDs / dedup helpers). | `checksum: "my_id"` |

#### Adding a filter plugin

Create a file under `src/modules/filters/` exporting:

```javascript
export async function filter(params, records) {
  for (const record of records) {
    record.foo = "bar";
  }
  return records;
}
```

`params` are the subtree from `config.datasets.<NAME>.filters` for your filter name.

### Outputs

Outputs are the final sinks for finalized batches. Included outputs: **`file`**, **`http`**, **`clickhouse`**, **`stdout`**.

#### Adding an output plugin

Add `src/modules/outputs/<name>.js` exporting `emit(dataset, data)` and wire `<name>` under `datasets.<DATASET>.outputs` in config.

---

## Configuration

Global and per-dataset options live in **`src/config.js`**. High-level knobs include:

| Key | Description | Required | Default |
|-----|-------------|----------|---------|
| `flushIntervalMS` | Minimum wait between flushing chunks to outputs (milliseconds). | No | `10` |
| `logging.file.*` | Path, level, rotation, format for log files. | Path required for file logging | See `src/config.js` |
| `logging.console.*` | Level and format for stdout logging. | No | Debug / default format |
| `redis.*` | Host, port, auth, DB for Redis. | Host required | Port `6379` |
| `datasets.<NAME>.inputs.file.readMaxNumberOfFiles` | Cap concurrent files read per sweep. | No | sensible default in code |
| `datasets.<NAME>.inputs.file.path` | Root directory for ingestion (recursive). | Yes | — |
| `datasets.<NAME>.outputs.<MODULE>.chunkSize` | Aim to buffer at least this much before emitting. | No | plugin defaults |
| `datasets.<NAME>.outputs.<MODULE>.flushIntervalMS` | Emit if this many milliseconds elapsed even if chunk size not reached. | No | inherits / plugin |

### Example dataset block

Each output should usually set **`chunkSize`** and **`flushIntervalMS`** explicitly for predictable batching:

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
        url: "https://example.com/accepts-json",
        headers: { "X-Example": "value" },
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

---

## Limitations

- Currently only one **bundled input** specializes in **local gzipped JSON files** via the file watcher.
- For general **observability** tailing at very high throughput, Vector / Fluent Bit may be a better default; JSON Load favors **many files** landed in bulk and **controlled replay / skip** semantics.

## License

This project is released under the [MIT License](LICENSE).
