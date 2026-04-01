First let's go to our working area:

```bash
cd /exp/icarus/app/users/rvizarr/gundam-icarus/
```

Now let's create a new tmux session:

```bash
tmux attach -t gundam
```

Now, let's load packages from Spack:

```bash
source setup_spack.sh
```

Go to the GUNDAM-1.9.X/ directory:

```bash
cd GUNDAM-1.9.X/
```

Setup GUNDAM, you should do this every time you need to rebuild:

```bash
source setup_GUNDAM.sh
```

Go to the configs files:
```bash
cd ../configs/
```

To run the fitter, do:

```bash
gundamFitter -c config_Fitter_FakeData_DeltaPT.yaml -o exampleAsimov.root -a
```

To extract the cross-section, do:

```bash
gundamCalcXsec -c config_CalcXSec_FakeData_DeltaPT.yaml -f exampleAsimov.root -n 150 -o exampleXSec.root
```

Download the new file locally:

```bash
scp rvizarr@icarusgpvm04.fnal.gov:"/exp/icarus/app/users/rvizarr/gundam-icarus/configs/exampleXSec.root" "/Users/rvizarreta/Library/CloudStorage/GoogleDrive-rvizarreta14@gmail.com/My Drive/🏛 PhD Repository/🚀 Research/🤖 Experiments&Projects/ICARUS/ICARUS_CC0pi_GUNDAM/data"
```
