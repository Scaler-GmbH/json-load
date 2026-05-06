# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
JSON Load is a Deno-based JSON ETL pipeline tool. See `README.md` for full documentation.

### Runtime requirements
- **Deno 1.x** (the codebase uses `window` global which is not available in Deno 2.x; use Deno 1.46.x)
- **Redis** on `127.0.0.1:6379` (required; app exits if unavailable)

### Running the application
```
cd src
deno run --allow-read --allow-write --allow-net --allow-env --allow-run jsonload.js --dataset=DATASET_NAME
```
Edit `src/config.js` to define datasets, inputs, filters, and outputs before running. The `stdout` output is the simplest for testing (no external services needed).

### Key gotchas
- **Deno version**: Must use Deno 1.x. Deno 2.x removed the `window` global and will crash on startup with `ReferenceError: window is not defined`.
- **Redis must be running** before starting the app. Start with `redis-server --daemonize yes`.
- **File input path**: The configured `datasets.*.inputs.file.path` directory must exist and be readable, or the app will exit.
- **Log directory**: If file logging is configured (default: `/var/log/jsonload/`), that directory must exist or be creatable.
- **No package manager**: All dependencies are fetched via Deno URL imports — there are no lockfiles or `node_modules`.
- **No linter/test suite**: The repository does not include a linter configuration or automated test suite.
