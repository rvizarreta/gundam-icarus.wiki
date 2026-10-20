### FITTER
```bash
gundamFitter -c RunConfigs/dalphaT/Asimov_Containment/config_Fitter_FakeData_dalphaT.yaml -o asimov_dalphaT_containment.root -a
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_dalphaT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dalphaT/Asimov_Containment"
```
### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dalphaT/Asimov_Containment/config_CalcXSec_FakeData_dalphaT.yaml -f asimov_dalphaT_containment.root -n 10000 -o asimov_XSec_dalphaT_containment.root --use-bf-as-xsec --TurnRecoOnlyOff
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_XSec_dalphaT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dalphaT/Asimov_Containment"
```
### TOY GENERATOR ASIMOV PREFIT
```bash
gundamToyGenerator -c RunConfigs/dalphaT/Asimov_Containment/config_ToyGenerator_FakeData_dalphaT.yaml \
-f asimov_dalphaT_containment.root \
-o prefit_asimov_dalphaT_containment.root \
-s 1  -t 8 \
--use-prefit \
--use-data-entry Asimov \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_asimov_dalphaT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dalphaT/Asimov_Containment"
```
### TOY GENERATOR ASIMOV POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dalphaT/Asimov_Containment/config_ToyGenerator_FakeData_dalphaT.yaml \
-f asimov_dalphaT_containment.root \
-o postfit_asimov_dalphaT_containment.root \
-s 1  -t 8 \
--use-bf \
--use-data-entry Asimov \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_asimov_dalphaT_containment.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dalphaT/Asimov_Containment"
```

# 2D (dalphaT x muon momentum)
### COPY NEW FILES TO CLUSTER (run from local configs dir)
```bash
CL=rvizarr@icarusgpvm04.fnal.gov:/exp/icarus/app/users/rvizarr/gundam-icarus/configs
scp binnings/binning_true_dalphaT_deg_muonP.txt $CL/binnings/
scp Configs_ParameterSet/TemplateParameters/parameterSet_true_dalphaT_muonP.yaml $CL/Configs_ParameterSet/TemplateParameters/
scp Configs_ParameterSetList/parameterSetList_true_dalphaT_deg_muonP.yaml $CL/Configs_ParameterSetList/
scp Configs_FitSampleSet/fitSamples_true_dalphaT_deg_muonP.yaml $CL/Configs_FitSampleSet/
scp -r RunConfigs/dalphaT/Asimov_Containment_2D $CL/RunConfigs/dalphaT/
```
### FITTER
```bash
gundamFitter -c RunConfigs/dalphaT/Asimov_Containment_2D/config_Fitter_FakeData_dalphaT.yaml -o asimov_dalphaT_containment_2D.root -a
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_dalphaT_containment_2D.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dalphaT/Asimov_Containment_2D"
```
### CROSS-SECTION
```bash
gundamCalcXsec -c RunConfigs/dalphaT/Asimov_Containment_2D/config_CalcXSec_FakeData_dalphaT.yaml -f asimov_dalphaT_containment_2D.root -n 10000 -o asimov_XSec_dalphaT_containment_2D.root --use-bf-as-xsec
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/asimov_XSec_dalphaT_containment_2D.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/XSection/dalphaT/Asimov_Containment_2D"
```
### TOY GENERATOR ASIMOV PREFIT
```bash
gundamToyGenerator -c RunConfigs/dalphaT/Asimov_Containment_2D/config_ToyGenerator_FakeData_dalphaT.yaml \
-f asimov_dalphaT_containment_2D.root \
-o prefit_asimov_dalphaT_containment_2D.root \
-s 1  -t 8 \
--use-prefit \
--use-data-entry Asimov \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/prefit_asimov_dalphaT_containment_2D.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dalphaT/Asimov_Containment_2D"
```
### TOY GENERATOR ASIMOV POSTFIT
```bash
gundamToyGenerator -c RunConfigs/dalphaT/Asimov_Containment_2D/config_ToyGenerator_FakeData_dalphaT.yaml \
-f asimov_dalphaT_containment_2D.root \
-o postfit_asimov_dalphaT_containment_2D.root \
-s 1  -t 8 \
--use-bf \
--use-data-entry Asimov \
-n 1000
```
```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/postfit_asimov_dalphaT_containment_2D.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data/Fitter/dalphaT/Asimov_Containment_2D"
```