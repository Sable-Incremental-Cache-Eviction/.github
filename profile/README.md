<p align="center">
  <img src="https://raw.githubusercontent.com/Sable-Incremental-Cache-Eviction/sable/main/assets/sable.png" alt="Sable: Incremental Cache Eviction" width="480"/>
</p>

<h1 align="center">Sable: Incremental Cache Eviction for Modern vSwitches</h1>

When an OpenFlow rule changes, Open vSwitch (OVS) revalidates its whole megaflow cache to find the stale entries. ⚡ **Sable** instead builds a circuit per pipeline on Feldera's [DBSP](https://github.com/feldera/feldera) that processes only the changed rules and finds exactly the cache entries they invalidate.

🚀 Explore Project Sable at [sable-vswitch.github.io](https://sable-vswitch.github.io).

## 📦 Repositories

| | Repository | What it holds |
|---|---|---|
| 🦀 | [**sable**](https://github.com/Sable-Incremental-Cache-Eviction/sable) | The Sable implementation in Rust, and the generators for its datasets and circuits |
| 🗂️ | [**rulesets**](https://github.com/Sable-Incremental-Cache-Eviction/rulesets) | OpenFlow rulesets, traffic traces and pipeline configurations |
| 📊 | [**ggplots**](https://github.com/Sable-Incremental-Cache-Eviction/ggplots) | Notebooks that turn the experiment logs into the paper's figures |
| 🧪 | [**Sable-Artifact-NSDI27**](https://github.com/Sable-Incremental-Cache-Eviction/Sable-Artifact-NSDI27) | The NSDI '27 artifact that reproduces the end-to-end evaluation |
| 🎛️ | [**ovs-orchestrator**](https://github.com/Sable-Incremental-Cache-Eviction/ovs-orchestrator) | The harness that measures OVS's revalidation time, the baseline |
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
