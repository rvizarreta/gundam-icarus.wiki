### FITTER
```bash
gundamFitter -c RunConfigs/dpT/Asimov/config_Fitter_FakeData_dpT.yaml -o asimov_dpT.root -a
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/Asimov"
```

### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dpT/Asimov/config_CalcXSec_FakeData_dpT.yaml -f asimov_dpT.root -n 10000 -o asimov_XSec_dpT.root --use-bf-as-xsec
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_XSec_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/Asimov"
```

### TOY GENERATOR ASIMOV PREFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/Asimov/config_ToyGenerator_FakeData_dpT.yaml \
-f asimov_dpT.root \
-o prefit_asimov_dpT.root \
-s 1  -t 8 \
--use-prefit \
--use-data-entry Asimov \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_asimov_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/Asimov"
```

### TOY GENERATOR ASIMOV POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/Asimov/config_ToyGenerator_FakeData_dpT.yaml \
-f asimov_dpT.root \
-o postfit_asimov_dpT.root \
-s 1  -t 8 \
--use-bf \
--use-data-entry Asimov \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_asimov_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/Asimov"
```