[Home](Home) / [Data Model](Data-Model)

The high level data model incorporates a number of the MVP components identified during the analysis phase particulary around the `time machine` feature to extract instances and the additional validations associated to the data preparation prior to the data being pushed to the application where there may be errors.

### Bird's eye view
* `STG_` prefix references raw tables extrated and ingested into the cloud solution database. The provision of this data is the responisbility of the source system and its availaility 
* `ARC_` prefix references archive data. This will have an agreed retention period as this data will be sizeable over time. 
* `T_BATCH` is a control tables that provides an auditing of execution of jobs from ingestion to normalisation. This table can be referenced to retrieve data stored in the `ARC_` tables for re-processing 
* `T_BATCH_VALIDATIONS` is a control table that will have rules associated to ensure data integrity in the normalised tables, e.g. source a target count compares, non null dropdowns etc...

All other tables support the Timetable Viewer and Admin Portal application.

All data transferred to the Timetable Viewer database is non identifiable data and as such there are no Privacy/GDPR concerns. All raw source data will be provided and maintained by the Sponsor, and it will be made available to the SaaS solution using read-only database views over a secured VPN accesss (see Data Architecture `Option 4. Get - Sync`).

![image](https://github.com/user-attachments/assets/cf49af65-0be8-4e4a-bfa0-8fa5aba0d05f)


