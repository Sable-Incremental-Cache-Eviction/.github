<h1 align="center">Sable: Incremental Cache Eviction for Modern vSwitches</h1>

<p align="center">🚀 Explore Project Sable at <a href="https://sable-incremental-cache-eviction.github.io">sable-incremental-cache-eviction.github.io</a></p>

Whenever Openflow rules change, virtual switches (vSwitches) such as Open vSwitch (OVS) must iteratively revalidate their entire megaflow cache to find the stale entries. ⚡ **Sable** instead builds on Feldera's [DBSP](https://github.com/feldera/feldera) to maintain *incremental circuits* that process only the changed rules and evict exactly the cache entries they invalidate, an order of magnitude faster.

## 📦 Repositories

| | Repository | What it holds |
|---|---|---|
| 🧪 | [**Sable-Artifact-NSDI27**](https://github.com/Sable-Incremental-Cache-Eviction/Sable-Artifact-NSDI27) | The NSDI '27 artifact that reproduces the end-to-end evaluation |
| 🦀 | [**sable**](https://github.com/Sable-Incremental-Cache-Eviction/sable) | The Sable implementation in Rust, and the generators for its datasets and circuits |
| 🗂️ | [**rulesets**](https://github.com/Sable-Incremental-Cache-Eviction/rulesets) | Openflow rulesets, traffic traces, and pipeline configurations |
| 📊 | [**ggplots**](https://github.com/Sable-Incremental-Cache-Eviction/ggplots) | Notebooks that turn the experiment logs into the paper's figures |
| 🎛️ | [**ovs-orchestrator**](https://github.com/Sable-Incremental-Cache-Eviction/ovs-orchestrator) | The harness that measures OVS's revalidation time, used as our baseline |
| 🔧 | [**ovs**](https://github.com/Sable-Incremental-Cache-Eviction/ovs) | Open vSwitch with logging of every revalidation round |

## 🚀 Getting started

- 🧪 **Quick start:** reproduce the paper's end-to-end results with the [artifact](https://github.com/Sable-Incremental-Cache-Eviction/Sable-Artifact-NSDI27#readme).
- 🦀 **All experiments:** run every experiment, benchmarks included, with [Sable](https://github.com/Sable-Incremental-Cache-Eviction/sable#readme).

## 📖 Citation

```bibtex
@inproceedings{zulfiqar2027sable,
    title = {{Incremental Cache Eviction for Modern vSwitches}},
    author = {Zulfiqar, Annus and Pfaff, Ben and Antichi, Gianni and Shahbaz, Muhammad},
    booktitle = {USENIX NSDI},
    year = {2027},
}
```
