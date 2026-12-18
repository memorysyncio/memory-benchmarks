<p align="center">
  <a href="https://memorysync.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/memorysyncio/.github/main/assets/logo-mark-white.png">
      <img src="https://raw.githubusercontent.com/memorysyncio/.github/main/assets/logo-mark-black.png" alt="MemorySync" height="44">
    </picture>
  </a>
</p>

<h1 align="center">AI agent memory latency benchmark</h1>

<p align="center"><b>How long one memory lookup takes in SQLite, ChromaDB and the MemorySync API.</b></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/memorysyncio/memory-benchmarks?color=black" alt="License"></a>
</p>

<p align="center">
  <a href="https://docs.memorysync.io">Documentation</a> ·
  <a href="https://memorysync.io">Website</a> ·
  <a href="https://x.com/memorysyncio">X</a>
</p>

An agent that checks its memory before it answers pays for that lookup every time. This benchmark times the lookup three ways: an in-process SQLite table, an in-process ChromaDB vector store and the MemorySync API. One script runs all three, and every figure it prints comes from that run.

MemorySync's memory engine runs as a managed service. This repository is the open-source benchmark for it.

## Install

```bash
git clone https://github.com/memorysyncio/memory-benchmarks.git
cd memory-benchmarks
pip install -r requirements.txt
```

CI runs the script on Python 3.11.

## Try it

```bash
python benchmark.py
```

You don't need an account. The script creates a free evaluation key, stores five facts and times 50 lookups per backend. It prints a table and writes `results.json` and `assets/measured_latency.png`. A backend that can't run is reported as not run, never filled in.

| Option | Default | What it does |
| --- | --- | --- |
| `--iterations` | `50` | Timed lookups per backend. |
| `--skip-remote` | off | Runs only the local backends. |
| `--no-chart` | off | Skips the chart. |

Set `MEMORYSYNC_API_KEY` to use your own key, and `MEMORYSYNC_END_USER_ID` to choose the end user the five facts are stored under.

## Results

From one run of `benchmark.py`:

| Backend | p50 | p95 |
| --- | ---: | ---: |
| SQLite, in process | 0.005 ms | 0.007 ms |
| ChromaDB, in process | 512 ms | 1,360 ms |
| MemorySync, server time | 41 ms | 75 ms |
| MemorySync, round trip | 831 ms | 1,277 ms |

![Measured retrieval latency by backend, on a log scale](assets/measured_latency.png)

These numbers move. The machine and its distance to the API aren't recorded here, and a separate run with another script measured MemorySync's server time at 179 ms p50 and 980 ms p95. Run the benchmark from where your app runs before you rely on a figure.

## Method

| Backend | Data | What one lookup does |
| --- | --- | --- |
| SQLite | 500 short rows, 10 tenants | Reads one tenant's 5 newest rows through an index. No ranking by meaning. |
| ChromaDB | 100 short documents | Embeds the question locally with Chroma's default model, then runs a vector search for the top 5. |
| MemorySync | 5 facts sent to `POST /memory/add` | Calls `POST /memory/query` with `k: 5`: hybrid keyword and vector ranking for one end user. |

- SQLite and ChromaDB run in memory, and ChromaDB gets one untimed warm-up query.
- MemorySync runs over one kept-alive HTTPS connection, starting three seconds after the facts are stored.
- ChromaDB and MemorySync cycle through the same four questions.
- Server time is the `latency_ms` value in each API response. Round trip is timed by the client.
- p50 is the median and p95 is nearest-rank. Failed API calls are counted in `results.json` and left out of the timings.

## Limits

- The backends do different work on different, tiny datasets. Read the table as a shape, not a ranking.
- It measures latency only. It doesn't score recall, count tokens or check what came back.
- Server time is reported by the API itself. Round trip depends mostly on how far you are from it.
- Dependencies aren't pinned, so ChromaDB's figure can change with the version you install.

Need single-digit milliseconds on every read? Keep a local store. A hosted memory API earns its round trip when you want facts extracted from text, ranking by meaning, isolation per end user, and memory shared across machines and agents.

## Changes

Earlier versions of this README carried figures that were not measurements, including a "<50 ms" MemorySync number. They have been removed.

## Documentation and support

- Docs: [query API](https://docs.memorysync.io/api/memory/query), [quickstart](https://docs.memorysync.io/quickstart)
- Bugs and requests: [GitHub issues](https://github.com/memorysyncio/memory-benchmarks/issues)
- Email: [rafay@memorysync.io](mailto:rafay@memorysync.io)

## Contributing

Issues and pull requests are welcome. See the [contributing guide](https://github.com/memorysyncio/.github/blob/main/CONTRIBUTING.md).

## License

[MIT](LICENSE)
