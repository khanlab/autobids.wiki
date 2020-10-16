# Data overview

Below is an example of the file/folder tree from an autobids study, which has had the postproc3T pipeline run (in this case to generate mriqc, fmriprep, and qsm_sstv BIDS App results).

```
.
├── bids
│   ├── CHANGES
│   ├── code
│   ├── dataset_description.json
│   ├── participants.tsv
│   ├── README
│   ├── sourcedata
│   ├── sub-01
│   ├── sub-02
│   ├── sub-06
│   ├── sub-10
│   └── sub-14
├── etc
│   ├── postproc3T
│   └── JohnDoe_MyImagingStudy
└── postproc3T
    ├── fmriprep_20.2.0
    ├── mriqc_0.15.1
    └── qsm_sstv_v0.1.1

```

## bids

The `bids` folder is a Brain Imaging Data Standard (BIDS) dataset, which is described [here](https://bids.neuroimaging.io/), with the full specification found [here](https://bids-specification.readthedocs.io/en/stable/). In short, in contains all your acquired imaging data, but with images converted into NIFTI, additional metadata as TSV or JSON files, and a standardized file/folder organization. 

The fundamental idea with BIDS is that the filename itself has a suffix to describe the data type (e.g. `T1w` for a T1-weighted image), and the pertinent identifying tags form the rest of the filename, in the format `key-value`, with the tags and suffix separated by underscores (`_`).  These files are organized by subject (and optionally session), then by modality (e.g. `anat` for anatomical, `dwi` for diffusion, `func` for functional`). 

E.g. the T1-weighted MPRAGE image for subject 01 is:
```
bids/sub-01/anat/sub-01_acq-MPRAGE_run-01_T1w.nii.gz
```

This standardization ensures the data is self-described, and allows you to run automated pipelines that are BIDS-aware, and also to easily share your data with collaborators or more broadly.

**Note 1:** _The raw DICOM data from your study can be found in the `bids/sourcedata` folder, with dicoms for each scan archived into separate tar files._

**Note 2:** _If you are sharing your data publicly, you should enable defacing (described below), and make sure you don't share the `sourcedata` folder._

## etc

This folder contains any autobids configuration files and pipelines. 

### Study Configuration File

The study configuration file is a text file named as `PI_PROJECT`, where `PI` is the PI name on the dicom server, and `PROJECT` is the project name. This file specifies how the subject IDs are parsed from the Patient Name dicom tag, what heuristic is used for conversion to bids, what version of `tar2bids` is used for the conversion, path to the post-processing script to run, and ID of the Globus datashare and any e-mail addresses to use for the notification e-mails. 

Example study configuration file `etc/JohnDoe_MyImagingStudy`:
```
#!/bin/bash

#search string for patientname
SUBJ_EXPR=*_MRI{subject}  

#output folder
BIDS_DIR=$AUTOBIDS_DATA/JohnDoe/MyImagingStudy/bids

#tar2bids container/version to use
TAR2BIDS_IMG=`shub-cache docker://khanlab/tar2bids:v0.0.5g`

#heudiconv heuristic to use (if custom, should provide absolute path to the etc folder)
HEURISTIC=cfmm_base.py

#post-processing script to use (if custom, should provide absolute path to the etc folder)
POST_BIDS_PIPELINE=$AUTOBIDS_DATA/JohnDoe/MyImagingStudy/etc/postproc3T

#Globus share endpoint ID
GLOBUS_BIDS_ENDPOINT=250b70c0-0f0c-11eb-893c-0a5521ff3f4b

#email(s) to use for notification (can provide multiple addresses, separated by comma)
EMAIL_NOTIFICATION=alik@robarts.ca

```

## Post-processing output:

There are a number of standardized pipelines, or BIDS Apps, that are run to process your data. Here I am referring these as **post**-processing, as they done **after** bids conversion, but in the larger context of neuroimaging analysis these pipelines are really considered to be **pre**-processing pipelines, as they perform the minimal amount of pre-processing that can be done in an automated fashion and are designed to be robust enough to be run correctly without user intervention as long as your data are acquired in a typical fashion (i.e. typical resolutions, whole brain field of view etc).

Pipelines are run by specifying a master script, which in turn submits jobs for running various BIDS Apps, depending on what datatypes are present in the data. E.g. if multi-echo `GRE` data is present in your pipeline, the postproc3T pipeline will execute the `qsm_sstv_0.1.1` pipeline to perform QSM mapping.

The post processing scripts will produce data in a top-level folder, with the same name as the post-processing script. Inside this folder, each sub-pipeline that is run will generate data in a subfolder with the `AppName_Version` folder name.  

As an example, here is the output from the postproc3T pipeline on a dataset that included T1w and GRE images:
```
postproc3T/
├── fmriprep_20.2.0
├── mriqc_0.15.1
└── qsm_sstv_v0.1.1
```

**Note:** _This aspect of autobids is still under active development, and is likely to change in the near future_

## Links to documentation for pipelines
- `fmriprep`: https://fmriprep.org/en/stable/
- `mriqc`: https://mriqc.readthedocs.io/en/latest/index.html
- `qsm_sstv`: https://github.com/AlanKuurstra/qsm_sstv
- `prepdwi`: https://prepdwi.readthedocs.io/en/latest/