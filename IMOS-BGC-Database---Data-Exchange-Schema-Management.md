# Purpose 

Ongoing management of the IMOS BGC Database will involve regular harvesting of data from the BGC database at CSIRO (via Geoserver) into the AODN Harvest database. The data harvested will consist of many individual tables (= WFS layers, CSV files). The harvest process relies on previous agreement between CSIRO and AODN about the exact schema for each of these tables. 

This document describes how these schemas are defined, where they are used, and how schema changes are managed. 


# Details to be specified in a schema 

The schema for a table/layer specifies, for each column (or property in WFS terms): 

* The name (case-sensitive) 
* The data type (e.g., integer, floating-point, string, or timestamp) 
* Format (e.g., YYYY-MM-DD for dates) 
* Constraints on values (e.g., must be unique, or missing/null not allowed) 

The schema should also specify a primary key column(s) and may also identify foreign keys (referencing values in another table). 

# Specification format 

Schemas are specified as JSON files following the TableSchema format. 

This format has support in several popular languages, including Python (tableschema or frictionless), R, Java/JavaScript. 


# Schema specification repository 

This is a public GitHub repository: https://github.com/aodn/public-schema   

Project members at both CSIRO and AODN have access to create branches and push commits. Changes to the master branch can only be made via a Pull Request and must be reviewed by another party before it can be merged.  

The schema specifications themselves can be validated automatically at each commit, so that any errors are caught early. TODO: set up GitHub actions to validate schema documents. 


# How the schemas are used 

The schema specifications in the repository are the single point of truth for the agreed data exchange schemas. They are referenced and used at multiple stages of the BGC data workflow, including: 

* CSIRO: To configure and validate WFS layers delivered via the CSIRO Geoserver 
* AODN: To validate CSV files (downloaded from CSIRO Geoserver via WFS) 
* AODN: To set up target schemas in the AODN database to hold the harvested raw data 

All operational processes should ensure the latest version of the schemas on the master branch are used (?). TBD: Decide whether versioning and tags will be used? 


# Schema change workflow 

If a change is required in an existing schema that is already being harvested by AODN, the following steps must be taken to implement the change without breaking the ongoing harvests: 

Changes are committed in a newly created branch in the repository (started from the current master branch). 

A Pull Request (PR) is created, reviews are requested, and all project staff are notified. Changes proposed by CSIRO should be reviewed by AODN staff, and vice versa. 

The PR is reviewed and updated if requested. 

Any corresponding updates required in the AODN ingestion pipelines are prepared and merged. 

Reviewer approves and merges the PR. A new version tag is created automatically (by AODN Jenkins service). 

CSIRO Geoserver is updated to apply the schema changes. The timing of this needs to be coordinated with AODN to allow time for testing and deployment of changes before the next scheduled harvest. 

Harvest of the updated schemas is tested in the AODN testing environment. If there are any problems, they are either fixed immediately, or the CSIRO Geoserver configuration is rolled back to the previous version of the schemas. 

If testing is successful, the new schema version (along with any corresponding pipeline changes) is promoted to the AODN production environment. 
