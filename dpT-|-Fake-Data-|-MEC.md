### FITTER
```bash
gundamFitter -c RunConfigs/dpT/FakeData_InteractionMode_MEC_Containment/config_Fitter_FakeData_InteractionMode_MEC_dpT.yaml -o fakeData_InteractionMode_MEC_dpT_containment.root
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_InteractionMode_MEC_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_InteractionMode_MEC_Containment"
```
### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dpT/FakeData_InteractionMode_MEC_Containment/config_CalcXSec_FakeData_InteractionMode_MEC_dpT.yaml -f fakeData_InteractionMode_MEC_dpT_containment.root -n 10000 -o fakeData_InteractionMode_MEC_XSec_dpT_containment.root --use-bf-as-xsec --TurnRecoOnlyOff
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_InteractionMode_MEC_XSec_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/FakeData_InteractionMode_MEC_Containment"
```
### TOY GENERATOR ASIMOV PREFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_InteractionMode_MEC_Containment/config_ToyGenerator_FakeData_InteractionMode_MEC_dpT.yaml \
-f fakeData_InteractionMode_MEC_dpT_containment.root \
-o prefit_fakeData_InteractionMode_MEC_dpT_containment.root \
-s 1  -t 8 \
--use-prefit \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_fakeData_InteractionMode_MEC_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_InteractionMode_MEC_Containment"
```
### TOY GENERATOR ASIMOV POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_InteractionMode_MEC_Containment/config_ToyGenerator_FakeData_InteractionMode_MEC_dpT.yaml \
-f fakeData_InteractionMode_MEC_dpT_containment.root \
-o postfit_fakeData_InteractionMode_MEC_dpT_containment.root \
-s 1  -t 8 \
--use-bf \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_fakeData_InteractionMode_MEC_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_InteractionMode_MEC_Containment"
```
