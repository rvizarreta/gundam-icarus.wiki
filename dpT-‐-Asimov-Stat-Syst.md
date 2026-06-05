# Stat+Syst Toy Ensemble Study

Coverage check for the GUNDAM fit. Throws nuisance parameters from the prior covariance and Poisson-fluctuates each reco bin around the Asimov prediction, fits, and repeats N times. Compares the resulting $\chi^2$ distribution against $\chi^2_k$ with $k = N_{\text{bins}} - N_{\text{free params}}$.

## Directory layout

```
/exp/icarus/data/users/rvizarr/gundam/toy_ensemble/
├── preflight/    # 1 toy, output sanity check
├── timing/       # 50 toys, wall time + failure rate
└── production/   # 1000 toys, ensemble result
```

Create them once:

```bash
mkdir -p /exp/icarus/data/users/rvizarr/gundam/toy_ensemble/{preflight,timing,production}
```

## Running

All commands assume `cd /exp/icarus/app/users/rvizarr/gundam-icarus/configs` first. Output paths are absolute so the configs directory stays clean.

### Stage 1 — Preflight (1 toy)

```bash
gundamFitter -c RunConfigs/dpT/Asimov/config_Fitter_FakeData_dpT.yaml \
             -o /exp/icarus/data/users/rvizarr/gundam/toy_ensemble/preflight/toy_0001.root \
             -a --toy 1 \
             2>&1 | tee /exp/icarus/data/users/rvizarr/gundam/toy_ensemble/preflight/toy_0001.log
```

Verify the output ROOT file contains:
- LLH components (total, stat, penalty)
- Post-fit and thrown parameter vectors
- Fit status code
- Fluctuated reco-bin counts (should differ from Asimov)

### Stage 2 — Timing (50 toys)

```bash
for seed in $(seq 1 50); do
  gundamFitter -c RunConfigs/dpT/Asimov/config_Fitter_FakeData_dpT.yaml \
               -o /exp/icarus/data/users/rvizarr/gundam/toy_ensemble/timing/toy_$(printf '%04d' $seed).root \
               -a --toy $seed \
               2>&1 | tee /exp/icarus/data/users/rvizarr/gundam/toy_ensemble/timing/toy_$(printf '%04d' $seed).log
done
```

Record wall time per toy and count failed fits (non-converged status). Multiply by 1000 to estimate production cost.

### Stage 3 — Production (1000 toys)

Submit as grid jobs, one toy per job, seeds 1–1000. Per-job command:

```bash
gundamFitter -c RunConfigs/dpT/Asimov/config_Fitter_FakeData_dpT.yaml \
             -o /exp/icarus/data/users/rvizarr/gundam/toy_ensemble/production/toy_${SEED}.root \
             -a --toy ${SEED} \
             2>&1 | tee /exp/icarus/data/users/rvizarr/gundam/toy_ensemble/production/toy_${SEED}.log
```

## Post-processing

No `hadd`. Loop over output files, extract per-toy quantities into a summary table:

```python
import uproot, pandas as pd, glob

rows = []
for f in sorted(glob.glob("/exp/icarus/data/users/rvizarr/gundam/toy_ensemble/production/toy_*.root")):
    t = uproot.open(f)
    rows.append({
        "seed":      int(f.split("_")[-1].split(".")[0]),
        "llh_total": ...,   # fill in branch paths after preflight
        "llh_stat":  ...,
        "llh_pen":   ...,
        "status":    ...,
    })

pd.DataFrame(rows).to_csv("toys_summary.csv", index=False)
```

## Diagnostic plots

From `toys_summary.csv`:

1. $\chi^2_{\text{total}}$ histogram overlaid with $\chi^2_k$.
2. $\chi^2_{\text{stat}}$ and $\chi^2_{\text{penalty}}$ histograms separately, each with its expected curve.
3. Toy pulls per nuisance: $(\theta^{\text{post}} - \theta^{\text{thrown}})/\sigma^{\text{post}}$. Fit each with a Gaussian; report mean and width.
4. Template parameter distributions per truth bin.
5. Failure rate and parameter-space location of failed toys.