# N-X from scratch (dpT, Asimov, PoissonLLH)

Contribution of a group X to the cross-section uncertainty:
sigma_X = sqrt(sigma_all^2 - sigma_noX^2), per bin. Stat-only = `noSyst`; syst-only = sqrt(all^2 - stat^2).
Run on the GPVM, from `configs/`, inside tmux, with the GUNDAM environment loaded.

## 0. Prerequisites
- Config changes made locally, committed, and pulled on the GPVM.
- G4 covariances built (`Configs_ParameterSet/G4/README_G4_workflow.md`), so `Configs_ParameterSet/G4/outputs/output_CovMat_G4*.root` exist.
- Each N-X config points to `Configs_ParameterSetList/parameterSetList_true_dpT_NX_<tag>.yaml`: the main list with group X removed.
  The fitter and CalcXSec configs of the same tag must use the same list.

## 1. Run (fit + extraction, all tags)
`--TurnRecoOnlyOff` is required in every `gundamCalcXsec` call: it fixes the G4/TrackSplit/Detector sets at their prior, as Howard and Kiyoung do.

```bash
( set -e
  cd /exp/icarus/app/users/rvizarr/gundam-icarus/configs
  R=RunConfigs/dpT/Asimov_Containment_NminusX
  mkdir -p nminusx_logs
  echo "== all syst: fit ($(date +%H:%M))"
  gundamFitter -c RunConfigs/dpT/Asimov_Containment/config_Fitter_FakeData_dpT.yaml -o asimov_dpT_containment.root -a > nminusx_logs/allSyst_fit.log 2>&1
  echo "== all syst: xsec ($(date +%H:%M))"
  gundamCalcXsec -c RunConfigs/dpT/Asimov/config_CalcXSec_FakeData_dpT.yaml -f asimov_dpT_containment.root -n 10000 \
    -o asimov_XSec_dpT_containment_recoOff_poisson.root --use-bf-as-xsec --TurnRecoOnlyOff > nminusx_logs/allSyst_xsec.log 2>&1
  for t in noDet noFlux noXsecSignal noXsecBkgd noG4 noSyst; do
    echo "== $t: fit ($(date +%H:%M))"
    gundamFitter -c $R/config_Fitter_${t}_dpT.yaml -o asimov_dpT_containment_${t}_poisson.root -a > nminusx_logs/${t}_fit.log 2>&1
    echo "== $t: xsec ($(date +%H:%M))"
    gundamCalcXsec -c $R/config_CalcXSec_${t}_dpT.yaml -f asimov_dpT_containment_${t}_poisson.root -n 10000 \
      -o asimov_XSec_dpT_containment_${t}_recoOff_poisson.root --use-bf-as-xsec --TurnRecoOnlyOff > nminusx_logs/${t}_xsec.log 2>&1
  done
  echo "== done ($(date +%H:%M))"
)
```

## 2. Check the outputs
(python snippet: prints each file's flag and G4 sets; noG4 and noSyst should list none)

## 3. Plot
Copy the `asimov_XSec_dpT_containment*_recoOff_poisson.root` files to
`ICARUS_CC0pi_GUNDAM/data/XSection/dpT/Asimov_Containment/` on the Mac, then run the N-X cell of
`gundam-icarus/Notebooks/dpT/Asimov_Containment_Studies.ipynb`.

```bash
scp -o ServerAliveInterval=30 -o ServerAliveCountMax=10 "rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_XSec_dpT_containment*_recoOff_poisson.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/Asimov_Containment/"
```