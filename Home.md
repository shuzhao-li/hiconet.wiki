The main HiCoNet package is led by Shuzhao Li. 

Test server is running on AWS EC2.

A server that takes web based input (two or more data matrices, minimal user fields), gives the queue to workers, and display result after a worker finishes (JSON returned). A Docker container will be built.

## Planning

Building Docker container (Steve).

Application to ImmPort datasets (Amnah).

Updating UI.
Add time_difference feature (SL)

## thoughts

Matching samples/subjects:
    DataSets are rarely complete. Sample matching is done on the fly when needed.
The biosample table typically found in ImmPort:
    BIOSAMPLE_ACCESSION    DESCRIPTION    NAME    PLANNED_VISIT_ACCESSION    STUDY_ACCESSION    STUDY_TIME_COLLECTED    STUDY_TIME_COLLECTED_UNIT    STUDY_TIME_T0_EVENT    STUDY_TIME_T0_EVENT_SPECIFY    SUBJECT_ACCESSION    SUBTYPE    TYPE    WORKSPACE_ID

default integration schema:
    btw all data types and all time points
    users can specifiy the schema too.
    
    If data are normalized to baseline values, a new society is derived from old society.

        ? Requiring _Minimal_Sample_Number,
        ? Check of data quality and imputation will be added later.



## Note
To change number of permutation for now -
in hiconet.input_functions:
NUM_PERMUTATION = 200