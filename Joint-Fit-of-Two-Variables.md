# Joint fit of two variables

This page explains how to run a joint (correlated 1D) fit of two variables with GUNDAM in this repo, and how to check it. The two pairs set up so far are:

- `dpT_and_dalphaT`: δpT + δαT, contained muons only (p_μ < 0.8 GeV/c)
- `muon_angle_and_opening_angle`: cos θ_μ + cos θ_μp, contained + exiting

## Idea

The same selected events are binned in two different variables. Fitting both at once gives one cross-section covariance that includes the correlations between the two variables, so a single χ² can be computed against a model over all bins of both variables.

Because the same events enter twice, the statistical correlation between the two binnings has to be taken into account. This is done with the `StatCovariance` joint probability: one Gaussian χ² with a data + MC statistical covariance over all bins of all samples, where the off-diagonal terms come from the events that two bins share.

## How it is set up

### 1. Dataset copies

Each dataset is listed twice in the dataset list. The second copy has a suffix after a double underscore (`__dalphaT`, `__opening_angle`) and feeds the samples of the second variable.

- `configs/Configs_DataSetList/dataSetListConfig_RealData_<pair>.yaml`
- `configs/Configs_DataSetList/dataSetListConfig_Asimov_dataPOT_<pair>.yaml`
- `configs/Configs_DataSetList/dataSetListConfig_True_<pair>.yaml`

StatCovariance needs to know that an event in the copy is the same event as in the original. Our GUNDAM build matches events by the dataset name before `__` plus the tree entry (`patches/statcov_source_matching.patch`). Without the patch, events from different trees with the same entry number are matched by mistake.

### 2. Fit samples

`configs/Configs_FitSampleSet/fitSamples_reco_<pair>.yaml` defines four samples: selection and sideband for the first variable, and selection and sideband for the second variable (reading the `__` copies).

### 3. Template parameters

Both template sets (one binned in the true first variable, one binned in the true second variable) apply to all datasets (`applyOnDataSets: ["*"]`). So every signal event, in both copies, is weighted by

```
w = c_i × d_k
```

where `c_i` is the template parameter of its bin in the first variable and `d_k` the one of its bin in the second variable.

### 4. Regularization of the templates

`c × d` has a flat direction: scaling all `c` up by α and all `d` down by 1/α leaves every event weight unchanged. Without anything else, HESSE cannot invert the matrix, Minuit forces it positive-definite and the fit ends with `covStatusCode = 2`. The post-fit covariance, and everything built from it, is then not reliable.

The fix (same as in J. Kim's configs) is a penalty on the sum of each template set:

```
LLH_reg = λ (Σ_i c_i − N)²
```

with N the number of template parameters in the set (overflow bin included). It is entered in GUNDAM as a prior covariance matrix on each template set, C = (λJ + εI)⁻¹, where J is the all-ones matrix and ε = 10⁻³ makes it invertible. Each template stays essentially free; only a common shift of all templates in a set is constrained. Nominal values: log10 λ = −1.022, ε = 10⁻³.

The matrices are built on the GPVM with

```bash
cd /exp/icarus/app/users/rvizarr/gundam-icarus/configs
T=Configs_ParameterSet/TemplateParameters
python3 $T/make_sumreg_covmat.py <binning file> $T/SumRegCovMat_<name>.root [log10_lambda] [eps]
```

The `.root` matrices are not in git; build them once on the GPVM before the first fit.

The regularized template sets are copies of the single-variable ones with four extra keys:

```yaml
covarianceMatrixFilePath: "${GUNDAM_CONFIG_DIR}/Configs_ParameterSet/TemplateParameters/SumRegCovMat_<name>.root"
covarianceMatrixTMatrixD: SumRegCovMat
parameterPriorTVectorD: PriorVals
enableThrowToyParameters: false
```

They are named `parameterSet_<template>_sumReg.yaml` and collected in `configs/Configs_ParameterSetList/parameterSetList_<pair>_sumReg.yaml`. Both template sets of a pair must have the same settings (including `parameterLimits`, 0 to 3).

### 5. Run configs

`configs/RunConfigs/<pair>/{Asimov_dataPOT,RealData}/` holds the fitter and calcXsec configs. They use the `_sumReg` parameter set list, `StatCovariance` as joint probability, and `throwAsimovFitParameters: false` in the fitter configs (the data-side parameter throw crashes once the templates have a covariance matrix).

The single-variable fits are not touched by any of this.

## Running

On the GPVM (real data shown; for Asimov replace `RealData` by `Asimov_dataPOT` and `real` by `asimov`):

```bash
cd /exp/icarus/app/users/rvizarr/gundam-icarus && git pull && cd configs
P=dpT_and_dalphaT   # or muon_angle_and_opening_angle
gundamFitter -c RunConfigs/$P/RealData/config_Fitter_RealData_$P.yaml -t 8 -o real_${P}_sumReg.root
root -l -b -q -e "TFile f(\"real_${P}_sumReg.root\"); ((TTree*)f.Get(\"FitterEngine/postFit/hesseStats\"))->Scan(\"hesseSuccess:covStatusCode\");"
gundamCalcXsec -c RunConfigs/$P/RealData/config_CalcXSec_RealData_$P.yaml -f real_${P}_sumReg.root -t 8 -n 10000 --use-bf-as-xsec -o real_XSec_${P}_sumReg.root
```

Notes:

- `covStatusCode` must be 3. `hesseSuccess = 1` alone is not enough: with code 2 the matrix was forced positive-definite.
- The number of toys is given with `-n`.
- `--use-bf-as-xsec` stores the best-fit cross section. Without it calcXsec stores the mean of the toys, which for the joint fit sits several percent below the best fit.
- New config files must be added to git (`git add`) before pushing, otherwise the GPVM will not find them.

Outputs are copied to the Mac under `data/Fitter/<pair>/<RealData|Asimov_dataPOT>/` and `data/XSection/<pair>/<RealData|Asimov_dataPOT>/`.

## Joint χ² against a model

The cross-section covariance is taken from `calcXsec/matrices/covarianceMatrix_TH2D` of the calcXsec output. The model prediction and the measured cross section are stitched into one vector: first all bins of the first variable, then all bins of the second variable (overflow bins dropped, e.g. 10 + 7 bins for δpT + δαT, 7 + 11 for the angles). Then

```
χ² = Δᵀ C⁻¹ Δ,   Δ = measured − model,   ndof = number of bins
```

A useful cross-check is to take only the block of one variable from the joint covariance, compute the χ² with it, and compare with the χ² of the single-variable fit.

## Checks before using the results

1. HESSE: `covStatusCode = 3` for every fit.
2. Asimov closure: post-fit template parameters all at 1 and joint / single Asimov cross section = 1 in every bin (`Notebooks/Joint_Asimov_Closure.ipynb`).
3. Stability against λ: rerun the real-data fit with λ scaled by 0.1, 10 and 100; the cross section and its uncertainty should not move (`Notebooks/Joint_Lambda_Scan.ipynb`).

## Notebooks

- `Notebooks/<pair>/RealData_Joint_Studies.ipynb`: joint cross sections, generator comparisons, joint χ², joint vs single uncertainties and correlations, HESSE check, comparison with the single-variable fit.
- `Notebooks/Joint_Asimov_Closure.ipynb`: Asimov closure of both pairs.
- `Notebooks/Joint_Lambda_Scan.ipynb`: dependence on λ.