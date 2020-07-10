This page describes the set of tests that are being run on DC2 data to understand how to work with the `gen3` butler.

## Test setup

Tests are run at CC-IN2P3. The initial goal was to convert the full Run2.2i from `gen2` to `gen3` but it turned out that this approach is not practical due to the prohibitive conversion time. We then decided to concentrate on a subset of `Run2.2i` containing 10 visits per filter, all corresponding to tract 3078, patch (4,5). 
```
VISITS = {
    3078: {
    	"u": [
    		 179239, 180007, 200934, 217677, 2348, 235896, 235897, 235898, 
    		 277064, 277065
    	],
        "g": [
            159469, 185733, 193777, 193810, 193811, 193819, 221618, 400421, 
            400422, 400457
        ],
        "r": [
            185772, 185820, 193190, 193236, 193802, 193837, 202586, 212242,
            212243, 212703
        ],
        "i": [
            184839, 184884, 192357, 204713, 211131, 211133, 211134, 214436,
            214471, 227985
        ],
        "z": [
            13289, 209058, 209066, 209091, 237907, 240855, 303558, 32683,
            426663, 443964
        ],
        "y": [
            166960, 167880, 169761, 169766, 169768, 169814, 189283, 190289,
            190612, 190624
        ],
    },
}
```
 
A dedicated `gen2` repository has been created with links to the original `Run2.2i` production repository and a copy of `registry.sqlite3`.
```
cca010[0] pwd
/sps/lsst/data/boutigny/DC2/Run2.2i
cca010[0] ls -l
total 698432
lrwxrwxrwx  1 boutigny lsst        45 May 12 18:23 CALIB -> /sps/lssttest/datasets/desc/DC2/Run2.2i/CALIB
-rw-r--r--  1 boutigny lsst        32 May 12 18:30 _mapper
lrwxrwxrwx  1 boutigny lsst        31 May 12 18:23 calibrations -> CALIB/bfkernels-v1/calibrations
lrwxrwxrwx  1 boutigny lsst        58 May 15 12:39 raw -> /sps/lssttest/dataproducts/desc/DC2/Run2.2i/v19.0.0-v1/raw
drwxr-sr-x  2 boutigny lsst       512 May 12 18:24 ref_cats
-rw-r-----  1 boutigny lsst 714809344 May 12 18:28 registry.sqlite3
lrwxrwxrwx  1 boutigny lsst        60 May 19 17:07 rerun -> /sps/lssttest/dataproducts/desc/DC2/Run2.2i/v19.0.0-v1/rerun
```

It is not possible to use the original production Run2.2i repository because the `registry.sqlite3` has to be converted to a more recent format (see: https://community.lsst.org/t/change-to-visit-definition-for-lsstcam-and-latiss/4014) and we don't want to interfere with the on-going production.
```
begin;
alter table raw add column controller text;
alter table raw add column obsid text;
alter table raw add column expGroup text;
alter table raw add column expId int;
update raw set controller = 'S', obsid = visit, expGroup = cast(visit as text), expId = visit;
create unique index u_raw on raw (expId, detector, visit);
commit;
```

## Creation of the gen3 butler

We work in `/sps/lsst/data/boutigny/DC2` and the `gen3` root directory is `Run2.2i-gen3`
To create the butler we need a `yaml` file with the description of the butler:
```
cca010[0] cat butler.yaml
datastore:
  cls: lsst.daf.butler.datastores.posixDatastore.PosixDatastore
  records:
    table: posix_datastore_records
  root: <butlerRoot>
registry:
  db: postgresql://ccdbtcl02.in2p3.fr:6546/lsst
```
Where `lsst` in the `db` entry is the name of the database.
One can also specify a specific schema from this database with something like:

```
registry:
  db: postgresql://ccdbtcl02.in2p3.fr:6546/lsst
  namespace: lsst_27
```

Remark 1: Be careful with the notion of "schema" in postgres which is confusing with respect to other database system. Namespace is less misleading.

Remark 2: From Michele Gower: _"You can pass this as the seed config to the butler create and/or use it with the DAF_BUTLER_CONFIG_PATH (for when an individual may be hopping between different schemas on different runs)"_

For these tests we are using a `PosixDatastore` and a `PostgreSQL` database centrally managed by CC-IN2P3. The credentials to access the database should reside in `$HOME/.lsst/db-auth.yaml` with permissions set to u+rw.  Example format of the db-auth.yaml is available in the [daf_butler repo](https://github.com/lsst/daf_butler/blob/master/tests/config/dbAuth/db-auth.yaml). 

We can considerably accelerate the ingestion time by switching off the checksum control. This is done by adding:
```
checksum: false
```
in the `datastore` section of the yaml butler configuration file

The command to create the butler is: 

```butler create --seed-config butler.yaml Run2.2i-gen3```

`Run2.2i-gen3` is the root location of the butler.

We then need to register the `obs_lsst imsim` instrument with:

```butler register-instrument -i lsst.obs.lsst.LsstImSim  Run2.2i-gen3``` 

Up to at least `w_2020_22` this will fail for any non sqlite3 based butler (postgres or Oracle) due to a bad column specification in the `instrument` table. In order to fix this, we need to pass the following SQL commands to the database:

```
ALTER TABLE instrument ALTER COLUMN visit_max TYPE BIGINT;
ALTER TABLE instrument ALTER COLUMN exposure_max TYPE BIGINT;
```
and repeat `butler register-instrument -i lsst.obs.lsst.LsstImSim  Run2.2i-gen3` a second time.

This is fixed from `w_2020_24`.

As of `w_2020_27` this is now ```butler register-instrument Run2.2i-gen3 lsst.obs.lsst.LsstImSim```

## Reseting the registry database

In order to restart from a fresh registry one has to drop and re-create the database using the following SQL commands (assuming that the database name is `lsst`):

```
Not enough apparently, had to:
DROP SCHEMA lsst CASCADE;
CREATE SCHEMA lsst;
GRANT ALL ON SCHEMA lsst TO postgres;
GRANT ALL ON SCHEMA lsst TO lsst;
```
## Fix obs_lsst/imsim to be backward compatible 
A recent `obs_cfht` package is mandatory (one compatible with the weekly version in use) for these tests but there is an incompatibility with the raw image file naming convention defined in `obs_lsst/policy/imsimMapper.yaml`.

Assuming that we are working with `w_2020_23` we need to get and build the `obs_lsst` package:

```
git clone https://github.com/lsst/obs_lsst.git -b w.2020.23
cd obs_lsst
setup -k -r .
scons
eups declare -r . -t boutigny
```

Once the package is built we need to edit `policy/imsim/imsimMapper.yaml` by replacing 

```
template: raw/%(run)s/%(raftName)s/%(expId)08d-%(raftName)s-%(detectorName)s-det%(detector)03d.fits[0]
template: raw/%(run)s/%(raftName)s/%(expId)08d-%(raftName)s-%(detectorName)s-det%(detector)03d.fits[%(channel)d]
```

by

```
template: raw/%(run)s/%(raftName)s/%(expId)08d-%(raftName)s-%(detectorName)s-det%(detector)03d-000.fits[0]
template: raw/%(run)s/%(raftName)s/%(expId)08d-%(raftName)s-%(detectorName)s-det%(detector)03d-000.fits[%(channel)d]
```

This change is only necessary when converting a `gen2` butler to a `gen3` one (mappers are specific to `gen2`)

## Converting the gen2 butler

To convert the `Run2.2.i` subset to `gen3` we have used a piece of code derived from `https://github.com/lsst-dm/gen3-hsc-rc2/blob/master/bootstrap.py` (@jim Bosch).
The code adapted to `Run2.2i` is available at: `https://github.com/LSSTDESC/gen3_workflow/blob/u/boutigny/gen3_tests/python/desc/gen3_tests/bootstrap.py`

This is converting the raw and the calib datasets to `gen3`. Note that at the moment this is the only way to ingest calibrations in `gen3`.

## Ingesting skymaps

```
makeGen3Skymap.py Run2.2i-gen3 skymaps/imsim -C makeSkyMap.py
```

where `makeSkyMap.py`is:

```
config.name = "imsim_skymap"
config.skyMap.name = "rings"
config.skyMap["rings"].numRings = 120
config.skyMap["rings"].projection = "TAN"
config.skyMap["rings"].tractOverlap = 1.0/60 # Overlap between tracts (degrees)
config.skyMap["rings"].pixelScale = 0.2
```

## Ingesting ref_cats

ref_cats have been ingested using this piece of code: `https://github.com/LSSTDESC/gen3_workflow/blob/u/boutigny/gen3_tests/python/desc/gen3_tests/ingestRef.py`

## Ingesting raw directly without converting

raw can also be ingested directly using:

```
butler ingest-raws Run2.2i-gen3 -d /sps/lsst/datasets/desc/DC2/Run2.2i/sim/y1-wfd/00 --output-run "raw/imsim"
```

After ingestion the visit(s) should be defined. This is in principle done with the `butler define-visits` command but at the moment (june 2020) this command is looping through all the existing exposures and throw an error if some of them have already been defined. 
The script: `https://github.com/LSSTDESC/gen3_workflow/blob/u/boutigny/gen3_tests/python/desc/gen3_tests/defineVisit.py` allows to define one single visit.

## processCcd

The global processCcd task does not exist for gen3 pipetask. It is rather divided in individual tasks: `isr`, `charImage` and `calibrate`. In order to reproduce processCcd functionalities, one as to create a yaml file containing the following entries:
```
cat pipelines/ProcessCcd.yaml
description: ProcessCcd
instrument: lsst.obs.lsst.LsstImSim
tasks:
  isr: lsst.ip.isr.IsrTask
  charImage: lsst.pipe.tasks.characterizeImage.CharacterizeImageTask
  calibrate: lsst.pipe.tasks.calibrate.CalibrateTask
```
The command to run the equivalent of processCcd on one single CCD is:
```
pipetask run -d "visit = 479656 AND detector = 79" -j 1 -b Run2.2i-gen3_24/butler.yaml -i "calib/imsim,raw/imsim,refcats,skymaps/imsim" -o shared/imsim_output_7 --register-dataset-types -p pipelines/ProcessCcd.yaml --instrument lsst.obs.lsst.LsstImSim
```
There is currently no way to replace a previously created collection, so we need to specify a different output everytime we run the command on the same input dataset. `-o shared/imsim_output_7` is similar to the old `--rerun` in gen2.

## S3 datastore
It is possible to associate an S3 datastore to a gen3 butler. To do so we need first to create the S3 datastore with a bucket using [minio](https://min.io/) for instance. Assuming that `minio` is running on the S3 server:

```
./mc mb myminio/test-02
```

On the client side we first create a set of environment variables to declare the S3 server address and the credentials:
```
export S3_ENDPOINT_URL=http://ip_address:9000
export AWS_ACCESS_KEY_ID=xxxxxxxx
export AWS_SECRET_ACCESS_KEY=yyyyyyy
```

We can then initialize a gen3 butler with the following configuration file:
```
datastore:
  cls: lsst.daf.butler.datastores.s3Datastore.S3Datastore
  checksum: false
  root: s3://test-02
registry:
  db: sqlite:///S3/gen3.sqlite3
```

This will initialize the datastore and will create the registry database (sqlite3 in this case)

From this point all the other stack commands can be run on this butler. For instance:

```
pipetask run -d "visit = 159469 AND detector = 35" -j 1 -b S3://test-02 -i "calib/imsim,raw/imsim,refcats,skymaps/imsim" -o shared/imsim_output --register-dataset-types -p pipelines/ProcessCcd.yaml --instrument lsst.obs.lsst.LsstImSim
```

## Coaddition
In order to run the coaddition task (similar to the old `makeCoaddTempExp` + `assembleCoadd`) one need a pipeline yaml file as the following:

``` 
description: Coaddition
instrument: lsst.obs.lsst.LsstImSim
tasks:
  makeWarpTask:
    class: lsst.pipe.tasks.makeCoaddTempExp.MakeWarpTask
    config:
      matchingKernelSize: 29
      makePsfMatched: True
      modelPsf.defaultFwhm: 7.7
      doApplyExternalPhotoCalib: False
      doApplyExternalSkyWcs: False
      doApplySkyCorr: False
      doWriteEmptyWarps: True
      python: config.warpAndPsfMatch.psfMatch.kernel['AL'].alardSigGauss = [1.0, 2.0, 4.5]
  assembleCoadd: lsst.pipe.tasks.assembleCoadd.CompareWarpAssembleCoaddTask
```

The config entry `makePsfMatched: True` is mandatory for `pipetask` to build the graph sucessfully.
Then the command to run the pipeline is:

```
pipetask run -d "tract = 3078" -j 8 -b Run2.2i-gen3_24/butler.yaml  -o shared/imsim_test_1 --register-dataset-types -p pipelines/Coaddition.yaml --instrument lsst.obs.lsst.LsstImSim
```

Assuming that the `processCcd` step has populated the `shared/imsim_test_1` collection.