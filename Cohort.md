## The XCP cohort

### Context

Performing an analysis with the XCP Engine requires two files: a **design** and a **cohort**. The **design** specifies _the strategies to be deployed_ in the current analysis, while the **cohort** specifies _the subjects to be included_ in the current analysis. In other words, the design specifies the parameters of the analytic pipeline, while the cohort specifies the inputs to the pipeline. The present documentation encompasses the format and preparation of a cohort file that can be parsed by the XCP Engine. It also includes information about how the XCP Engine uses the information in the cohort file to localise outputs.

### Format

A cohort file is formatted as a comma-delimited text file (.csv). Subject data is tabulated in the cohort file for input to the XCP Engine.
* Each **row** of the cohort file corresponds to a single pipeline input (usually a single scan for a single subject).
* Each **column** corresponds to a different datum for each input: either a subject identifier or a path to an input image.
* Any column that is not a path to a file is treated as a subject identifier.
* There are no rules restricting the number of columns that should be present in the cohort file. However, at least one column must be a subject identifier (not a path to a file).
* Each input (row) should have a unique set of identifiers. If any row has the same set of identifiers as a previous row, then the XCP Engine will automatically delete that row in order to prevent a processing conflict.
* Each row should have the same number of columns, but columns may be blank if data is missing.
* Columns corresponding to subject identifiers should precede columns corresponding to input paths.
* At this time, the recommended format for cohort files is as follows:
```
SUBJECT_IDENTIFIER_1,SUBJECT_IDENTIFIER_2,...,PATH_TO_BOLD_TIMESERIES,ANTS_CT_OUTPUT_PATH,OTHER_INPUT_PATH_1,...
```

#### Exercise

Imagine that you want to analyse three resting fMRI timeseries. To analyse these timeseries, you will need:

1. a unique set of identifiers for each input;

2. the resting fMRI timeseries to be analysed;

3. the output of the anatomical processing stream (ANTs Cortical Thickness), which enables registration of subject images to a standard template;

4. processed B0 images for distortion correction, if these are available

Examine each of the below cohort files, and review whether each is **VALID** or **INVALID**.

>
```
SUBJ001,SCAN001
SUBJ001,SCAN002
SUBJ002,SCAN001
```
This cohort file is **VALID** as long as the form of all input paths is standardised (identical except for identifiers). If the form of input paths differs, however, then the cohort file is **INVALID**. Outputs from this cohort will be of the form:
```
/OUTPUTROOT/SUBJ001/SCAN001/MODULE/SUBJ001_SCAN001_OUTPUTNAME.nii.gz
```

‌‌ 

>
```
STUDY1,SUBJ001,SCAN001
STUDY2,SUBJ001,SCAN002
STUDY1,SUBJ002,SCAN001
```
This cohort file is **VALID** as long as the form of all input paths is standardised (identical except for identifiers). If the form of input paths differs, however, then the cohort file is **INVALID**. Outputs from this cohort will be of the form:
```
/OUTPUTROOT/STUDY1/SUBJ001/SCAN001/MODULE/STUDY1_SUBJ001_SCAN001_OUTPUTNAME.nii.gz
```

‌‌ 

>
```
SUBJ001,SCAN001,/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/,/data/processed/dico/SUBJ001/SCAN001/
SUBJ001,SCAN002,/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/,
SUBJ002,SCAN001,/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/,/data/processed/dico/SUBJ002/SCAN001/
```
This cohort file is **VALID**. A cohort file with all input paths explicated will always be valid because it does not require the input paths to conform to a common standard. This cohort file follows the **RECOMMENDED** form defined above. Outputs from this cohort will be of the form (note that this is identical to the first example):
```
/OUTPUTROOT/SUBJ001/SCAN001/MODULE/SUBJ001_SCAN001_OUTPUTNAME.nii.gz
```

‌‌ 

>
```
/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/,SUBJ001,SCAN001
/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/,SUBJ001,SCAN002
/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/,SUBJ002,SCAN001
```
This cohort file is **INVALID** because the columns corresponding to image paths precede the columns corresponding to subject identifiers. Subject identifiers MUST precede image paths in the cohort file.

‌‌ 

>
```
SUBJ001,/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/,/data/processed/dico/SUBJ001/SCAN001/
SUBJ001,/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/,
SUBJ002,/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/,/data/processed/dico/SUBJ002/SCAN001/
```
This cohort file is **INVALID** because the set of subject identifiers is identical for the first two inputs. Every input must have a unique set of identifiers. Adding the SCAN identifier to each input would resolve this and validate the cohort file.

‌‌ 

>
```
/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/
/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/
/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/
```
This cohort file is **INVALID** because it does not specify subject identifiers. Without subject identifiers, the XCP Engine cannot localise outputs for each input.

### Preparation

To prepare a cohort file, first determine the general directory structure of the dataset that you intend to analyse. Locate the timeseries that are to be the primary objects of analysis, and locate any ancillary images and directories to be used in the analysis (for instance, the directory containing transforms between subject space and standard space).

If you already have subject identifiers in a CSV file, then you may use those identifiers to build your cohort file. Otherwise, it will be necessary to obtain identifiers, for instance by extracting appropriate identifying strings from the file paths. When you have located identifiers and relevant files for each pipeline input, write those to the cohort file.

### Use

The XCP Engine uses the identifiers entered in the cohort file to localise outputs for each input.