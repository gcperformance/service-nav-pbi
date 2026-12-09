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

## Tables
For a complete description of the tables and the fields they contain, see the [README_indicators.md](https://github.com/gcperformance/service-data/blob/master/README_indicators.md) file in the [service-data](https://github.com/gcperformance/service-data) repo.

## Pages

### 1-Navigator
Tool to explore the connections between services, service standards, and the programs responsible for their delivery. Selecting a record in one table filters the others in consequence.

- Drill through options:
    - Table: `Service Identification Information & Metrics` -> Page: `3-Service Details`
    - Table: `Service Identification Information & Metrics` -> Page:  `7-Data Quality Details`
    - Table: `Service Standards and Performance Results` -> Page: `3-Service Details`
    - Table: `Service Standards and Performance Results` -> Page: `7-Data Quality Details`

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
This chart orders departments and agencies by their total reported application volume, **for all reported fiscal years**. To see the results for a specific fiscal year, select it using the filter pane or by selecting a fiscal year in a different visual.
- Organization name: Applied or legal title of the department or agency. Applied title is preferred.
- Total applications: Length of bar represents the total number of applications.
- `Total organizations`: Total number of organizations that have reported. 

#### Chart: Application volumes by fiscal year
This chart displays the total application volume reported by fiscal year. Each vertical bar is made of an outline that displays the total for the fiscal year in question and a coloured fill that displays the percentage of the total that is represented by the selection. Click on other elements on the page to see the visual change.
- Total applications: Total height of bar outline, includes the total applications figure as a data label.
- Filtered application volume: Height of coloured internal fill, includes a percentage of the total as a data label.
- Fiscal years: Horizontal axis of the chart.

#### Table: Top services by application volume
This table displays the services ordered (descending) by total applications for **all reported fiscal years**. To see the results for a specific fiscal year, select it using the filter pane or by selecting a fiscal year in a different visual.
- `ID`: The service ID number.
- `Service Name`: The service name as reported in the latest available fiscal year.
- `Total Applications`: The volume of applications reported for this service.