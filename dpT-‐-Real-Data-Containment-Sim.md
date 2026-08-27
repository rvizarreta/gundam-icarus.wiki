## RealData

### FITTER
```bash
gundamFitter -c RunConfigs/dpT/RealData/config_Fitter_RealData_dpT.yaml -o real_dpT.root
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/real_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/RealData"
```

### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dpT/RealData/config_CalcXSec_RealData_dpT.yaml -f real_dpT.root -n 10000 -o real_XSec_dpT.root --use-bf-as-xsec
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/real_XSec_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/RealData"
```

### TOY GENERATOR PREFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/RealData/config_ToyGenerator_RealData_dpT.yaml \
-f real_dpT.root \
-o prefit_real_dpT.root \
-s 1  -t 8 \
--use-prefit \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_real_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/RealData"
```

### TOY GENERATOR POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/RealData/config_ToyGenerator_RealData_dpT.yaml \
-f real_dpT.root \
-o postfit_real_dpT.root \
-s 1  -t 8 \
--use-bf \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_real_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/RealData"
```

## RealData Containment

### FITTER
```bash
gundamFitter -c RunConfigs/dpT/RealData_Containment/config_Fitter_RealData_dpT.yaml -o real_containment_dpT.root
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/real_containment_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/RealData_Containment"
```

### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dpT/RealData/config_CalcXSec_RealData_dpT.yaml -f real_containment_dpT.root -n 10000 -o real_containment_XSec_dpT.root --use-bf-as-xsec
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/real_containment_XSec_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/RealData_Containment"
```

### TOY GENERATOR PREFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/RealData_Containment/config_ToyGenerator_RealData_dpT.yaml \
-f real_containment_dpT.root \
-o prefit_real_containment_dpT.root \
-s 1  -t 8 \
--use-prefit \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_real_containment_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/RealData_Containment"
```

### TOY GENERATOR POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dpT/RealData_Containment/config_ToyGenerator_RealData_dpT.yaml \
-f real_containment_dpT.root \
-o postfit_real_containment_dpT.root \
-s 1  -t 8 \
--use-bf \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_real_containment_dpT.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/RealData_Containment"
```