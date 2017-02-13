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

1. the resting fMRI timeseries;

2. the output of the anatomical processing stream (ANTs Cortical Thickness), which enables registration of subject-specific images to a standard template;

3. 

Examine each of the below cohort files, and 

>This cohort file is **VALID**
```
SUBJ001,SCAN001
SUBJ001,SCAN002
SUBJ002,SCAN001
```

‌‌ 

>This cohort file is **VALID**
```
STUDY1,SUBJ001,SCAN001
STUDY2,SUBJ001,SCAN002
STUDY1,SUBJ002,SCAN001
```

‌‌ 

>This cohort file is **VALID**. A cohort file with all input paths explicated will always be valid because it does not rely upon uniformity
```
SUBJ001,SCAN001,/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/,/data/processed/dico/SUBJ001/SCAN001/
SUBJ001,SCAN002,/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/,
SUBJ002,SCAN001,/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/,/data/processed/dico/SUBJ002/SCAN001/
```

‌‌ 

>This cohort file is **INVALID** because the columns corresponding to image paths precede the columns corresponding to subject identifiers.
```
/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/,SUBJ001,SCAN001
/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/,SUBJ001,SCAN002
/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/,SUBJ002,SCAN001
```

‌‌ 

>This cohort file is **INVALID** because the set of subject identifiers is identical for the first two inputs.
```
SUBJ001,/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/,/data/processed/dico/SUBJ001/SCAN001/
SUBJ001,/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/,
SUBJ002,/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/,/data/processed/dico/SUBJ002/SCAN001/
```

‌‌ 

>This cohort file is **INVALID** because it does not specify subject identifiers.
```
/data/raw/nifti/SUBJ001/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN001/
/data/raw/nifti/SUBJ001/SCAN002/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ001/SCAN002/
/data/raw/nifti/SUBJ002/SCAN001/rest/rest.nii.gz,/data/processed/anat/antsCorticalThickness/SUBJ002/SCAN001/
```

### Preparation



### Use