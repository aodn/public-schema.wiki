# Purpose 

Ongoing management of the IMOS BGC Database involves regular harvesting of data from the BGC database at CSIRO into the AODN Harvest database. The data harvested consists of many individual tables. Each table is served by the CSIRO Geoserver as a Web Feature Service (WFS) layer, and downloaded by AODN in comma-separated-varaibles (CSV) format as the first step of the harvest.

The harvest process relies on previous agreement between CSIRO and AODN about the exact schema for each of these tables. 

This document describes how these schemas are defined, where they are used, and how schema changes are managed. 


# Details to be specified in a schema 

The schema for a table specifies, for each column (or "property" in WFS terms): 
* The name (case-sensitive) 
* The data type (e.g., integer, floating-point, string, or timestamp) 
* Format (e.g., YYYY-MM-DD for dates) 
* Constraints on values (e.g., must be unique, or missing/null not allowed) 

The schema should also specify a primary key column(s) and may also identify foreign keys (referencing values in another table). 


# Specification format 

Each table is described as a [YAML](https://docs.fileformat.com/programming/yaml/) file, following the [Frictionless](https://frictionlessdata.io/) framework's [Tabular Data Resource](https://specs.frictionlessdata.io/tabular-data-resource/) specification. This file includes the schema itself (in [Table Schema](https://specs.frictionlessdata.io/table-schema) format), a path to the resource (a URL to download the table from CSIRO Geoserver in CSV format), a table name, title, brief description, file format (CSV), and other details such as encoding and licence information. 

The Frictionless framework has support in several popular languages, including [Python](https://pypi.org/project/frictionless), [R](https://github.com/christophergandrud/dpmr), [Java](https://github.com/frictionlessdata/tableschema-java) and [JavaScript](https://github.com/frictionlessdata/datapackage-js). 


# Schema specification repository 

The schema specifications are stored in [this](https://github.com/aodn/public-schema) public GitHub repository.   

Project members at both CSIRO and AODN have access to create branches and push commits. Changes to the **master** branch can only be made via a Pull Request and must be reviewed by another party before they can be merged.  

The schema specifications are validated automatically at each commit (using [GitHub Actions](https://github.com/aodn/public-schema/actions)), so that any errors are caught early. This validation checks the format of each Data Resource file, and its consistency with the corresponding data available on the CSIRO Geoserver.

The SQL code used to generate the products delivered via the AODN Portal are also stored in this repository, alongside the schema definitions.


# How the schemas are used 

The schema specifications in the repository are the single point of truth for the agreed data exchange schemas. They are referenced and used at multiple stages of the BGC data workflow, including: 

* CSIRO: To describe WFS layers delivered via the CSIRO Geoserver 
* AODN: To validate CSV files (downloaded from CSIRO Geoserver via WFS) 
* AODN: To set up target tables in the AODN database to hold the harvested raw data 

All operational processes should ensure the latest agreed production version of the schemas are used. This is the version pointed to by the **prod** tag (which is managed by the AODN Jenkins continuous integration service - consistently with other AODN code and config).

**TODO:** Confirm with AODN DevOps that this tag/promote approach will be feasible and appropriate for this repo 


# What changes when & impact

The first point to note is that any changes made in the public-schema repository, or in the raw data served by CSIRO Geoserver will only directly affect the process of harvesting the latest data to AODN and updating the products. Even if this process fails, all previously published products will continue to be accessible via the AODN Portal.

The table below summarises the impacts for making changes related to raw data that are already being periodically harvested to AODN and products already published on the AODN Portal.

| Change                                     | Impact | Details                                                                       |
|--------------------------------------------|--------|-------------------------------------------------------------------------------|
| Update yaml schema files in a Pull Request | Low    | GitHub Action validates against CSIRO Geoserver layers, fails if inconsistent |
 | Update product SQL file in a Pull Request  | Low    | Code change available for review (consistency with raw data not checked)      |
| Merge Pull Request of schema changes       | High   | May break harvest at AODN until CSIRO Geoserver layers made consistent        |
| Change schema in CSIRO Geoserver layers    | High   | May break harvest at AODN until schema files made consistent                  |
 | Merge PR of SQL changes                    | High   | May break product generation at AODN if SQL inconsistent with raw data        |



# Schema change workflow **DRAFT**

**TODO:** review, update, implement

Changes to schemas already defined in this repository may be initially discussed in an [issue](https://github.com/aodn/public-schema/issues).
Once the scope of changes has been agreed on, the following steps will be taken to implement them: 

1) Schema changes are committed in a newly created branch in the repository (started from the current **master** branch). 

2) A new Pull Request (PR) is created, reviews are requested, and relevant project staff are notified. Changes proposed by CSIRO should be reviewed by AODN staff, and vice versa.

3) The PR is reviewed and updated if requested. 

4) Any corresponding updates to the SQL code (used to generate products at AODN) are added in the same branch/PR. 

5) Reviewer approves and merges the PR. A new version tag is created automatically (by AODN Jenkins service). 

6) CSIRO Geoserver is updated to apply the schema changes. The timing of this is not critical. _Any time the layers available on CSIRO Geoserver are inconsistent with the schemas defined in the **master** branch, the harvest at AODN will fail. This will delay updates to the data available via the AODN Portal, but the previously harvested data will remain available._

7) Harvest of the updated schemas is tested in the AODN testing environment. If there are any problems, they may require further changes to be applied in a new Pull Request.

8) If testing is successful, the new schema version is promoted to the AODN production environment. 
