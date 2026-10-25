### FITTER
```bash
gundamFitter -c RunConfigs/dpT/FakeData_Pion/config_Fitter_FakeData_Pion_dpT.yaml -o fakeData_Pion_dpT.root
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_Pion_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_Pion"
```
### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dpT/FakeData_Pion_Containment/config_CalcXSec_FakeData_Pion_dpT.yaml -f fakeData_Pion_dpT.root -n 10000 -o fakeData_Pion_XSec_dpT.root --use-bf-as-xsec
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_Pion_XSec_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/FakeData_Pion"
```
### TOY GENERATOR ASIMOV PREFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_Pion/config_ToyGenerator_FakeData_Pion_dpT.yaml \
-f fakeData_Pion_dpT.root \
-o prefit_fakeData_Pion_dpT.root \
-s 1  -t 8 \
--use-prefit \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_fakeData_Pion_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_Pion"
```
### TOY GENERATOR ASIMOV POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_Pion/config_ToyGenerator_FakeData_Pion_dpT.yaml \
-f fakeData_Pion_dpT.root \
-o postfit_fakeData_Pion_dpT.root \
-s 1  -t 8 \
--use-bf \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_fakeData_Pion_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_Pion"
```