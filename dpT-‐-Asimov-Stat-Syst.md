# Stat+Syst Toy Ensemble Study

Coverage check for the GUNDAM fit. Throws nuisance parameters from the prior covariance and Poisson-fluctuates each reco bin around the Asimov prediction, fits, and repeats $N$ times. Compares the resulting $\chi^2$ distribution against $\chi^2_k$ with $k = N_{\text{bins}} - N_{\text{free params}}$.

Each toy = one `gundamFitter` invocation with `--toy <seed>`. Seeds are independent, so the ensemble is built by submitting $N$ jobs to the grid and post-processing per-toy ROOT files into a single summary table.

---

## Prerequisites

On `icarusgpvmXX`, in a tmux session and the SL7 jobsub container:

```bash
tmux new -s toys
cd /exp/icarus/app/users/rvizarr/gundam-icarus
sh /exp/$(id -ng)/data/users/vito/podman/start_SL7dev_jsl.sh
source /cvmfs/icarus.opensciencegrid.org/products/icarus/setup_icarus.sh
htgettoken -a htvaultprod.fnal.gov --vaulttokenttl=1d --vaulttokenminttl=12h -i icarus
```

---

## Files in this directory

- `grid_executable.sh` — wrapper that runs one toy on a worker node. Rewrites `dataSetList` paths to xrootd at runtime so the repo configs stay clean.
- `Submit_GUNDAM.py` — builds the `jobsub_submit` command; toggle `DoSUBMIT` to fire.

---

## Step 1 — Stage everything to `/pnfs` (once)

Worker nodes can't see `/exp/icarus/...`, so GUNDAM, configs, and any input ROOT files must live on `/pnfs`.

### GUNDAM install + configs (rebuild when either changes)

```bash
cd /exp/icarus/app/users/rvizarr/gundam-icarus

tar cf ~/local_gundam.tar -C GUNDAM-1.9.X/Install .
tar cf ~/local_config.tar -C configs .

ifdh cp -f ~/local_gundam.tar /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/tars/local_gundam.tar
ifdh cp -f ~/local_config.tar /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/tars/local_config.tar
```

### Input ROOT file (one-time, unless reproduced)

```bash
mkdir -p /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/inputs
ifdh cp /exp/icarus/data/users/rvizarr/medulla/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam_withPCA.root \
        /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/inputs/icarus_numi_numu_mc_onbeam_offbeam_syst_gundam_withPCA.root
```

Verify all three landed:
```bash
ifdh ls /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/tars/
ifdh ls /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/inputs/
```

### Why the wrapper rewrites paths

The repo `dataSetListConfig_Asimov.yaml` references the input file by `/exp/icarus/...` path. That works on the GPVM but not on the worker. Rather than maintain two versions of the config, `grid_executable.sh` runs `sed` on the untarred copy at the start of each job, swapping the `/exp/` path for the xrootd URL. The repo stays untouched.

---

## Step 2 — Test job (1 toy)

In `Submit_GUNDAM.py`, set `NToys = 1` and `DoSUBMIT = False` to preview:

```bash
python3 Submit_GUNDAM.py
```

Confirm the printed command looks right. Then flip `DoSUBMIT = True` and submit:

```bash
python3 Submit_GUNDAM.py
```

Monitor:

```bash
jobsub_q -G icarus --user rvizarr
```

Once the job leaves the queue, verify:

```bash
# Output file should be on the order of MB (not KB — that's a stub from a silent failure)
ifdh ls -l /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/output/

# Fetch log if anything looks wrong
jobsub_fetchlog -G icarus --jobid <JOBID>
```

Open the output file with the post-processing snippet (Step 5) and confirm `fitConverged = True` and the LLH values are sensible.

---

## Step 3 — Timing batch (50 toys)

`NToys = 50`, `DoSUBMIT = True`, submit. After completion:

```bash
ifdh ls /pnfs/icarus/scratch/users/rvizarr/toy_ensemble/output/ | wc -l
```

Should be 50. Missing files came from failed jobs — fetch their logs to diagnose.

---

## Step 4 — Production batch (1000 toys)

`NToys = 1000`, `DoSUBMIT = True`, submit. Re-running is safe: if some seeds failed, resubmit only the missing range with `--offset` and a smaller `NToys`.

---

## Step 5 — Post-processing

Per-toy ROOT file → single summary CSV. No `hadd`; just read the scalars.

```python
import uproot, pandas as pd, glob

PROD = "<path to output dir>"
files = sorted(glob.glob(f"{PROD}/output_Fitter_Toy_*.root"))
print(f"Found {len(files)} files")

rows = []
for path in files:
    try:
        a = uproot.open(path)["FitterEngine/postFit/bestFitStats"].arrays(library="np")
        rows.append({
            "seed":          int(a["toyIndex"][0]),
            "converged":     bool(a["fitConverged"][0]),
            "fit_status":    int(a["fitStatusCode"][0]),
            "cov_status":    int(a["covStatusCode"][0]),
            "edm":           float(a["edmBestFit"][0]),
            "ndof":          int(a["nbDegreeOfFreedom"][0]),
            "llh_total":     float(a["totalLikelihoodAtBestFit"][0]),
            "llh_stat":      float(a["statLikelihoodAtBestFit"][0]),
            "llh_penalty":   float(a["penaltyLikelihoodAtBestFit"][0]),
            "llh_stat_sig":  float(a["selection_reco_dpT"][0][0]),
            "llh_stat_side": float(a["sideband_reco_dpT"][0][0]),
            "llh_pen_tmpl":  float(a["Template_Parameter_true_dpT_lp_genie"][0][0]),
            "llh_pen_xsec":  float(a["Cross_section_Systematics"][0][0]),
            "llh_pen_flux":  float(a["Multisigma_Flux_Systematics"][0][0]),
            "llh_pen_det":   float(a["Detector_Systematics"][0][0]),
        })
    except Exception as e:
        print(f"FAILED {path}: {e}")

df = pd.DataFrame(rows)
df.to_csv("toys_summary.csv", index=False)
print(f"{len(df)} toys; {(~df['converged']).sum()} non-converged")
```

In each per-toy ROOT file, the relevant tree is `FitterEngine/postFit/bestFitStats`. Scalars hold the LLH values and fit status; the void branches hold `[0] = sum for that sample/group` followed by per-bin (samples) or post-fit parameter values (groups).

---

## Step 6 — Diagnostic plots

From `toys_summary.csv`:

1. $\chi^2_{\text{total}}$ histogram overlaid with $\chi^2_k$, $k = $ `ndof`.
2. $\chi^2_{\text{stat}}$ and $\chi^2_{\text{penalty}}$ histograms separately, each with its expected curve.
3. Toy pulls per nuisance parameter: $(\theta^{\text{post}} - \theta^{\text{thrown}})/\sigma^{\text{post}}$ — fit each with a Gaussian; report mean and width.
4. Template parameter distributions per truth bin: mean near unity, RMS comparable to the per-bin uncertainty.
5. Failure rate and parameter-space location of failed toys (`converged == False`).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Output file is ~70 KB (stub) | `gundamFitter` crashed; wrapper masked the exit code | Confirm `set -e -o pipefail` in wrapper and `2>&1 \| tee log.log` on the gundamFitter line |
| `DataDispenser.cpp: Invalid file` | Worker can't read an input ROOT file | Stage the file to `/pnfs/icarus/scratch/.../inputs/` and confirm the wrapper's `sed` line points at it |
| Job dies immediately | `spack load` hash mismatch | Check Spack view; update hashes in `grid_executable.sh` |
| `gundamFitter: command not found` | `Install/gundam/bin` not on `PATH` | Verify tar contents include `gundam/` at top level |
| `ifdh cp` to `/pnfs` fails on output | Token expired or `/pnfs` directory missing | `htgettoken` again; `ifdh mkdir_p` the destination |
| Many jobs held, no progress | Memory or disk too low | Bump `--memory` / `--disk` in `Submit_GUNDAM.py` |
| All toys give identical results | Seed not being passed | Check `$PROCESS` and `--offset` handling in wrapper |

---

## Directory layout on `/pnfs`

```
/pnfs/icarus/scratch/users/rvizarr/toy_ensemble/
├── tars/
│   ├── local_gundam.tar
│   └── local_config.tar
├── inputs/
│   └── icarus_numi_numu_mc_onbeam_offbeam_syst_gundam_withPCA.root
└── output/
    └── output_Fitter_Toy_<N>.root
```