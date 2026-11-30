# Results

Summaries of the campaigns behind the paper, produced by `testbed/analysis/analyze.py`
from the raw run directories (about 400 MB, not included).

| Files | Campaign |
|---|---|
| `main-summary.csv`, `main-aggregate.csv` | main evaluation, 10 runs each: `vanilla` (stock Kubernetes), `node` (node failover only) and `full` under six faults, plus `full-norelay` (relay disabled) with both links cut |
| `profile-edge-*.csv` | full system with delay and a lossy wireless-like backup link |
| `sweep-d1-*.csv`, `sweep-d4-*.csv` | probe interval 1 s and 4 s (main campaign is 2 s) |
| `rp-strict-*.csv` | strict reverse-path filtering under 30% loss |
| `pinning-*.csv` | node CNI fault, then both links cut, with clients kept between runs (connections stay on the failover path; 5 runs) |
| `nat-default-*.csv` | kube-proxy cluster range left at the backup network's range (source NAT), primary link cut (5 runs) |
| `overhead-d*.txt` | per-node traffic, CPU and memory with no fault, for probe intervals 1, 2 and 4 s |

`*-summary.csv` has one row per run (`config,fault,rep,...`); `*-aggregate.csv` has one
row per configuration and fault. Redraw the paper's figures with:

```bash
python3 testbed/analysis/plot.py results/main-summary.csv figs
```
