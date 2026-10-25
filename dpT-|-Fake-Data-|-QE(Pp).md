### FITTER
```bash
gundamFitter -c RunConfigs/dpT/FakeData_QE_ProtonP_Containment/config_Fitter_FakeData_QE_ProtonP_dpT.yaml -o fakeData_QE_ProtonP_dpT_containment.root
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_QE_ProtonP_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_QE_ProtonP_Containment"
```
### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dpT/FakeData_QE_ProtonP_Containment/config_CalcXSec_FakeData_QE_ProtonP_dpT.yaml -f fakeData_QE_ProtonP_dpT_containment.root -n 10000 -o fakeData_QE_ProtonP_XSec_dpT_containment.root --use-bf-as-xsec --TurnRecoOnlyOff
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_QE_ProtonP_XSec_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/FakeData_QE_ProtonP_Containment"
```
### TOY GENERATOR ASIMOV PREFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_QE_ProtonP_Containment/config_ToyGenerator_FakeData_QE_ProtonP_dpT.yaml \
-f fakeData_QE_ProtonP_dpT_containment.root \
-o prefit_fakeData_QE_ProtonP_dpT_containment.root \
-s 1  -t 8 \
--use-prefit \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_fakeData_QE_ProtonP_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_QE_ProtonP_Containment"
```
### TOY GENERATOR ASIMOV POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_QE_ProtonP_Containment/config_ToyGenerator_FakeData_QE_ProtonP_dpT.yaml \
-f fakeData_QE_ProtonP_dpT_containment.root \
-o postfit_fakeData_QE_ProtonP_dpT_containment.root \
-s 1  -t 8 \
--use-bf \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_fakeData_QE_ProtonP_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_QE_ProtonP_Containment"
```

### NOTE
Same fake-data definition as `FakeData_QE_ProtonP` (see that study's
instructions.md and `Configs_DataSetList/dataSetListConfig_FakeData_QE_ProtonP.yaml`)
-- the reweight is keyed by dataset/tree name, not by fit sample, so it
applies identically here. The only change from the combined-sample version is
`fitSampleSetConfig`, which points at the containment-split (contained/exiting)
4-sample simultaneous fit (`Configs_FitSampleSet/fitSamples_reco_dpT_containment.yaml`)
instead of the combined one. The CROSS-SECTION step reuses the base study's
CalcXSec config unchanged (it runs against the "True" dataset regardless of
which reco-level sample split produced the fit result passed in via -f),
matching the precedent set by `FakeData_QE_dpTShape_Containment_instructions.md`.
