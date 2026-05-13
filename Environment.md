# Environment

Building this application is relatively platform-agnostic, but it requires that conda is installed and that [[conda-lock](https://github.com/conda/conda-lock)](https://github.com/conda/conda-lock) is installed. One of the easiest ways to install this is to use the base conda environment.

```shell
conda install -n base -c conda-forge conda-lock
```

Install the conda environment from the lockfile (skavl-report should be replaced with whatever environment name you want to use in conda)
```shell
conda-lock install -n skavl-report .\conda-lock.yml
```
Verify that an environment was created
```shell
conda env list
```

If the environment exists, activate it (replace skavl-anomaly with the actual env name)
```shell
conda activate skavl-report
```