# service-nav-pbi
Prototype / proof of concept Power BI project for visualizing and exploring [gcperformance/service-data](https://github.com/gcperformance/service-data)

## Instructions to use
1. Download and install [PowerBI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop)
2. Download the code as a .zip file
3. Extract the files from the .zip file 
4. Open the **si-nav.pbip** file
5. Refresh the data

## Troubleshooting
If pop-ups regarding "Access Web Content", privacy labels, or information sensitivity appear during a data refresh, select "Anonymous" or ignore the popup. All data referenced are public.

There can be an issue with the file path length if extracted within a user's documents. It may be possible to solve this by extracting to the C:\ drive directly.

# Specifications
- Snapshot options: `live-direct`, `2026-01-19`. These reflect either the current, latest information (`live-direct`) or the state of the service inventory on the date in question. These are bookmarks that filter the data coming from the tables.
- Unless otherwise specified, only external and internal enterprise services are included throughout the tool.

## Resources
- [Policy on Service and Digital](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32603): Policy requirement that informs the collection and structure of the service inventory.
- [GC Service Inventory on the  Open Government Portal](https://open.canada.ca/data/en/dataset/3ac0d080-6149-499a-8b06-7ce5f00ec56c): Direct access to service inventory data, comprehensive data dictionary
- For a complete description of the tables and the fields they contain, see the [README_indicators.md](https://github.com/gcperformance/service-data/blob/master/README_indicators.md) file in the [service-data](https://github.com/gcperformance/service-data) repo.

## Pages

### 1-Navigator
Tool to explore the connections between services, service standards, and the programs responsible for their delivery. Selecting a record in one table filters the others in consequence.

- Drill through options:
    - Table: `Service Identification Information & Metrics` -> Page: `3-Service Details`, filtered for service
    - Table: `Service Identification Information & Metrics` -> Page:  `7-Data Quality Details`, filtered for organization
    - Table: `Service Standards and Performance Results` -> Page: `3-Service Details`, filtered for service
    - Table: `Service Standards and Performance Results` -> Page: `7-Data Quality Details`, filtered for organization

#### Table: Service Identification Information & Metrics
This table displays some basic information at the **service** level.
- `Fiscal year`: The Government of Canada fiscal year in which the service activities took place. Begins on April 1, ends on March 31.
- `Service ID`: The unique service ID number that identifies a specific service over time. Assigned to specific departments by TBS. the full list of services and the department to which they are assigned can be found here: [GoC Service ID Registry](https://github.com/gcperformance/utilities/blob/master/goc-service-id-registry.csv)
- `Service`: A short description of the service.
- `Org ID`: A unique ID number that identifies an organization of the Government of Canada according to the convention established for GC Infobase. Identifies the organization responsible for the delivery of the service.
- `Department / Agency`: Name of organization responsible for the delivery of the service.
- `Scope`: Indicates whether the service is external or internal to government.
- `Description`: Description of the service.
- `Total applications`: Applications from all channels for the service and fiscal year in question.

#### Table: Service Standards and Performance Results
This table displays basic information at the **service standard** level
- `Fiscal year`: The Government of Canada fiscal year in which the service activities took place. Begins on April 1, ends on March 31.
- `Service ID`: The unique service ID number that identifies a specific service over time. Assigned to specific departments by TBS. The full list of services and the department to which they are assigned can be found here: [GoC Service ID Registry](https://github.com/gcperformance/utilities/blob/master/goc-service-id-registry.csv)
- `Service standard ID`: A unique ID number that identifies a specific service standard over time. Assigned to specific departments by TBS.
- `Service standard`: A description of the service standard.
- `Volume meeting target`: The number of relevant interactions that met the service standard. A subset of the `Total volume` field.
- `Total volume`: The total number of interactions that are relevant to the service standard.
- `Performance`: The proportion of interactions that met the service standard. Numerator is `Volume meeting target`, denominator is `Total volume`.
- `Target`: Performance target for the service standard.
- `Target met`: Whether the `Performance` result is greater than or equal to the `Target` for the service standard.
- `Org ID`: A unique ID number that identifies an organization of the Government of Canada according to the convention established for GC Infobase. Identifies the organization responsible for the delivery of the service. Included for drill-through purposes only.

#### Table: DP / DRR Program Info
This table displays latest actual and planned expenditures for programs responsible for the delivery of the services.
- `Program ID`: The program identification code as per the [Chart of Accounts of Canada](https://www.canada.ca/en/public-services-procurement/services/payments-accounting/chart-accounts.html)
- `Program`: The name of the program
- `ftes`: Full-time equivalents supporting the delivery of the program. An approximate measure of the number of people it takes to deliver the program.
- `spending`: Program expenditures. A measure of the financial resources required to deliver the program and its associated services.

Active filters: Latest 2 report years ensures the latest planned data and actuals are included.

### 2-Summary
Overview of the data contained in the service inventory. Note that the charts that do not explicitly display a fiscal year are reporting for **all fiscal years**. To see the results for a specific fiscal year, select it using the filter pane or by selecting a fiscal year in a different visual.

- Drill through options:
    - Chart: `Departments by application volume` -> Page: `1-Navigator`, filtered for organization
    - Chart: `Departments by application volume` -> Page: `7-Data Quality Details`, filtered for organization    

#### Chart: Summary info by fiscal year
This chart provides a broad summary of the service inventory. Arrows / carets (^) at the top and bottom of the visual allow scrolling between fiscal years.
- `Fiscal year`: The Government of Canada fiscal year. Begins on April 1, ends on March 31.
- `Services`: Total services reported for the fiscal year in question.
- `Services with standards`: Total services that reported a service standard for the fiscal year in question.
- `Services with standards (%)`: Proportion of total services that reported a standard.
- `Standards`: Total standards reported for the fiscal year in question, including only standards for which performance can be assessed.
- `Standards met`: Total standards that met their overall target for the fiscal year in question. Only includes standards for which the performance can be assessed.
- `Standards met (%)`: Proportion of standards that met their overall target.

#### Chart: Departments by application volume
This chart orders departments and agencies by their total reported application volume, **for all reported fiscal years**. To see the results for a specific fiscal year, select it using the filter pane or by selecting a fiscal year in a different visual. Organizations that do not report application volumes will not appear.
- Organization name: Applied or legal title of the department or agency. Applied title is preferred.
- Total applications: Length of bar represents the total number of applications.
- `Total organizations`: Total number of organizations that have reported. 

#### Chart: Application volumes by fiscal year
This chart displays the total application volume reported by fiscal year. Each vertical bar is made of an outline that displays the total for the fiscal year in question and a coloured fill that displays the percentage of the total that is represented by the selection. Click on other elements on the page to see the visual change.
- Total applications: Total height of bar outline, includes the total applications figure as a data label.
- Filtered application volume: Height of coloured internal fill, includes a percentage of the total as a data label.
- Fiscal years: Horizontal axis of the chart.

#### Table: Top services by application volume
This table displays the services ordered (descending) by total applications for **all reported fiscal years**. To see the results for a specific fiscal year, select it using the filter pane or by selecting a fiscal year in a different visual. Services without application volumes will not appear.
- `ID`: The service ID number.
- `Service Name`: The service name as reported in the latest available fiscal year.
- `Total Applications`: The volume of applications reported for this service.

### 3-Service Details
This table displays details for a single service at once. It is typically accessed by drill-through, but can also be filtered through the filter pane.

#### Cards: Service identification
These cards display basic identifying details for the service in question.
- `Service ID number`: The unique service ID number that identifies a specific service over time. Assigned to specific departments by TBS. The full list of services and the department to which they are assigned can be found here: [GoC Service ID Registry](https://github.com/gcperformance/utilities/blob/master/goc-service-id-registry.csv)
- `Service name`: A short description of the service.
- `Department / agency`: Name of organization responsible for the delivery of the service.
- `Program delivering service`: Program responsible for the delviery of the service. For a full list of programs, consult the [Chart of Accounts of Canada](https://www.canada.ca/en/public-services-procurement/services/payments-accounting/chart-accounts.html)

#### Cards: Service details
These cards display a selection of relevant details specific to the service in question.
- `Service scope`: Indicates whether the service is external or internal to government.
- `Service type`: Indicates a grouping of the type of output the service provides. For more details on service types, see the [Guideline on Service and Digital](https://www.canada.ca/en/government/system/digital-government/guideline-service-digital.html#ToC8_3). For the correspondence between the code displayed in the dashboard and the full name of the service type, see the data dictionary for the service on the [Open Government Portal](https://open.canada.ca/data/en/dataset/3ac0d080-6149-499a-8b06-7ce5f00ec56c/resource/c0cf9766-b85b-48c3-b295-34f72305aaf6)
- `Year of latest service review`: Identifies the fiscal year when the most recent service review was completed.
- `Year of latest service improvement`: Identifies the most recent year in which this service was improved based on client feedback.
- `Collects a user fee?`: Identifies whether a fee is collected for the provision of the service.
- `Uses automated decision systems?`: An automated decision system is defined in the [Directive on Automated Decision-Making](https://www.tbs-sct.canada.ca/pol/doc-eng.aspx?id=32592). Indicates if the service uses an automated decision system to make or assist in making administrative decisions, those that affect legal rights, privileges or interests of clients.
- `Description of service`: Provides a brief description of the service, in plain language.

#### Chart: Volume of applications for service and main application channel
This chart displays the total applications for the service, by fiscal year, including the proportion of the applications submitted by the most used channel.
- Fiscal years: Vertical axis of chart
- Application volume: Horizontal axis of chart
- Total applications: Length of bar chart outline
- Main channel: Length of interior fill

#### Chart: Service standards reported and met
This chart displays the service's total number of associated standards, by fiscal year, including the proportion of the standards that were met. Standards where performance can't be assessed are excluded.
- Fiscal years: Vertical axis of chart
- Number of service standards: Horizontal axis of chart
- Standards with performance: Length of bar chart outline
- Standards met: Length of interior fill

#### Table: Service standards
This table displays the list of a service's standards, including some details about the nature of the standard and its performance.
- `Fiscal year`: The Government of Canada fiscal year in which the service activities took place. Begins on April 1, ends on March 31.
- `Standard`: The description of the standard.
- `Type`: The type of standard as defined in the Guideline on Service and Digital. 
    - Access: a commitment outlining the ease and convenience the client should experience when attempting to access a service. 
    - Accuracy: a commitment stipulating that the client will receive a service that is up to date, free of errors, and complete. 
    - Timeliness: a commitment stating how long the client should expect to wait to receive a service once the service has been accessed.
- `Channel`: Identifies the service channel to which the service standard applies
- `Total volume`: The total number of interactions that are relevant to the service standard.
- `Volume meeting target`: The number of relevant interactions that met the service standard. A subset of the `Total volume` field.
- `Performance`: The proportion of interactions that met the service standard. Numerator is `Volume meeting target`, denominator is `Total volume`.
- `Target`: Performance target for the service standard.
- `Target met`: Whether the `Performance` result is greater than or equal to the `Target` for the service standard.

### 4-Service Comparison
This page shows basic details at the service level for two services simultaneously to facilitate comparison between services. All the elements recycled from the **3-Service Details** page. The only additional distinction is the presence of drop down menus for each side of the page allowing the user to select which services to compare.

### 5-Snapshot Comparison
This page shows how the dataset has changed between a snapshot and the live dataset. The snapshot drop-down menu in the corner allows the user to select the snapshot against which the live data is compared.

#### Table: Comparison between live data and snapshot
This table shows where field values have changed.
- `ID`: A combination of fields that uniquely determine which record (row in a table) has been changed. Is typically a combination of fiscal year, organization ID number, service ID number, then, if relevant, service standard ID number, all concatenated together with underscores (_) as separators.
- `Dataset`: The table where the change took place. `si` = **Service Identification Information & Metrics**, `ss` = **Service Standards & Performance Results**
- `Field that changed`: The field ID where the change took place. See page **8-Reference** for a full list of field IDs
- `Snapshot value`: The value of the field in the snapshot.
- `Live value`: The value of the field in the live dataset.

#### Table: Records added since the snapshot was taken
Rather than include a full list of every field that changed when a record is added, the change is identified as a new record. Displays the `ID` field as per the previous table.

#### Table: Records removed since the snapshot was taken
Rather than include a full list of every field that changed when a record is removed, the change is identified as a single record having been removed. Displays the `ID` field as per the previous table.

### 6-Data Quality Summary
This page provides an overview of outstanding data quality issues present in the live dataset. There is no systematic quality assurance issues reported for snapshot datasets. For details on the nature of the data quality issues raised, see the table of [qa_issues_descriptions](https://github.com/gcperformance/service-data/raw/refs/heads/master/src/qa_issues_descriptions.csv) on the `service-data` repo.

- Drill through options:
    - Chart: `Service Identification Information & Metrics` -> Page: `1-Navigator`, filtered for organization
    - Chart: `Service Identification Information & Metrics` -> Page: `7-Data Quality Details`, filtered for organization  
    - Table: `Number of issues by severity and type (service inventory)` -> Page: `7-Data Quality Details`, filtered for issue
    - Chart: `Service Standards & Performance Results` -> Page: `1-Navigator`, filtered for organization
    - Chart: `Service Standards & Performance Results` -> Page: `7-Data Quality Details`, filtered for organization  
    - Table: `Number of issues by severity and type (service standard)` -> Page: `7-Data Quality Details`, filtered for issue

#### Cards: Summary of data quality issues by severity
An overview of the number of outstanding data quality issues by severity.
- Severity: the card headers identify the severity of the data quality issue.
    - 0-Error: an issue that causes a downstream technical failure if left unaddressed.
    - 1-Warning: an issue highlighting a contradiction with policy direction.
    - 2-Suggestion: an issue identifying insufficient information or a problem with internal consistency.
- `Service inventory issues`: the number of issues identified in the Service Identification Information & Metrics table
- `Service standard issues`: the number of issues identified in the Service Standards & Performance Results table

#### Chart: Service Identification Information & Metrics - Data quality issues
A chart displaying departments sorted by the number of issues associated to the services they deliver.
- Department name: Vertical axis of chart, sorted by descending number of issues.
- Number of issues identified: Horizontal axis of chart, length of bar
- Issue Severity: Colour distinction in the length of the bar.

#### Table: Number of issues by severity and type (service service inventory)
This table displays the number of outstanding issues by type and severity.
- `severity_en`: the severity of the data quality issue
- `issue`: the short ID name of the issue
- `Service inventory issues`: the number of those issues identified in the Service Identification Information & Metrics table

#### Chart: Service Standards & Performance Results - Data quality issues
A chart displaying departments sorted by the number of issues associated to the service standards they have established.
- Department name: Vertical axis of chart, sorted by descending number of issues.
- Number of issues identified: Horizontal axis of chart, length of bar
- Issue Severity: Colour distinction in the length of the bar.

#### Table: Number of issues by severity and type (service standards)
This table displays the number of outstanding issues by type and severity.
- `severity_en`: the severity of the data quality issue
- `issue`: the short ID name of the issue
- `Service standard issues`: the number of those issues identified in the Service Standards & Performance Results table

### 7-Data Quality Details
This page provides more detail on specific instances of the outstanding data quality issues. It is intended to be filtered by organization.

- Drill-through options:
    - Table: `Service Identification Information & Metrics` -> Page: `1-Navigator`, filtered for service
    - Table: `Service Identification Information & Metrics` -> Page: `3-Service Details`, filtered for service
    - Table: `Service Standards and Performance Results` -> Page: `1-Navigator`, filtered for service
    - Table: `Service Standards and Performance Results` -> Page: `3-Service Details`, filtered for service
    
#### Cards: Summary of data quality issues by severity
An overview of the number of outstanding data quality issues by severity.
- Severity: the card headers identify the severity of the data quality issue.
    - 0-Error: an issue that causes a downstream technical failure if left unaddressed.
    - 1-Warning: an issue highlighting a contradiction with policy direction.
    - 2-Suggestion: an issue identifying insufficient information or a problem with internal consistency.
- `Service inventory issues`: the number of issues identified in the Service Identification Information & Metrics table
- `Service standard issues`: the number of issues identified in the Service Standards & Performance Results table

#### Table: Service Identification Information & Metrics
The list of issues identified in the Service Identification Information & Metrics table
- `fiscal_yr`: The Government of Canada fiscal year for which the record was reported.
- `service_id`: The service ID number of the record where the issue was identified.
- `service_name`: The name of the service
- `severity_en`: The severity of the issue identified
- `description_en`: A description of the issue
- `action_en`: A proposed course of action to resolve the issue
- `context`: Variable field that displays additional relevant information to help resolve the issue.

#### Table: Service Standards & Performance Results
The list of issues identified in the Service Standards & Performance Results table
- `fiscal_yr`: The Government of Canada fiscal year for which the record was reported.
- `service_id`: The service ID number of the record where the issue was identified.
- `service_name`: The name of the service
- `service_standard_id`: The service standard ID number for the record where the issue was identified.
- `service_standard_en`: The service standard in question
- `severity_en`: The severity of the issue identified
- `description_en`: A description of the issue
- `action_en`: A proposed course of action to resolve the issue

### 8-Reference
This page contains the information in the latest data dictionary, as published on the [Open Government Portal for the GC Service Inventory](https://open.canada.ca/data/en/dataset/3ac0d080-6149-499a-8b06-7ce5f00ec56c)

#### Table: Data dictionary field reference
- `Field`: The name of the field
- `Field ID`: The short name of the field, lowercase, no spaces
- `Description`: A description of the nature of the field

## Table connections

The **Service Identification Information & Metrics (`si`)** table serves as a central connection through which organization, fiscal year, and service filters can be applied.

### Core service relationships

- **Service Identification Information & Metrics (`si`) ↔ Service Standards and Performance Results (`ss`)** (1:many)  
  Connected by `fy_org_id_service_id`. A service can have multiple service standards. 

- **Service Identification Information & Metrics (`si`) ↔ Service application volumes (`si_volume`)**  (1:many)
  Connected by `fy_org_id_service_id`. A service can have multiple application-volume records due to multiple channels. 

- **Service Identification Information & Metrics (`si`) ↔ MAF data (`maf_all`)** (many:1, modeled as many:many)
  Connected by `fy_org_id`. A department and fiscal year have only one MAF record. The model enforces a many-to-many relationship to resolve ambiguous connections with snapshot options table. May not be relevant outside of Power BI.

- **Service Identification Information & Metrics (`si`) ↔ Service FTE and spending (`service_fte_spending`)** (many:many)
  Connected by `org_service_id`. A service can have multiple FTE or spending records due to multiple programs. The service table could have a single fiscal year-organization-service record tied to the service_fte_spending table except that there are many different kinds of "years" in the service_fte_spending table. Keeping it at the org_service_id level allows for more flexibility.

- **Service Identification Information & Metrics (`si`) ↔ Changes since snapshot (`updates since *snapshot date*`)**  (1:many)
  Connected by `si.fy_org_id_service_id` and the updates table's `key`. A service can have multiple change records. 

- **Service Identification Information & Metrics (`si`) ↔ Service ID list (`sid_list`)**  (many:many)
  Connected by `service_id`. This relationship links service records to the reference list of latest service names. It is possible that a service has been transferred from one department to another, thus allowing a service id to be listed under multiple organizations. These should never overlap in a single fiscal year. 

### Reference and lookup tables

- **Service Identification Information & Metrics (`si`) → Departments (`dept`)** (many:1)
  Connected by `org_id`, allowing department filtering of service table.

- **Service Identification Information & Metrics (`si`) → Fiscal years (`fiscal_yr`)**  (many:1)
  Connected by `fiscal_yr`, allowing fiscal year filtering of service table.

- **Service FTE and spending (`service_fte_spending`) → Program list (`program_list`)**  (many:1)
  Connected by `org_program_id`, linking a service's organization records to their program information, incuding expenditures and fte counts. There are many records in the FTE and spending table due to multiple fiscal years.

- **Snapshot-bearing tables → Snapshot options (`snapshot_options`)**  
  The following tables connect their `snapshot` field to `snapshot_options.options`:
  - `service_fte_spending`
  - `maf_all`
  - `ss`
  - `si_volume`
  - `si`
  - `updates since 2026-01-19`

  This relationship makes the snapshot selection available across the model.

### Data-quality relationships

- **Service inventory QA report (`si_qa_report`) → Service Identification Information & Metrics (`si`)**  
  Connected by `fy_org_id_service_id`. A service can have multiple QA report records.

- **Service standards QA report (`ss_qa_report`) → Service Standards and Performance Results (`ss`)**  
  Connected by `fy_org_id_service_id_std_id`. A service standard can have multiple QA report records.

- **Service inventory QA report (`si_qa_report`) → QA issue descriptions (`qa_issues_descriptions`)**  
  Connected by `issue` and `qa_field_name`, linking each reported issue to its description.

- **Service standards QA report (`ss_qa_report`) → QA issue descriptions (`qa_issues_descriptions`)**  
  Connected by `issue` and `qa_field_name`, linking each reported issue to its description.


# Maintenance instructions

## Adding a snapshot
Once a snapshot has been defined in the [`service-data`](https://github.com/gcperformance/service-data) repo, there are a few steps to take to get the snapshot to appear in the Service Navigator Power BI Report

- Open Power Query by clicking "Transform Data" in the "Home" menu ribbon.
- Duplicate all the queries for an existing snapshot and file them under their own query group
- Update the query names to reflect the date of the new snapshot.
- Update the "Source" query step to refer to the new snapshot by clicking the gear icon next to the query step and making the appropriate change.
- Each query has an "Added snapshot col" query step that adds the snapshot date to the query. Change this formula to reflect the date of the new snapshot.
- Append each new snapshot query to the live versions by updating the existing "Append snapshots" step to include the new queries in question.
- Update the "snapshot_options" query with the additional date by clicking the gear icon next to the "Source" query step.
- Click "Close and apply".
