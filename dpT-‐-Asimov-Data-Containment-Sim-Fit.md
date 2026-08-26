### FITTER
gundamFitter -c RunConfigs/dpT/Asimov_Containment/config_Fitter_FakeData_dpT.yaml -o asimov_dpT_containment.root -a

scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/Asimov_Containment"

### CROSS-SECTION
gundamCalcXsec -c RunConfigs/dpT/Asimov/config_CalcXSec_FakeData_dpT.yaml -f asimov_dpT_containment.root -n 10000 -o asimov_XSec_dpT_containment.root --use-bf-as-xsec

scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_XSec_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dpT/Asimov_Containment"

### TOY GENERATOR ASIMOV PREFIT
gundamToyGenerator -c RunConfigs/dpT/Asimov_Containment/config_ToyGenerator_FakeData_dpT.yaml \
-f asimov_dpT_containment.root \
-o prefit_asimov_dpT_containment.root \
-s 1  -t 8 \
--use-prefit \
--use-data-entry Asimov \
-n 1000

scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_asimov_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/Asimov_Containment"

### TOY GENERATOR ASIMOV POSTFIT
gundamToyGenerator -c RunConfigs/dpT/Asimov_Containment/config_ToyGenerator_FakeData_dpT.yaml \
-f asimov_dpT_containment.root \
-o postfit_asimov_dpT_containment.root \
-s 1  -t 8 \
--use-bf \
--use-data-entry Asimov \
-n 1000

scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_asimov_dpT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dpT/Asimov_Containment"