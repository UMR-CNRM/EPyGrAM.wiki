EPyGrAM is preinstalled on some machines, e.g. at MF or ECMWF.

CNRM:
-----

* ask SIRES the synchronisation of `/home/common/epygram` and `/home/common/sync/vortex`
* choose your options: `python3 /home/common/epygram/public/EPyGrAM/next/_install/setup_epygram.py -h`
* `python3 /home/common/epygram/public/EPyGrAM/next/_install/setup_epygram.py [-b] [-v]`
* then refer to the instructions in output

MF - belenos/taranis:
---------------------

* `module load python/3.7.6nomkl`
* choose your options: `python3 /home/common/epygram/public/EPyGrAM/next/_install/setup_epygram.py -h`
* `python3 /home/common/epygram/public/EPyGrAM/next/_install/setup_epygram.py [-b] [-v]`
* then refer to the instructions in output

ECMWF:
------

- Pre-installation under user `~acrd`:

  in your `.bash_profile`:
  ```
  module load python3/3.10.10-01
  module load prgenv/intel
  module load ecmwf-toolbox/2021.08.3.0
  ```
  then
  ```python3 ~acrd/public/EPyGrAM/stable/_install/setup_epygram.py -v -b```

- or cf. HIRLAM wiki dedicated page : <https://hirlam.org/trac/wiki/HarmonieSystemDocumentation/PostPP/EPyGrAM>