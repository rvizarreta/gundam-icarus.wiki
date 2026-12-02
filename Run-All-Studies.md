# Running `run_gundam_studies.sh`

Runs the 16 fake-data studies and the 7 real-data studies from the wiki
(`<observable> | Fake Data | <variant>` and `<observable> | Real Data`).
Each study has 4 steps: fit, cross-section extraction, prefit toys, postfit toys.

## 1. Sync the repo

Push from the laptop, then pull on the gpvm so both have the same configs:

```bash
ssh rvizarr@icarusgpvm04.fnal.gov
cd /exp/icarus/app/users/rvizarr/gundam-icarus
git pull
```

## 2. Run on the gpvm

Run inside tmux so the job survives if the connection drops:

```bash
tmux attach -t gundam          # or: tmux new -s gundam
cd /exp/icarus/app/users/rvizarr/gundam-icarus
./run_gundam_studies.sh        # everything: fake data first, then real data
```

Other options:

| Command | What it runs |
|---|---|
| `./run_gundam_studies.sh --fake` | 16 fake-data studies only |
| `./run_gundam_studies.sh --real` | 7 real-data studies only |
| `./run_gundam_studies.sh dpT_Pion dpT_RealData` | only the named studies |
| `./run_gundam_studies.sh --list` | prints the study names |

The script sets up Spack and GUNDAM by itself, so there is no need to source anything first.
Detach with `Ctrl-b d`, and reattach later with `tmux attach -t gundam`.

Real-data note: the signal region uses the 10% unblinded sample (`events/onbeam`, 2.36124e19 POT)
and the sideband uses the full unblinded sample (`events/onbeam_unblinded_full`, 2.1433e20 POT).
Both are set in `configs/Configs_DataSetList/dataSetListConfig_RealData.yaml`. The cross-section
normalization (flux x targets) must use the signal-region exposure, 2.36124e19 POT.

## 3. Check the results

The output `.root` files are written to `gundam-icarus/configs/`. The logs go to
`configs/logs_gundam_<timestamp>/`, with one log per step:

```bash
cd /exp/icarus/app/users/rvizarr/gundam-icarus/configs
cat logs_gundam_*/summary.txt       # OK / FAILED / MISSING for each step
```

- If a fit fails, the other 3 steps of that study are skipped.
- `MISSING` means a config file was not found on the gpvm (usually a missing `git pull`).

## 4. Download the results (on the laptop)

Paste this block into the Mac terminal. It defines a small helper function:

```bash
HOST=rvizarr@icarusgpvm04.fnal.gov
REMOTE=/exp/icarus/app/users/rvizarr/gundam-icarus/configs
LOCAL="/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data"

# get_study <observable> <folder> <fit file> <xsec file>
# fit + prefit + postfit -> data/Fitter/<observable>/<folder>
# xsec                   -> data/XSection/<observable>/<folder>
get_study() {
  mkdir -p "$LOCAL/Fitter/$1/$2" "$LOCAL/XSection/$1/$2"
  scp "$HOST:$REMOTE/$3" "$HOST:$REMOTE/prefit_$3" "$HOST:$REMOTE/postfit_$3" "$LOCAL/Fitter/$1/$2/"
  scp "$HOST:$REMOTE/$4" "$LOCAL/XSection/$1/$2/"
}
```

Then paste the lines for the studies you want, or paste all of them:

```bash
# ---- Fake data ----
get_study dpT             Asimov_Containment                       asimov_dpT_containment.root                        asimov_XSec_dpT_containment.root
get_study dpT             FakeData_LQCD_Containment                fakeData_LQCD_dpT_containment.root                 fakeData_LQCD_XSec_dpT_containment.root
get_study dpT             FakeData_InteractionMode_MEC_Containment fakeData_InteractionMode_MEC_dpT_containment.root  fakeData_InteractionMode_MEC_XSec_dpT_containment.root
get_study dpT             FakeData_MINERvA_Containment             fakeData_MINERvA_dpT_containment.root              fakeData_MINERvA_XSec_dpT_containment.root
get_study dpT             FakeData_Pion_Containment                fakeData_Pion_dpT_containment.root                 fakeData_Pion_XSec_dpT_containment.root
get_study dpT             FakeData_Q2_Containment                  fakeData_Q2_containment_dpT.root                   fakeData_Q2_containment_XSec_dpT.root
get_study dpT             FakeData_InteractionMode_QE_Containment  fakeData_InteractionMode_QE_dpT_containment.root   fakeData_InteractionMode_QE_XSec_dpT_containment.root
get_study dpT             FakeData_QE_dpTShape_Containment         fakeData_QE_dpTShape_dpT_containment.root          fakeData_QE_dpTShape_XSec_dpT_containment.root
get_study dpT             FakeData_QE_ProtonP_Containment          fakeData_QE_ProtonP_dpT_containment.root           fakeData_QE_ProtonP_XSec_dpT_containment.root
get_study dpT             FakeData_InteractionMode_Containment     fakeData_InteractionMode_dpT_containment.root      fakeData_InteractionMode_XSec_dpT_containment.root
get_study dpT             FakeData_RES_dpTShape_Containment        fakeData_RES_dpTShape_dpT_containment.root         fakeData_RES_dpTShape_XSec_dpT_containment.root
get_study dalphaT         Asimov_Containment                       asimov_dalphaT_containment.root                    asimov_XSec_dalphaT_containment.root
get_study dalphaT         Asimov_Containment_2D                    asimov_dalphaT_containment_2D.root                 asimov_XSec_dalphaT_containment_2D.root
get_study muon_angle      Asimov_Containment                       asimov_muon_angle_containment.root                 asimov_XSec_muon_angle_containment.root
get_study proton_momentum Asimov_Containment                       asimov_proton_momentum_containment.root            asimov_XSec_proton_momentum_containment.root
get_study opening_angle   Asimov_Containment                       asimov_opening_angle_containment.root              asimov_XSec_opening_angle_containment.root

# ---- Real data ----
get_study dpT             RealData_Containment                     real_containment_dpT.root                          real_containment_XSec_dpT.root
get_study dalphaT         RealData_Containment                     real_containment_dalphaT.root                      real_containment_XSec_dalphaT.root
get_study dpTT            RealData_Containment                     real_containment_dpTT.root                         real_containment_XSec_dpTT.root
get_study dphiT           RealData_Containment                     real_containment_dphiT.root                        real_containment_XSec_dphiT.root
get_study muon_angle      RealData_Containment                     real_containment_muon_angle.root                   real_containment_XSec_muon_angle.root
get_study proton_momentum RealData_Containment                     real_containment_proton_momentum.root              real_containment_XSec_proton_momentum.root
get_study opening_angle   RealData_Containment                     real_containment_opening_angle.root                real_containment_XSec_opening_angle.root
```

The `scp` steps need a valid Kerberos ticket on the laptop (`kinit rvizarr@FNAL.GOV`).
If a study failed on the gpvm, its `get_study` line will print a "No such file" error for
the missing files. That is fine; it just means there is nothing to download yet.
