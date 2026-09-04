### FITTER
```bash
gundamFitter -c RunConfigs/dpT/FakeData_QE_dpTShape/config_Fitter_FakeData_QE_dpTShape_dpT.yaml -o fakeData_QE_dpTShape_dpT.root
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_QE_dpTShape_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_QE_dpTShape"
```
### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dpT/FakeData_QE_dpTShape/config_CalcXSec_FakeData_QE_dpTShape_dpT.yaml -f fakeData_QE_dpTShape_dpT.root -n 10000 -o fakeData_QE_dpTShape_XSec_dpT.root --use-bf-as-xsec
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/fakeData_QE_dpTShape_XSec_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/FakeData_QE_dpTShape"
```
### TOY GENERATOR ASIMOV PREFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_QE_dpTShape/config_ToyGenerator_FakeData_QE_dpTShape_dpT.yaml \
-f fakeData_QE_dpTShape_dpT.root \
-o prefit_fakeData_QE_dpTShape_dpT.root \
-s 1  -t 8 \
--use-prefit \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_fakeData_QE_dpTShape_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_QE_dpTShape"
```
### TOY GENERATOR ASIMOV POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/FakeData_QE_dpTShape/config_ToyGenerator_FakeData_QE_dpTShape_dpT.yaml \
-f fakeData_QE_dpTShape_dpT.root \
-o postfit_fakeData_QE_dpTShape_dpT.root \
-s 1  -t 8 \
--use-bf \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_fakeData_QE_dpTShape_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/FakeData_QE_dpTShape"
```