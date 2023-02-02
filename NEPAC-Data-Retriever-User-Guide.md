<div style="font-size:14px; font-family:verdana;">

# <b>NEPAC Data Retriever Application - User Guide</b>

<b>Version 2.2.0</b>

<b>Data Science Group 606.3</b>

<b>Date: 01.17.2023</b>

- [NEPAC Data Retriever Application - User Guide](#nepac-data-retriever-application---user-guide)
  - [Background](#background)
  - [Expected Input](#expected-input)
  - [VM and Module](#vm-and-module)
  - [Create Ocean Color Appkey](#create-ocean-color-appkey)
  - [Configuring EarthData Credentials:](#configuring-earthdata-credentials)
  - [Installing with a singularity container](#installing-with-a-singularity-container)
  - [Pull or build NEPAC Singularity Container](#pull-or-build-nepac-singularity-container)
  - [Run NEPAC DR Command Line View](#run-nepac-dr-command-line-view)
    - [On Explore/ADAPT](#on-exploreadapt)
  - [External running](#external-running)
    - [1. Installing with git](#1-installing-with-git)
    - [2. Build the singularity container](#2-build-the-singularity-container)
    - [3. Starting the singularity container instance](#3-starting-the-singularity-container-instance)
    - [4. Running NEPAC Data Retriever](#4-running-nepac-data-retriever)
  - [Frequently Asked Questions](#frequently-asked-questions)
    - [Why do I keep getting server timeouts?](#why-do-i-keep-getting-server-timeouts)
    - [Why do I have a lot of errored data values in my output?](#why-do-i-have-a-lot-of-errored-data-values-in-my-output)
    - [How do I get rid of some of the errored data values in my output?](#how-do-i-get-rid-of-some-of-the-errored-data-values-in-my-output)
  - [Appendix A. Available Data for Retrieval](#appendix-a-available-data-for-retrieval)
  - [Appendix B. Expected Output](#appendix-b-expected-output)

## Background
This software acts as a dataset generator for the NASA Evolutionary Programming Analytic
Center (NEPAC) application. NEPAC is an application designed to generate satellite algorithms
for the L2 chlorophyll-a product. There are three steps to creating a new algorithm:
1. Data set development.
2. Operation of the Generic Programming application (GPCODE).
3. Implementation of the generated code within NASA Ocean Color Science Software
(OCSSW) used by the NASA Ocean Biology Processing Group (OBPG).
The NEPAC Data Retriever application concerns the first step in the operation of NEPAC. The
goals of NEPAC Data Retriever are as follows:
1. Take rows of data containing date, time, location, and Chlorophyll-a levels as input.
2. Take lists of Ocean Color and other data sources as datasets to retrieve data from.
3. Perform temporal and spatial queries of data sources to determine which data is
necessary given the input.
a. Download (and subset if available) the requested data (in binary NetCDF form).
1. Extract data and append it to the data from step 1 given as input.


## Expected Input
NEPAC DR expects a CSV file as input which gives the program locations, dates, times, and
Chlorophyll-a values. This CSV file must meet a certain format in order for NEPAC DR to work
properly.
Row Formatting:
| Lat         | Lon         | DateTime | Chla_all |
| :---------- |:------------|:---------|:---------|
| <# of rows> | | | |
| [-90, 90]   | [-180, 180] | YYYY-MM-DDTHH:MM | CHLA Measurement |

Example CSV:
| Lat     | Lon     | DateTime | Chla_all |
| :------ |:--------|:---------|:---------|
| 1 | | | |
| 37.5    | -76.05  | 2009-08-15T10:30 | 11.6 |


## VM and Module

If running in Explore, use the following VMs and modules.

- VM: sing101

- Module: singularity

If not running in Explore, dependencies include:
- Linux
- Singularity

## Create Ocean Color Appkey

Please navigate to https://oceandata.sci.gsfc.nasa.gov/appkey/ to generate an application key that will reduce the amount of EarthData logins the application will need to make.

Copy the application key to your clipboard.

## Configuring EarthData Credentials:
To be able to use NEPAC Data Retriever, users must create a NASA EarthData account. Once credentials are made, users must configure their EarthData credentials to the machine they’re using to run NEPAC Data Retriever. `<ED USERNAME>` and `<ED PASSWORD>` are your EarthData username and password.

```bash
$ ssh sing101

$ echo "machine urs.earthdata.nasa.gov login <ED USERNAME> password <ED PASSWD>" > ~/.netrc ; > ~/.urs_cookies

$ chmod  0600 ~/.netrc

```
## Installing with a singularity container
Installing the singularity software is out of scope of this documentation. See https://singularity-docs.readthedocs.io/en/latest/ for guidance on installing singularity.

## Pull or build NEPAC Singularity Container

1. If NASA-internal, get access to [NCCS Gitlab](gitlab.nccs.nasa.gov) (gitlab.nccs.nasa.gov).
   1. Pull singularity container: 
   ```bash
   $ singularity pull oras://gitlab.nccs.nasa.gov:5050/cisto-ilab/containers/nepac:2.2.0
   INFO: Downloading oras image
   $ ls
   nepac_2.2.0.sif
   ```
2. If not NASA-internal, build the singularity container from scratch
   1. Build the base container
   ```bash
   $ sudo singularity build ilab-base-gdal-3.3.3-v5.sif nepac/container/ilab-base-gdal-3.3.3-v5.def
   $ sudo singularity build nepac.sif nepac/container/nepac.def
   ```
## Run NEPAC DR Command Line View
NEPAC is run through the "Instance" feature implemented by Singularity. In order to run the software, we need to start an instance of the NEPAC container (which spins up the multi-threaded backend). 

### On Explore/ADAPT
<i>Note: replace the X with the version number</i>
```bash
$ singularity instance start -B /explore,/panfs,/tmp \
    /explore/nobackup/people/iluser/ilab_containers/nepac_2.2.0.sif \
    nepac_instance
INFO:    instance started successfully

$ singularity shell instance://nepac_instance

Singularity> export NEPAC_APPKEY="<your OC appkey here>"

Singularity> python /usr/local/ilab/nepac/view/NepacCommandLineView.py \
    --celery \
    -no_data <NO DATA VAL HERE> \
    -errored_data <ERRORED DATA VAL HERE> \
    -f <INPUT CSV FILE> \
    -o <OUTPUT DIRECTORY> \
    -m 'MODIS-Terra:Rrs_443 MODIS-Aqua:ipar' \
    -d /usr/local/ilab/nepac_datasets &
```

There will be a lot of output (many warnings to ignore) all that matters is that we see these lines (or something very similar) at the end.

```bash
In ILProcessController.__exit__() 26244
[2021-11-17 10:28:20,776: WARNING/MainProcess] Got shutdown from remote
```

Once ready to shut down, it is important to shut down the singularity container instance.

```bash
Singularity> exit

$ singularity instance stop nepac_instance
INFO:    Stopping nepac_instance instance of /explore/nobackup/people/iluser/ilab_containers/nepac_2.1.0.sif (PID=17703)
```

## External running
### 1. Installing with git
The codebase can be downloaded via git. The container definition files are in the source code under the `containers` subdirectory.

`HTTPS`
```bash
git clone https://github.com/nasa-nccs-hpda/nepac
```

`SSH`
```bash
git clone git@github.com:nasa-nccs-hpda/nepac.git
```

### 2. Build the singularity container
```bash
$ sudo singularity build ilab-base-gdal-3.3.3-v5.sif nepac/container/ilab-base-gdal-3.3.3-v5.def
$ sudo singularity build nepac.sif nepac/container/nepac.def
```

### 3. Starting the singularity container instance
<i>Note: replace the X with the version number</i>
```bash
$ singularity instance start -B <nfs mounts> \
    nepac.sif \
    nepac_instance
INFO:    instance started successfully
```

### 4. Running NEPAC Data Retriever
```bash
$ singularity shell instance://nepac_instance

Singularity> export NEPAC_APPKEY="<your OC appkey here>"

Singularity> python /usr/local/ilab/nepac/view/NepacCommandLineView.py \
    --celery \
    -no_data <NO DATA VAL HERE> \
    -errored_data <ERRORED DATA VAL HERE> \
    -f <INPUT CSV FILE> \
    -o <OUTPUT DIRECTORY> \
    -m 'MODIS-Terra:Rrs_443 MODIS-Aqua:ipar' \
    -d /usr/local/ilab/nepac_datasets &
```

NEPAC data retriever commind line invocations

| Command-line-argument | Description                                         |Required/Optional/Flag | Default  | Example                  |
| --------------------- |:----------------------------------------------------|:---------|:---------|:--------------------------------------|
| `--celery`            | Boolean, if given will run NEPAC DR with multiprocessing backend | Flag | N/a      |`--celery`                    |
| `-no_data`            | Int value placeholder for no-data values.           | Optional     | -9999      |`-no_data -9999`                 |
| `-errored_data`       | Int value placeholder for no-data values.           | Optional | -9998      |`-errored_data -9998`                |
| `-f`                  | Input CSV file with rows of lat/lon and time with Chl_a value | Required | -f my_input_csv.csv      | N/A                              |
| `-o`                  |Output directory to write intermediate files and final CSV | Optional | . | `-o output_dir` |
| `-m`                  | String of Mission:Dataset combinations to pull | Required if no `-md_file`| N/A      |`-m 'MODIS-Terra:Rrs_443 MODIS-Aqua:ipar'`                      |
| `-md_file`            | Text file where each line is a Mission:Dataset combo | If no `-m` | N/A      |`-md_file NEPAC_DR_DATASETS.txt` |
| `-d`                  | Path to disk datasets (always `/usr/local/ilab/nepac_datasets`)      | Optional | `/usr/local/ilab/nepac_datasets`   |`-d /usr/local/ilab/nepac_datasets`        |

Example

With no defaults:
```shell
$ python /usr/local/ilab/nepac/view/NepacCommandLineView.py \
    --celery \
    -no_data -999 \
    -errored_data -888 \
    -f input_nepac_dr.csv \
    -o /path/to/output/directory \
    -md_file NEPAC_DR_DATASETS.txt \
    -d /usr/local/ilab/nepac_datasets
```

With defaults:
```shell
$ python /usr/local/ilab/nepac/view/NepacCommandLineView.py \
    --celery \
    -f input_nepac_dr.csv \
    -md_file NEPAC_DR_DATASETS.txt
```
where NEPAC_DR_DATASETS.txt looks like
```
MODIS-Aqua:chlor_a
MODIS-Aqua:ipar
MODIS-Aqua:Rrs_412
MODIS-Aqua:Rrs_443
MODIS-Aqua:Rrs_469
MODIS-Aqua:Rrs_488
MODIS-Aqua:Rrs_645
MODIS-Aqua:Rrs_667
MODIS-Aqua:Rrs_678
MODIS-Terra:chlor_a
MODIS-Terra:Rrs_412
MODIS-Terra:Rrs_443
MODIS-Terra:Rrs_469
MODIS-Terra:Rrs_645
MODIS-Terra:Rrs_667
MODIS-Terra:Rrs_678
VIIRS-SNPP:chlor_a
VIIRS-SNPP:Kd_490
VIIRS-SNPP:par
VIIRS-SNPP:pic
VIIRS-SNPP:poc
VIIRS-SNPP:Rrs_410
VIIRS-SNPP:Rrs_443
VIIRS-SNPP:Rrs_486
VIIRS-SNPP:Rrs_551
VIIRS-SNPP:Rrs_671
VIIRS-JPSS1:chlor_a
VIIRS-JPSS1:Kd_490
VIIRS-JPSS1:par
VIIRS-JPSS1:pic
VIIRS-JPSS1:poc
VIIRS-JPSS1:Rrs_411
VIIRS-JPSS1:Rrs_445
VIIRS-JPSS1:Rrs_489
VIIRS-JPSS1:Rrs_556
```

## Frequently Asked Questions

### Why do I keep getting server timeouts?
This application downloads via HTTP remote sensing data. The stability of the servers which handle these requests can be irregular. If you find many errored-data values in your output, isolate those rows to a new input file and try again. Servers will go up and down.

### Why do I have a lot of errored data values in my output?
See above question. Most errored-data values are attributed to two factors. The first is that the servers we're reaching out to aren't constantly stable. The second is if your input date-time is outside of the valid temporal range supported by each mission.

### How do I get rid of some of the errored data values in my output?
Isolate the rows which contain the errored data values and make those another input for NEPAC. Re-run on this input. This will give the servers another chance to complete the requests. If these are errored data values due to the out-of-valid-time-range error described above, these will always be errored values.

## Appendix A. Available Data for Retrieval

MODIS Aqua
```
MODIS-Aqua:chlor_a
MODIS-Aqua:ipar
MODIS-Aqua:Kd_490
MODIS-Aqua:par
MODIS-Aqua:pic
MODIS-Aqua:poc
MODIS-Aqua:Rrs_412
MODIS-Aqua:Rrs_443
MODIS-Aqua:Rrs_469
MODIS-Aqua:Rrs_488
MODIS-Aqua:Rrs_531
MODIS-Aqua:Rrs_547
MODIS-Aqua:Rrs_555
MODIS-Aqua:Rrs_645
MODIS-Aqua:Rrs_667
MODIS-Aqua:Rrs_678
```

TERRA MODIS
```
MODIS-Terra:chlor_a
MODIS-Terra:ipar
MODIS-Terra:Kd_490
MODIS-Terra:par
MODIS-Terra:pic
MODIS-Terra:poc
MODIS-Terra:Rrs_412
MODIS-Terra:Rrs_443
MODIS-Terra:Rrs_469
MODIS-Terra:Rrs_488
MODIS-Terra:Rrs_531
MODIS-Terra:Rrs_547
MODIS-Terra:Rrs_555
MODIS-Terra:Rrs_645
MODIS-Terra:Rrs_667
MODIS-Terra:Rrs_678
```

VIIRS SNPP
```
VIIRS-SNPP:chlor_a
VIIRS-SNPP:Kd_490
VIIRS-SNPP:par
VIIRS-SNPP:pic
VIIRS-SNPP:poc
VIIRS-SNPP:Rrs_410
VIIRS-SNPP:Rrs_443
VIIRS-SNPP:Rrs_486
VIIRS-SNPP:Rrs_551
VIIRS-SNPP:Rrs_671
```

VIIRS JPSS1
```
VIIRS-JPSS1:chlor_a
VIIRS-JPSS1:Kd_490
VIIRS-JPSS1:par
VIIRS-JPSS1:pic
VIIRS-JPSS1:poc
VIIRS-JPSS1:Rrs_411
VIIRS-JPSS1:Rrs_445
VIIRS-JPSS1:Rrs_489
VIIRS-JPSS1:Rrs_556
VIIRS-JPSS1:Rrs_667
```

OC - CCI
```
OC-CCI:Rrs_412
OC-CCI:Rrs_443
OC-CCI:Rrs_490
OC-CCI:Rrs_510
OC-CCI:Rrs_560
OC-CCI:Rrs_665
OC-CCI:Rrs_412_rmsd
OC-CCI:Rrs_443_rmsd
OC-CCI:Rrs_490_rmsd
OC-CCI:Rrs_510_rmsd
OC-CCI:Rrs_560_rmsd
OC-CCI:Rrs_665_rmsd
OC-CCI:kd_490
```

CZCS
```
CZCS:chlor_a
CZCS:Kd_490
CZCS:Rrs_443
CZCS:Rrs_520
CZCS:Rrs_550
CZCS:Rrs_670
```

GOCI
```
GOCI:chlor_a
GOCI:Kd_490
GOCI:poc
GOCI:Rrs_412
GOCI:Rrs_443
GOCI:Rrs_490
GOCI:Rrs_555
GOCI:Rrs_660
GOCI:Rrs_680
```

HICO
```
HICO:chlor_a
HICO:Kd_490
HICO:pic
HICO:poc
HICO:Rrs_353
HICO:Rrs_358
HICO:Rrs_364
HICO:Rrs_370
HICO:Rrs_375
HICO:Rrs_381
HICO:Rrs_387
HICO:Rrs_393
HICO:Rrs_398
HICO:Rrs_404
HICO:Rrs_410
HICO:Rrs_416
HICO:Rrs_421
HICO:Rrs_427
HICO:Rrs_433
HICO:Rrs_438
HICO:Rrs_444
HICO:Rrs_450
HICO:Rrs_456
HICO:Rrs_461
HICO:Rrs_467
HICO:Rrs_473
HICO:Rrs_479
HICO:Rrs_484
HICO:Rrs_490
HICO:Rrs_496
HICO:Rrs_501
HICO:Rrs_507
HICO:Rrs_513
HICO:Rrs_519
HICO:Rrs_524
HICO:Rrs_530
HICO:Rrs_536
HICO:Rrs_542
HICO:Rrs_547
HICO:Rrs_553
HICO:Rrs_559
HICO:Rrs_564
HICO:Rrs_570
HICO:Rrs_576
HICO:Rrs_582
HICO:Rrs_587
HICO:Rrs_593
HICO:Rrs_599
HICO:Rrs_605
HICO:Rrs_610
HICO:Rrs_616
HICO:Rrs_622
HICO:Rrs_627
HICO:Rrs_633
HICO:Rrs_639
HICO:Rrs_645
HICO:Rrs_650
HICO:Rrs_656
HICO:Rrs_662
HICO:Rrs_668
HICO:Rrs_673
HICO:Rrs_679
HICO:Rrs_685
HICO:Rrs_690
HICO:Rrs_696
HICO:Rrs_702
HICO:Rrs_708
HICO:Rrs_713
HICO:Rrs_719
```

OCTS
```
OCTS:chlor_a
OCTS:Kd_490
OCTS:par
OCTS:pic
OCTS:poc
OCTS:Rrs_412
OCTS:Rrs_443
OCTS:Rrs_490
OCTS:Rrs_516
OCTS:Rrs_565
OCTS:Rrs_667
```

SeaWiFS
```
SeaWiFS:chlor_a
SeaWiFS:Kd_490
SeaWiFS:par
SeaWiFS:pic
SeaWiFS:poc
SeaWiFS:Rrs_412
SeaWiFS:Rrs_443
SeaWiFS:Rrs_490
SeaWiFS:Rrs_555
SeaWiFS:Rrs_670
```

OI SST
```
OI-SST:sst
```
BO SSW
```
BO-SSW:tau
BO-SSW:taux
BO-SSW:tauy
```

PO Sea Surface Temp 
```
PO-SST:analysed_sst
```

ETOPO
```
ETOPO1-BED:z
ETOPO1-ICE:z
```

## Appendix B. Expected Output

```bash
In ILProcessController.__enter__() 242
Redis port =  6379
CompletedProcess(args='/usr/local/bin/celery -A nepac.model.CeleryConfiguration worker  --concurrency=10 --loglevel=INFO &', returncode=0)
Found 0 duplicate rows.
Processing chunk 1 of 1

 -------------- celery@ilab209 v5.2.7 (dawn-chorus)
--- ***** -----
-- ******* ---- Linux-3.10.0-1160.76.1.el7.x86_64-x86_64-with-glibc2.29 2023-02-02 11:09:25
- *** --- * ---
- ** ---------- [config]
- ** ---------- .> app:         innovation-lab:0x2b9afdd217c0
- ** ---------- .> transport:   redis://localhost:6379/0
- ** ---------- .> results:     redis://localhost:6379/0
- *** --- * --- .> concurrency: 10 (prefork)
-- ******* ---- .> task events: OFF (enable -E to monitor tasks in this worker)
--- ***** -----
 -------------- [queues]
                .> 242              exchange=242(direct) key=242


[tasks]
  . nepac.model.NepacProcessCelery._processMission
  . nepac.model.NepacProcessCelery._processTimeDate

[2023-02-02 11:09:26,066: INFO/MainProcess] Connected to redis://localhost:6379/0
[2023-02-02 11:09:26,071: INFO/MainProcess] mingle: searching for neighbors
[2023-02-02 11:09:27,087: INFO/MainProcess] mingle: all alone
[2023-02-02 11:09:27,098: INFO/MainProcess] celery@ilab209 ready.
[2023-02-02 11:09:27,101: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[dc2b1532-410a-4f33-ab2b-b6c584ee0b55] received
[2023-02-02 11:09:27,103: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[1072e2e5-370f-444e-8097-badd5dfad6d6] received
[2023-02-02 11:09:27,103: WARNING/ForkPoolWorker-8] MISSION: MODIS-Aqua, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,106: WARNING/ForkPoolWorker-1] MISSION: MODIS-Terra, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,109: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[17bd4eba-8dc2-4557-9af4-f4ac273bc68a] received
[2023-02-02 11:09:27,110: WARNING/ForkPoolWorker-8] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 1998-08-10 13:00:00. All values will be no_data values. Valid date: DatetimeIndex(['2002-07-04', '2002-07-05', '2002-07-06', '2002-07-07',
               '2002-07-08', '2002-07-09', '2002-07-10', '2002-07-11',
               '2002-07-12', '2002-07-13',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=7519, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,111: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[e173f1b8-1c12-4ca8-a85e-224201179561] received
[2023-02-02 11:09:27,113: WARNING/ForkPoolWorker-9] MISSION: VIIRS-SNPP, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,113: WARNING/ForkPoolWorker-1] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 1998-08-10 13:00:00. All values will be no_data values. Valid date: DatetimeIndex(['2000-02-24', '2000-02-25', '2000-02-26', '2000-02-27',
               '2000-02-28', '2000-02-29', '2000-03-01', '2000-03-02',
               '2000-03-03', '2000-03-04',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=8380, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,113: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[2e5c22bc-74c4-4881-8595-49046cb0e605] received
[2023-02-02 11:09:27,114: WARNING/ForkPoolWorker-2] MISSION: VIIRS-JPSS1, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,115: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[86cfbddb-63d5-4f1e-b5ad-469c5156cea8] received
[2023-02-02 11:09:27,117: WARNING/ForkPoolWorker-3] MISSION: ETOPO1-BED, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,117: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[02d33549-8c95-462a-8df8-d0defddab8f4] received
[2023-02-02 11:09:27,119: WARNING/ForkPoolWorker-9] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 1998-08-10 13:00:00. All values will be no_data values. Valid date: DatetimeIndex(['2012-01-02', '2012-01-03', '2012-01-04', '2012-01-05',
               '2012-01-06', '2012-01-07', '2012-01-08', '2012-01-09',
               '2012-01-10', '2012-01-11',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=4050, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,119: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[536f32ec-6c68-48f3-a953-da64e89e39d8] received
[2023-02-02 11:09:27,120: WARNING/ForkPoolWorker-4] MISSION: PO-SST, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,120: WARNING/ForkPoolWorker-10] MISSION: OI-SST, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,120: WARNING/ForkPoolWorker-2] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 1998-08-10 13:00:00. All values will be no_data values. Valid date: DatetimeIndex(['2017-11-29', '2017-11-30', '2017-12-01', '2017-12-02',
               '2017-12-03', '2017-12-04', '2017-12-05', '2017-12-06',
               '2017-12-07', '2017-12-08',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=1892, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,121: WARNING/ForkPoolWorker-5] MISSION: OC-CCI, TDL: ['13:00:00', '08/10/1998', '37.5', '-76.05']
[2023-02-02 11:09:27,123: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[d2651a42-789e-46fc-8fb9-b27ec4d05ee7] received
[2023-02-02 11:09:27,125: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[6c62099d-2333-400e-9ca9-214d888c4faa] received
[2023-02-02 11:09:27,126: WARNING/ForkPoolWorker-4] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 1998-08-10 13:00:00. All values will be no_data values. Valid date: DatetimeIndex(['2016-01-01', '2016-01-02', '2016-01-03', '2016-01-04',
               '2016-01-05', '2016-01-06', '2016-01-07', '2016-01-08',
               '2016-01-09', '2016-01-10',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=2590, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,126: WARNING/ForkPoolWorker-6] MISSION: MODIS-Aqua, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,126: WARNING/ForkPoolWorker-4] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:404: UserWarning: Could not download requested file from mission: PO-SST
  warnings.warn(msg)

[2023-02-02 11:09:27,126: WARNING/ForkPoolWorker-4] /usr/local/ilab/nepac_datasets/POSST.nc
[2023-02-02 11:09:27,126: WARNING/ForkPoolWorker-4] False
[2023-02-02 11:09:27,129: WARNING/ForkPoolWorker-7] MISSION: MODIS-Terra, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,129: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[cc16ab07-1f9f-4c48-946a-295b997e6c31] received
[2023-02-02 11:09:27,131: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[519acb0b-04ad-4bd2-be32-03a2c1c69597] received
[2023-02-02 11:09:27,132: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[87e42893-422a-457d-ba36-1803dc724d86] received
[2023-02-02 11:09:27,133: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[37949c0f-376a-4c36-974c-201afbdd73a3] received
[2023-02-02 11:09:27,135: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[88d58ff3-688f-4b88-b396-c05f9e0b2e7d] received
[2023-02-02 11:09:27,136: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[0539da17-d314-4901-9ec3-e7e6681fd53b] received
[2023-02-02 11:09:27,137: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[54798822-8441-44bc-9c58-01e3f192a956] received
[2023-02-02 11:09:27,138: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[a2d72705-9018-48ec-8e9d-4d65e2ad89eb] received
[2023-02-02 11:09:27,139: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[2797dcd0-5bbb-4924-92ad-2136282ea16f] received
[2023-02-02 11:09:27,141: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[b42afe67-33bf-410d-9af5-e939fa0027db] received
[2023-02-02 11:09:27,377: INFO/ForkPoolWorker-3] Task nepac.model.NepacProcessCelery._processMission[86cfbddb-63d5-4f1e-b5ad-469c5156cea8] succeeded in 0.25993894040584564s: {'ETOPO1-BED': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-17.0]}}
[2023-02-02 11:09:27,378: WARNING/ForkPoolWorker-3] MISSION: VIIRS-SNPP, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,379: INFO/ForkPoolWorker-4] Task nepac.model.NepacProcessCelery._processMission[02d33549-8c95-462a-8df8-d0defddab8f4] succeeded in 0.2594224140048027s: {'PO-SST': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0]}}
[2023-02-02 11:09:27,380: WARNING/ForkPoolWorker-4] MISSION: VIIRS-JPSS1, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,380: WARNING/ForkPoolWorker-3] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2009-08-26 11:55:00. All values will be no_data values. Valid date: DatetimeIndex(['2012-01-02', '2012-01-03', '2012-01-04', '2012-01-05',
               '2012-01-06', '2012-01-07', '2012-01-08', '2012-01-09',
               '2012-01-10', '2012-01-11',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=4050, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,381: WARNING/ForkPoolWorker-4] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2009-08-26 11:55:00. All values will be no_data values. Valid date: DatetimeIndex(['2017-11-29', '2017-11-30', '2017-12-01', '2017-12-02',
               '2017-12-03', '2017-12-04', '2017-12-05', '2017-12-06',
               '2017-12-07', '2017-12-08',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=1892, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,383: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[cf020b24-aabc-4c1b-8335-3c8550efb3d6] received
[2023-02-02 11:09:27,683: INFO/ForkPoolWorker-10] Task nepac.model.NepacProcessCelery._processMission[2e5c22bc-74c4-4881-8595-49046cb0e605] succeeded in 0.563832763582468s: {'OI-SST': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9999.0]}}
[2023-02-02 11:09:27,685: WARNING/ForkPoolWorker-10] MISSION: OI-SST, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,686: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[9f6b0e5d-7122-4f51-8b04-33fd5aba7748] received
[2023-02-02 11:09:27,693: INFO/ForkPoolWorker-9] Task nepac.model.NepacProcessCelery._processMission[17bd4eba-8dc2-4557-9af4-f4ac273bc68a] succeeded in 0.5808047764003277s: {'VIIRS-SNPP': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:27,694: WARNING/ForkPoolWorker-9] MISSION: ETOPO1-BED, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,696: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[4191d99b-d3b0-49af-ad38-bd21600040fb] received
[2023-02-02 11:09:27,697: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[eed00858-cedf-40e3-ab4b-94417ed07af3] received
[2023-02-02 11:09:27,704: INFO/ForkPoolWorker-9] Task nepac.model.NepacProcessCelery._processMission[37949c0f-376a-4c36-974c-201afbdd73a3] succeeded in 0.010123133659362793s: {'ETOPO1-BED': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-1.0]}}
[2023-02-02 11:09:27,705: WARNING/ForkPoolWorker-9] MISSION: PO-SST, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,706: WARNING/ForkPoolWorker-9] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2009-08-26 11:55:00. All values will be no_data values. Valid date: DatetimeIndex(['2016-01-01', '2016-01-02', '2016-01-03', '2016-01-04',
               '2016-01-05', '2016-01-06', '2016-01-07', '2016-01-08',
               '2016-01-09', '2016-01-10',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=2590, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,707: WARNING/ForkPoolWorker-9] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:404: UserWarning: Could not download requested file from mission: PO-SST
  warnings.warn(msg)

[2023-02-02 11:09:27,707: WARNING/ForkPoolWorker-9] /usr/local/ilab/nepac_datasets/POSST.nc
[2023-02-02 11:09:27,707: WARNING/ForkPoolWorker-9] False
[2023-02-02 11:09:27,710: INFO/ForkPoolWorker-8] Task nepac.model.NepacProcessCelery._processMission[dc2b1532-410a-4f33-ab2b-b6c584ee0b55] succeeded in 0.6064939256757498s: {'MODIS-Aqua': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:27,711: WARNING/ForkPoolWorker-8] MISSION: OC-CCI, TDL: ['11:55:00', '08/26/2009', '-0.40728', '117.568']
[2023-02-02 11:09:27,712: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[1af17b68-0252-45d7-a3cf-3d7ace281cce] received
[2023-02-02 11:09:27,716: INFO/ForkPoolWorker-9] Task nepac.model.NepacProcessCelery._processMission[88d58ff3-688f-4b88-b396-c05f9e0b2e7d] succeeded in 0.011145029217004776s: {'PO-SST': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9998.0]}}
[2023-02-02 11:09:27,717: WARNING/ForkPoolWorker-9] MISSION: MODIS-Aqua, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:27,718: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[03a30b9a-e515-4aba-8493-e5f3723614d5] received
[2023-02-02 11:09:27,720: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[d3d42d6d-b51c-441a-a99b-6c2f7506a1c3] received
[2023-02-02 11:09:27,854: INFO/ForkPoolWorker-10] Task nepac.model.NepacProcessCelery._processMission[87e42893-422a-457d-ba36-1803dc724d86] succeeded in 0.16897530481219292s: {'OI-SST': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [28.60999870300293]}}
[2023-02-02 11:09:27,855: WARNING/ForkPoolWorker-10] MISSION: MODIS-Terra, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:27,862: INFO/ForkPoolWorker-2] Task nepac.model.NepacProcessCelery._processMission[e173f1b8-1c12-4ca8-a85e-224201179561] succeeded in 0.7484437003731728s: {'VIIRS-JPSS1': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:27,863: WARNING/ForkPoolWorker-2] MISSION: VIIRS-SNPP, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:27,864: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[126dd90f-ec26-4ee9-8a08-0c79e1f03241] received
[2023-02-02 11:09:27,864: WARNING/ForkPoolWorker-2] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2009-08-15 10:30:00. All values will be no_data values. Valid date: DatetimeIndex(['2012-01-02', '2012-01-03', '2012-01-04', '2012-01-05',
               '2012-01-06', '2012-01-07', '2012-01-08', '2012-01-09',
               '2012-01-10', '2012-01-11',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=4050, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:27,992: INFO/ForkPoolWorker-3] Task nepac.model.NepacProcessCelery._processMission[cc16ab07-1f9f-4c48-946a-295b997e6c31] succeeded in 0.6138447094708681s: {'VIIRS-SNPP': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:27,994: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[df6cc49f-53a6-4b69-b215-a963d3709422] received
[2023-02-02 11:09:27,995: WARNING/ForkPoolWorker-3] MISSION: VIIRS-JPSS1, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:27,996: WARNING/ForkPoolWorker-3] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2009-08-15 10:30:00. All values will be no_data values. Valid date: DatetimeIndex(['2017-11-29', '2017-11-30', '2017-12-01', '2017-12-02',
               '2017-12-03', '2017-12-04', '2017-12-05', '2017-12-06',
               '2017-12-07', '2017-12-08',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=1892, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:28,056: INFO/ForkPoolWorker-1] Task nepac.model.NepacProcessCelery._processMission[1072e2e5-370f-444e-8097-badd5dfad6d6] succeeded in 0.9498670920729637s: {'MODIS-Terra': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:28,058: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[13452cae-bb81-4c5e-ae45-ce7b1d5d2fec] received
[2023-02-02 11:09:28,058: WARNING/ForkPoolWorker-1] MISSION: OI-SST, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:28,074: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[a3e6d8ea-455f-4930-8070-f4386caa7931] received
[2023-02-02 11:09:28,114: INFO/ForkPoolWorker-4] Task nepac.model.NepacProcessCelery._processMission[519acb0b-04ad-4bd2-be32-03a2c1c69597] succeeded in 0.733424374833703s: {'VIIRS-JPSS1': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:28,115: WARNING/ForkPoolWorker-4] MISSION: ETOPO1-BED, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:28,125: INFO/ForkPoolWorker-4] Task nepac.model.NepacProcessCelery._processMission[9f6b0e5d-7122-4f51-8b04-33fd5aba7748] succeeded in 0.010163933038711548s: {'ETOPO1-BED': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-15.0]}}
[2023-02-02 11:09:28,126: WARNING/ForkPoolWorker-4] MISSION: PO-SST, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:28,127: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processMission[53204294-0ed8-49ed-8a21-d525e54710b2] received
[2023-02-02 11:09:28,127: WARNING/ForkPoolWorker-4] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2009-08-15 10:30:00. All values will be no_data values. Valid date: DatetimeIndex(['2016-01-01', '2016-01-02', '2016-01-03', '2016-01-04',
               '2016-01-05', '2016-01-06', '2016-01-07', '2016-01-08',
               '2016-01-09', '2016-01-10',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=2590, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:28,127: WARNING/ForkPoolWorker-4] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:404: UserWarning: Could not download requested file from mission: PO-SST
  warnings.warn(msg)

[2023-02-02 11:09:28,127: WARNING/ForkPoolWorker-4] /usr/local/ilab/nepac_datasets/POSST.nc
[2023-02-02 11:09:28,127: WARNING/ForkPoolWorker-4] False
[2023-02-02 11:09:28,135: INFO/ForkPoolWorker-4] Task nepac.model.NepacProcessCelery._processMission[4191d99b-d3b0-49af-ad38-bd21600040fb] succeeded in 0.009239865466952324s: {'PO-SST': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9998.0]}}
[2023-02-02 11:09:28,136: WARNING/ForkPoolWorker-4] MISSION: OC-CCI, TDL: ['10:30:00', '08/15/2009', '-0.67508', '117.608']
[2023-02-02 11:09:28,306: INFO/ForkPoolWorker-2] Task nepac.model.NepacProcessCelery._processMission[2797dcd0-5bbb-4924-92ad-2136282ea16f] succeeded in 0.4426159616559744s: {'VIIRS-SNPP': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:28,307: WARNING/ForkPoolWorker-2] MISSION: MODIS-Aqua, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:28,309: WARNING/ForkPoolWorker-2] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2001-09-11 20:02:00. All values will be no_data values. Valid date: DatetimeIndex(['2002-07-04', '2002-07-05', '2002-07-06', '2002-07-07',
               '2002-07-08', '2002-07-09', '2002-07-10', '2002-07-11',
               '2002-07-12', '2002-07-13',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=7519, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:28,499: INFO/ForkPoolWorker-1] Task nepac.model.NepacProcessCelery._processMission[cf020b24-aabc-4c1b-8335-3c8550efb3d6] succeeded in 0.44058605283498764s: {'OI-SST': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [28.60999870300293]}}
[2023-02-02 11:09:28,500: WARNING/ForkPoolWorker-1] MISSION: MODIS-Terra, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:28,612: INFO/ForkPoolWorker-3] Task nepac.model.NepacProcessCelery._processMission[b42afe67-33bf-410d-9af5-e939fa0027db] succeeded in 0.6173231787979603s: {'VIIRS-JPSS1': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:28,613: WARNING/ForkPoolWorker-3] MISSION: VIIRS-SNPP, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:28,614: WARNING/ForkPoolWorker-3] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2001-09-11 20:02:00. All values will be no_data values. Valid date: DatetimeIndex(['2012-01-02', '2012-01-03', '2012-01-04', '2012-01-05',
               '2012-01-06', '2012-01-07', '2012-01-08', '2012-01-09',
               '2012-01-10', '2012-01-11',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=4050, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:28,820: INFO/ForkPoolWorker-8] Task nepac.model.NepacProcessCelery._processMission[0539da17-d314-4901-9ec3-e7e6681fd53b] succeeded in 1.1092011984437704s: {'OC-CCI': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}}
[2023-02-02 11:09:28,822: WARNING/ForkPoolWorker-8] MISSION: VIIRS-JPSS1, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:28,823: WARNING/ForkPoolWorker-8] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2001-09-11 20:02:00. All values will be no_data values. Valid date: DatetimeIndex(['2017-11-29', '2017-11-30', '2017-12-01', '2017-12-02',
               '2017-12-03', '2017-12-04', '2017-12-05', '2017-12-06',
               '2017-12-07', '2017-12-08',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=1892, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:28,996: INFO/ForkPoolWorker-2] Task nepac.model.NepacProcessCelery._processMission[1af17b68-0252-45d7-a3cf-3d7ace281cce] succeeded in 0.6890534069389105s: {'MODIS-Aqua': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:28,998: WARNING/ForkPoolWorker-2] MISSION: OI-SST, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:29,213: INFO/ForkPoolWorker-3] Task nepac.model.NepacProcessCelery._processMission[d3d42d6d-b51c-441a-a99b-6c2f7506a1c3] succeeded in 0.5997888837009668s: {'VIIRS-SNPP': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:29,215: WARNING/ForkPoolWorker-3] MISSION: ETOPO1-BED, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:29,225: INFO/ForkPoolWorker-3] Task nepac.model.NepacProcessCelery._processMission[13452cae-bb81-4c5e-ae45-ce7b1d5d2fec] succeeded in 0.010194243863224983s: {'ETOPO1-BED': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [-2.0]}}
[2023-02-02 11:09:29,226: WARNING/ForkPoolWorker-3] MISSION: PO-SST, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:29,227: WARNING/ForkPoolWorker-3] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:489: UserWarning: Invalid date: 2001-09-11 20:02:00. All values will be no_data values. Valid date: DatetimeIndex(['2016-01-01', '2016-01-02', '2016-01-03', '2016-01-04',
               '2016-01-05', '2016-01-06', '2016-01-07', '2016-01-08',
               '2016-01-09', '2016-01-10',
               ...
               '2023-01-24', '2023-01-25', '2023-01-26', '2023-01-27',
               '2023-01-28', '2023-01-29', '2023-01-30', '2023-01-31',
               '2023-02-01', '2023-02-02'],
              dtype='datetime64[ns]', length=2590, freq='D')
  warnings.warn(msg)

[2023-02-02 11:09:29,227: WARNING/ForkPoolWorker-3] /panfs/ccds02/nobackup/people/cssprad1/projects/nepac/final_production_testing/hotfix_path/nepac/model/Retriever.py:404: UserWarning: Could not download requested file from mission: PO-SST
  warnings.warn(msg)

[2023-02-02 11:09:29,227: WARNING/ForkPoolWorker-3] /usr/local/ilab/nepac_datasets/POSST.nc
[2023-02-02 11:09:29,228: WARNING/ForkPoolWorker-3] False
[2023-02-02 11:09:29,238: INFO/ForkPoolWorker-3] Task nepac.model.NepacProcessCelery._processMission[a3e6d8ea-455f-4930-8070-f4386caa7931] succeeded in 0.012637477368116379s: {'PO-SST': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [-9998.0]}}
[2023-02-02 11:09:29,240: WARNING/ForkPoolWorker-3] MISSION: OC-CCI, TDL: ['20:02:00', '09/11/2001', '30.362', '-89.029']
[2023-02-02 11:09:29,294: INFO/ForkPoolWorker-2] Task nepac.model.NepacProcessCelery._processMission[df6cc49f-53a6-4b69-b215-a963d3709422] succeeded in 0.29678594693541527s: {'OI-SST': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [28.15999984741211]}}
[2023-02-02 11:09:29,573: INFO/ForkPoolWorker-8] Task nepac.model.NepacProcessCelery._processMission[126dd90f-ec26-4ee9-8a08-0c79e1f03241] succeeded in 0.75136773660779s: {'VIIRS-JPSS1': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}}
[2023-02-02 11:09:30,190: INFO/ForkPoolWorker-6] Task nepac.model.NepacProcessCelery._processMission[d2651a42-789e-46fc-8fb9-b27ec4d05ee7] succeeded in 3.064138785004616s: {'MODIS-Aqua': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, 44.52199935913086, -9999.0, -9999.0]}}
[2023-02-02 11:09:30,288: INFO/ForkPoolWorker-9] Task nepac.model.NepacProcessCelery._processMission[54798822-8441-44bc-9c58-01e3f192a956] succeeded in 2.571212852373719s: {'MODIS-Aqua': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, 54.78199768066406, -9999.0, -9999.0]}}
[2023-02-02 11:09:30,307: INFO/ForkPoolWorker-10] Task nepac.model.NepacProcessCelery._processMission[a2d72705-9018-48ec-8e9d-4d65e2ad89eb] succeeded in 2.451432652771473s: {'MODIS-Terra': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, 37.18000030517578, -9999.0, -9999.0]}}
[2023-02-02 11:09:30,420: INFO/ForkPoolWorker-7] Task nepac.model.NepacProcessCelery._processMission[6c62099d-2333-400e-9ca9-214d888c4faa] succeeded in 3.2910226695239544s: {'MODIS-Terra': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}}
[2023-02-02 11:09:30,420: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processTimeDate[18c6a655-9e2e-48a4-8cc6-e1ebd388b275] received
[2023-02-02 11:09:30,423: INFO/ForkPoolWorker-8] Task nepac.model.NepacProcessCelery._processTimeDate[18c6a655-9e2e-48a4-8cc6-e1ebd388b275] succeeded in 0.0017862394452095032s: {'ETOPO1-BED': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-1.0]}, 'MODIS-Aqua': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, 44.52199935913086, -9999.0, -9999.0]}, 'MODIS-Terra': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}, 'OC-CCI': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}, 'OI-SST': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [28.60999870300293]}, 'PO-SST': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9998.0]}, 'VIIRS-JPSS1': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}, 'VIIRS-SNPP': {'11:55:00,08/26/2009,-0.40728,117.568,9.1': [-9998.0, -9998.0, -9998.0, , ...]}}
[2023-02-02 11:09:30,815: INFO/ForkPoolWorker-3] Task nepac.model.NepacProcessCelery._processMission[53204294-0ed8-49ed-8a21-d525e54710b2] succeeded in 1.5753616895526648s: {'OC-CCI': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [0.0022871531546115875, 0.0010946310358121991, 0.0027503997553139925, 0.0009855962125584483, 0.004398021847009659, 0.0010821012547239661, 0.0051917401142418385, 0.00033092329977080226, 0.008722102269530296, 0.00035021125222556293, 0.005478173028677702, 0.0002335079334443435]}}
[2023-02-02 11:09:30,831: INFO/ForkPoolWorker-1] Task nepac.model.NepacProcessCelery._processMission[03a30b9a-e515-4aba-8493-e5f3723614d5] succeeded in 2.3311447333544493s: {'MODIS-Terra': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [0.9801999926567078, 0.0017820000648498535, 0.00274600088596344, 0.004194002598524094, 0.005017999559640884, 0.008549999445676804, 0.009662002325057983, 0.009414002299308777, 0.00790800154209137, 0.006581999361515045, 0.006287999451160431, 0.001814599963836372, -9999.0, -9999.0, 753.0]}}
[2023-02-02 11:09:30,832: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processTimeDate[4150a0e7-6d9a-47b2-b94f-7ab4bb9dcd01] received
[2023-02-02 11:09:30,835: INFO/ForkPoolWorker-8] Task nepac.model.NepacProcessCelery._processTimeDate[4150a0e7-6d9a-47b2-b94f-7ab4bb9dcd01] succeeded in 0.0020200759172439575s: {'ETOPO1-BED': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [-2.0]}, 'MODIS-Aqua': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}, 'MODIS-Terra': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [0.9801999926567078, 0.0017820000648498535, 0.00274600088596344, 0.004194002598524094, 0.005017999559640884, 0.008549999445676804, 0.009662002325057983, 0.009414002299308777, 0.00790800154209137, 0.006581999361515045, 0.006287999451160431, 0.001814599963836372, -9999.0, -9999.0, 753.0]}, 'OC-CCI': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [0.0022871531546115875, 0.0010946310358121991, 0.0027503997553139925, 0.0009855962125584483, 0.004398021847009659, 0.0010821012547239661, 0.0051917401142418385, 0.00033092329977080226, 0.008722102269530296, 0.00035021125222556293, 0.005478173028677702, 0.0002335079334443435]}, 'OI-SST': {'20:02:00,09/11/2001,30.362,-89.029,11.5187': [28.1599998..., ...}}
[2023-02-02 11:09:57,158: WARNING/ForkPoolWorker-5] Retrying (Retry(total=4, connect=None, read=None, redirect=2, status=None)) after connection broken by 'ReadTimeoutError("HTTPSConnectionPool(host='rsg.pml.ac.uk', port=443): Read timed out. (read timeout=29.78619746863842)")': /thredds/ncss/CCI_ALL-v5.0-DAILY?var=Rrs_412&var=Rrs_443&var=Rrs_490&var=Rrs_510&var=Rrs_560&var=Rrs_665&var=Rrs_412_rmsd&var=Rrs_443_rmsd&var=Rrs_490_rmsd&var=Rrs_510_rmsd&var=Rrs_560_rmsd&var=Rrs_665_rmsd&var=kd_490&east=-75.05&west=-77.05&north=38.5&south=36.5&horizStride=1&time_start=1998-08-10T00%3A00%3A00Z&time_end=1998-08-10T23%3A59%3A59Z&timeStride=1
[2023-02-02 11:09:58,169: WARNING/ForkPoolWorker-4] Retrying (Retry(total=4, connect=None, read=None, redirect=2, status=None)) after connection broken by 'ReadTimeoutError("HTTPSConnectionPool(host='rsg.pml.ac.uk', port=443): Read timed out. (read timeout=29.78475526534021)")': /thredds/ncss/CCI_ALL-v5.0-DAILY?var=Rrs_412&var=Rrs_443&var=Rrs_490&var=Rrs_510&var=Rrs_560&var=Rrs_665&var=Rrs_412_rmsd&var=Rrs_443_rmsd&var=Rrs_490_rmsd&var=Rrs_510_rmsd&var=Rrs_560_rmsd&var=Rrs_665_rmsd&var=kd_490&east=118.608&west=116.608&north=0.32492&south=-1.67508&horizStride=1&time_start=2009-08-15T00%3A00%3A00Z&time_end=2009-08-15T23%3A59%3A59Z&timeStride=1
[2023-02-02 11:09:58,533: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processTimeDate[dd575f92-70e0-42a1-a4ab-cd8dd4434a4c] received
[2023-02-02 11:09:58,534: INFO/ForkPoolWorker-5] Task nepac.model.NepacProcessCelery._processMission[536f32ec-6c68-48f3-a953-da64e89e39d8] succeeded in 31.412554562091827s: {'OC-CCI': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}}
[2023-02-02 11:09:58,536: INFO/ForkPoolWorker-8] Task nepac.model.NepacProcessCelery._processTimeDate[dd575f92-70e0-42a1-a4ab-cd8dd4434a4c] succeeded in 0.0020695533603429794s: {'ETOPO1-BED': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-17.0]}, 'MODIS-Aqua': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}, 'MODIS-Terra': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}, 'OC-CCI': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}, 'OI-SST': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9999.0]}, 'PO-SST': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0]}, 'VIIRS-JPSS1': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}, 'VIIRS-SNPP': {'13:00:00,08/10/1998,37.5,-76.05,4.88': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998...., ...]}}
[2023-02-02 11:10:00,721: INFO/MainProcess] Task nepac.model.NepacProcessCelery._processTimeDate[2ccb7e35-ad05-46f3-8a24-a9c89226276d] received
[2023-02-02 11:10:00,722: INFO/ForkPoolWorker-4] Task nepac.model.NepacProcessCelery._processMission[eed00858-cedf-40e3-ab4b-94417ed07af3] succeeded in 32.58556943759322s: {'OC-CCI': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}}
[2023-02-02 11:10:00,724: INFO/ForkPoolWorker-8] Task nepac.model.NepacProcessCelery._processTimeDate[2ccb7e35-ad05-46f3-8a24-a9c89226276d] succeeded in 0.0012763850390911102s: {'ETOPO1-BED': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-15.0]}, 'MODIS-Aqua': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, 54.78199768066406, -9999.0, -9999.0]}, 'MODIS-Terra': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, 37.18000030517578, -9999.0, -9999.0]}, 'OC-CCI': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0, -9999.0]}, 'OI-SST': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [28.60999870300293]}, 'PO-SST': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9998.0]}, 'VIIRS-JPSS1': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0, -9998.0]}, 'VIIRS-SNPP': {'10:30:00,08/15/2009,-0.67508,117.608,11.6': [-9998.0, , ...]}}
In ILProcessController.__exit__() 242

```