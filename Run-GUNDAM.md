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
source setup_spack
```

Go to the GUNDAM-1.9.X/ directory:

```bash
cd GUNDAM-1.9.X/
```

Setup GUNDAM, you should do this every time you need to rebuild:

```bash
source setup_GUNDAM.sh
```

To run the fitter, do:

```bash
gundamFitter -c config_Fitter_FakeData_DeltaPT.yaml -o exampleAsimov.root -a
```

To extract the cross-section, do:

```bash
gundamCalcXsec -c config_CalcXSec_FakeData_DeltaPT.yaml -f exampleAsimov.root -n 150 -o exampleXSec.root
```

