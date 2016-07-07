# ctgov_r_pkg
This is an R package for accessing data from [ClinicalTrials.Gov](clinicaltrials.gov) _(Data is as of March 2016)_ . 

## Package Name
CTGovData

## Package description
 * Package Name: CTGovData
 * Type: Package
 * Desc: Package is developed with an intention for ease of access to trials information for data analysis.
 * Version: 0.1.0.9000
 * Date: 2016-07-04
 * Authors: Rishi Solanki 
 * Email: rsolanki@seas.upenn.edu
 * Description: This package contains datasets from ClinicalTrials.GOV viz.
  * *  Trial data
     1. Raw data: 
         `NCT_ID`,
         `DOWNLOAD_DATE`,
         `DOWNLOAD_DATE_DT`,
         `ORG_STUDY_ID`,
         `BRIEF_TITLE`,
         `OFFICIAL_TITLE`,
         `ACRONYM`,
         `SOURCE`,
         `HAS_DMC`,
         `OVERALL_STATUS`,
         `START_DATE`,
         `COMPLETION_DATE`,
         `COMPLETION_DATE_TYPE`,
         `PRIMARY_COMPLETION_DATE`,
         `PRIMARY_COMPLETION_DATE_TYPE`,
         `PHASE`,
         `STUDY_TYPE`,
         `STUDY_DESIGN`,
         `NUMBER_OF_ARMS`,
         `NUMBER_OF_GROUPS`,
         `ENROLLMENT_TYPE`,
         `ENROLLMENT`,
         `BIOSPEC_RETENTION`,
         `BIOSPEC_DESCR`,
         `GENDER`,
         `MINIMUM_AGE`,
         `MAXIMUM_AGE`,
         `HEALTHY_VOLUNTEERS`,
         `SAMPLING_METHOD`,
         `STUDY_POP`,
         `VERIFICATION_DATE`,
         `LASTCHANGED_DATE`,
         `FIRSTRECEIVED_DATE`,
         `IS_SECTION_801`,
         `IS_FDA_REGULATED`,
         `WHY_STOPPED`,
         `HAS_EXPANDED_ACCESS`,
         `FIRSTRECEIVED_RESULTS_DATE`,
         `URL`,
         `TARGET_DURATION`,
         `STUDY_RANK`,
         `LIMITATIONS_AND_CAVEATS`
      2. Processed data:
         `NCT_ID`,
         `BRIEF_TITLE`,
         `OFFICIAL_TITLE`,
         `SOURCE`,
         `OVERALL_STATUS`
         `START_DATE`,
         `COMPLETION_DATE`,
         `PHASE`,
         `ENROLLMENT`,
         `WHY_STOPPED`,
         `AGENCY`,
         `CONDITION`
  * *  Location data
       1.  Variables: `FACILITY_ID`, `NCT_ID`, `STATUS`, `FACILITY_NAME`, `CITY`, `STATE`, `ZIP`, `COUNTRY`
  * *  Sponsor data 
       1. Variables:`SPONSOR_ID`, `NCT_ID`, `SPONSOR_TYPE`, `AGENCY`, `AGENCY_CLASS`
  * *  Condition data:
       1. Variables: `CONDITION_ID`, `NCT_ID`, `CONDITION`
* License: 
* Imports:
    `plyr`,
    `zoo`,
    `maps`
* LazyData: TRUE
* RoxygenNote: 5.0.1.9000 `



