# ctgov_r_pkg
This is an R package for accessing data from [ClinicalTrials.Gov](clinicaltrials.gov) _(Data as of March 2016)_ . 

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
  * Trial data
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
  * Location data
       1.  Variables: `FACILITY_ID`, `NCT_ID`, `STATUS`, `FACILITY_NAME`, `CITY`, `STATE`, `ZIP`, `COUNTRY`
  * Sponsor data 
       1. Variables:`SPONSOR_ID`, `NCT_ID`, `SPONSOR_TYPE`, `AGENCY`, `AGENCY_CLASS`
  * Condition data:
       1. Variables: `CONDITION_ID`, `NCT_ID`, `CONDITION`
* Functions:
      * `read_raw_clinical_data()`
      * `read_processed_clinical_data()`
      * `read_location_data()`
      * `read_condition_data()`
      * `read_sponsor_data()`
      * `search_clinical_trial(kterm)`
         * @param kterm Disease or primary condition under observation
         * @return A list of Clinical trial processed table only specific to the kterm
      * `search_locations(kterm)`
         * @param kterm Disease or primary condition under observation
         * @return A list of Clinical trial location processed table only specific to the kterm
      * `get_k_value(location, kterm="", start_date, end_date, phase="")`
         * @description Get K piecewise function based on kterm and location
         * @param location Facility city
         * @param kterm Disease or primary condition under observation. Default is blank
         * @param start_date e.g. Jan 2012
         * @param end_date e.g. March 2013 
         * @param phase 0 for Phase 0, Phase 1, Phase 1/Phase 2, Phase 2 and 1 for Phase 3, Phase 4 and Phase 2/Phase 3.                 Default is blank
         * @return A list containing count of trials in operation per month between start and end date
      * `plot_k_values(get_k_value_op, start_date, end_date, kterm = "", location = "")`
         * @description Plot get_k_value output as a step function
         * @param location Facility city Default is blank
         * @param kterm Disease or primary condition under observation. Default is blank
         * @param start_date e.g. Jan 2012
         * @param end_date e.g. March 2013 
         * @param phase 0 for Phase 0, Phase 1, Phase 1/Phase 2, Phase 2 and 1 for Phase 3, Phase 4 and Phase 2/Phase 3.                 Default is blank
         * @return A list containing count of trials in operation per month between start and end date
* License: 
* Imports:
    `plyr`,
    `zoo`,
    `maps`
* LazyData: TRUE
* RoxygenNote: 5.0.1.9000 `



