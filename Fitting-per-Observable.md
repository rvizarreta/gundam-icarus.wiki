### Delta pT
```bash
gundamFitter -c config_Fitter_FakeData_dpT.yaml -o asimov_dpT.root -a
```
```bash
gundamCalcXsec -c config_CalcXSec_FakeData_dpT.yaml -f asimov_dpT.root -n 10000 -o XSec_dpT.root
```

### Delta alphaT
```bash
gundamFitter -c config_Fitter_FakeData_dalphaT.yaml -o asimov_dalphaT.root -a
```
```bash
gundamCalcXsec -c config_CalcXSec_FakeData_dalphaT.yaml -f asimov_dalphaT.root -n 10000 -o XSec_dalphaT.root
```