## 2020-10-26 Running individual quanta in a QuantumGraph
As Jim B. showed in his [Rubin Operations Bootcamp tutorial](https://github.com/lsst-dm/obs-bootcamp-2020-bosch-tutorial/blob/master/command-line-tutorial.md), one can execute a pipeline by providing the `--pipeline` option to the `pipetask run` command.  Alternatively, if one has a QuantumGraph pickle file, that can be specified instead of the yaml definition:
```
$ pipetask run -b gen3-repo/ -i LSSTCam-imSim/raw/all,LSSTCam-imSim/ca
lib,ref_cat,skymaps/imsim --output-run shared/single_ccd_DRP --qgraph DRP_3828_24_177.pickle 
ctrl.mpexec.cmdLineFwk INFO: QuantumGraph contains 11 quanta for 11 tasks
conda.common.io INFO: overtaking stderr and stdout
conda.common.io INFO: stderr and stdout yielding back
isr INFO: Converting exposure to floating point values.
isr INFO: Assembling CCD from amplifiers.
isr INFO: Applying bias correction.
isr INFO: Applying crosstalk correction.
isr.crosstalk INFO: Applying crosstalk correction.
...
```

## 2020-10-25 Generating QuantumGraphs with Gen3

In this post, we'll generate a QuantumGraph from a yaml pipeline definition using Gen3 tools that will run on DC2 data.
This will be done with `lsst_distrib w_2020_43`.

### Setting up a Gen3 repo from an existing Gen2 repo
1. Assuming `w_2020_43` is set up, we clone a copy of the `LSSTDESC/gen3_workflow` repo, checkout the `u/jchiang/gen3_scripts` branch and set it up:
```
$ git clone git@github.com:LSSTDESC/gen3_workflow.git
$ cd gen3_workflow
$ git checkout u/jchiang/gen3_scripts
$ setup -r . -j
```
2. In our work area, we set up a small Gen2 test repo with DC2 data.  For doing development and testing, it's probably better to ingest just enough data to cover a single patch in all six bands.  This will mean 3-4 visits per band, covering the selected patch so that there are no unobserved regions from the inter-CCD gaps present in single visit data.   Note that the flats in the Gen2 CALIB folder will need to be updated with physical filter names in order to work with recent `lsst_distrib` weeklies. Assuming the Gen2 repo is named `gen2-repo`, we'll use the `butler create` command to make a Gen3 repo to receive the converted data. By default, this will create a repo with an sqlite3-based registry file which should be sufficient for a small amount of data:
```
$ ls gen2-repo
CALIB  calibrations  _mapper  raw  ref_cats  registry.sqlite3
$ butler create gen3-repo
$ ls gen3-repo
butler.yaml  gen3.sqlite3
```
3. Ideally, we should be able to use the `butler convert` command to convert our Gen2 repo to a Gen3 version directly, but for now we'll use the `convert_repo.py` script to convert the raw files, the calibs, and the reference catalogs.  (The script will need some minor editing if the repos aren't called `gen2-repo` and `gen3-repo`, respectively):
```
$ python $GEN3_WORKFLOW_DIR/scripts/gen3_scripts/convert_gen2-repo.py
```
Note that this script doesn't convert the brighter-fatter kernels in the `gen2-repo/calibrations` folder or the full sky-frame images in `gen2-repo/CALIB/SKY` folder.  Those aren't needed for now to run the Gen3 processing.
4. An existing skymap in the Gen2 repo could, in principle, be converted, but it's easier for now to simply create it from scratch.  For this, we'll use the `gen3_workflow/config/makeSkyMap.py` config file.  That config file is a slightly modified version of the one currently in `obs_lsst/config`:
```
$ makeGen3Skymap.py gen3-repo skymaps/imsim --config-file $GEN3_WORKFLOW_DIR/config/makeSkyMap.py
```
5. At this point, there are various collections in `gen3-repo`:
```
$ butler query-collections gen3-repo
collections:
- LSSTCam-imSim/raw/all
- LSSTCam-imSim/calib
- LSSTCam-imSim/calib/unbounded
- LSSTCam-imSim/calib/gen2/2022-08-06
- LSSTCam-imSim/calib/gen2/2022-01-01
- ref_cat
- skymaps/imsim
```
### Generating a QuantumGraph from a yaml pipeline definition
In `gen3_workflow/pipelines`, we have versions of the yaml files for the DRP pipeline that have been modified to work with DC2 data Specifically, they've been updated with the configs to map the physical filter names to the band names in the reference catalogs we're using:
```
$ cat $GEN3_WORKFLOW_DIR/pipelines/DRP.yaml 
description: DRP
inherits:
  - location: $GEN3_WORKFLOW_DIR/pipelines/ProcessCcd.yaml
  - location: $GEN3_WORKFLOW_DIR/pipelines/Coaddition.yaml
  - location: $GEN3_WORKFLOW_DIR/pipelines/Multiband.yaml
  - location: $GEN3_WORKFLOW_DIR/pipelines/Forced.yaml

$ cat $GEN3_WORKFLOW_DIR/pipelines/ProcessCcd.yaml 
description: ProcessCcd
instrument: lsst.obs.lsst.LsstImSim
tasks:
  isr: lsst.ip.isr.IsrTask
  charImage: lsst.pipe.tasks.characterizeImage.CharacterizeImageTask
  calibrate:
    class: lsst.pipe.tasks.calibrate.CalibrateTask
    config:
      file: $GEN3_WORKFLOW_DIR/config/calibration_filterMap.py

$ cat $GEN3_WORKFLOW_DIR/config/calibration_filterMap.py
DC2_filterMap = {f'{_}_sim_1.4': f'lsst_{_}_smeared' for _ in 'ugrizy'}
config.astromRefObjLoader.filterMap = DC2_filterMap
config.photoRefObjLoader.filterMap = DC2_filterMap
```
To generate a QuantumGraph for a single tract-patch combination, we use the `pipetask qgraph` command:
```
$ tract=3828
$ patch=24
$ pipeline=DRP

$ pipetask qgraph \
   -d "tract=${tract} AND patch=${patch}" \
   -i "LSSTCam-imSim/raw/all,LSSTCam-imSim/calib,ref_cat,skymaps/imsim" \
   -b gen3-repo \
   --instrument lsst.obs.lsst.LsstCamImSim \
   --pipeline ${GEN3_WORKFLOW_DIR}/pipelines/${pipeline}.yaml \
   --save-qgraph ${pipeline}_${tract}_${patch}.pickle \
   --qgraph-dot ${pipeline}_${tract}_${patch}.dot
py.warnings WARN: /opt/lsst/software/stack/stack/miniconda3-py37_4.8.2-cb4e2dc/Linux64/pipe_base/20.0.0-23-g8900aa8+dfd6ff4ddf/python/lsst/pipe/base/pipelineIR.py:331: UserWarning: Any instrument definitions in imported pipelines are ignored. if an instrument is desired please define it in the top most pipeline
  warnings.warn("Any instrument definitions in imported pipelines are ignored. "

ctrl.mpexec.cmdLineFwk INFO: QuantumGraph contains 368 quanta for 11 tasks
```
The resulting pickle file, `DRP_3828_24.pickle', contains the QuantumGraph composed of the 368 quanta for the 11 separate tasks (e.g., IsrTask, CharacterizeImageTask, etc.) needed to process the data for tract 3828, patch 24.  The file `DRP_3828_24.dot` contains a diagram depicting the DAG of that pipeline with all of the relationships between the tasks and their inputs and outputs.  Even though the repo contains a tiny amount of data (~100 sensor-visits), rendering that DAG would make a rather large diagram.   We can generate the DAG for the DRP processing of a single CCD for a specific visit by adding those to the data selection option:
```
$ pipetask qgraph \
   -d "tract=3828 AND patch=24 AND detector=177 AND visit=192355" \
   -i "LSSTCam-imSim/raw/all,LSSTCam-imSim/calib,ref_cat,skymaps/imsim" \
   -b gen3-repo \
   --instrument lsst.obs.lsst.LsstCamImSim \
   --pipeline ${GEN3_WORKFLOW_DIR}/pipelines/DRP.yaml \
   --save-qgraph DRP_3828_24_177.pickle \
   --qgraph-dot DRP_3828_24_177.dot
```
Here is the resulting diagram:
![](https://user-images.githubusercontent.com/1994473/97138871-623fcd80-1716-11eb-9e29-5bdcc3ef03b2.png)