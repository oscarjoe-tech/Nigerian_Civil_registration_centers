# Civil Registration Centres Assessment Dashboard

## Introduction
A Power BI project developed to analyse information on Civil
Registration Centres across Nigeria and present insights on
centre distribution, operational readiness, infrastructure, equipment,
and staffing.

## Project Overview

The dashboard transforms centre-assessment data into an interactive view
of the capacity and operational status of Civil Registration Centres. It
is intended to support evidence-based planning, monitoring, resource
allocation, and decision-making for the Civil Registration and Vital
Statistics (CRVS) system.

The project brings together information on: - Centre location and
administrative coverage - Operational status - Urban, rural, and
semi-urban distribution - Registrar availability and workforce
information - Equipment and infrastructure availability - Sources of
power and internet connectivity

## Objectives

-   Establish a clear picture of the distribution of assessed Civil
    Registration Centres.
-   Identify functional, partially functional, and non-functional
    centres.
-   Highlight gaps in staffing, equipment, power, and connectivity.
-   Compare operational readiness across states and local government
    areas.
-   Support prioritisation of interventions, supervision, and resource
    allocation.
-   Provide a reusable analytical foundation for future centre
    assessments.

## Dashboard Structure

![alt](/Images/Center_dashboard.png)

The report is organised around six analytical pages:

1.  **National Overview** -- headline indicators and a high-level
    summary of centre coverage and operational status.
2.  **Geographic Distribution** -- distribution of assessed centres by
    state, LGA, and settlement type, including spatial views where
    coordinates are available.
3.  **Operational Performance** -- comparison of functional, partially
    functional, and non-functional centres.
4.  **Infrastructure & Equipment** -- availability of essential
    equipment, infrastructure, power sources, and internet connectivity.
5.  **Human Resources** -- registrar coverage and workforce information
    at centre level.
6.  **Intervention Planning** -- views that help identify locations and
    operational gaps that may require attention.

## Data Model

The model separates centre-level records from related one-to-many
information to avoid inflating centre counts when a centre has multiple
registrars or equipment records.

  -----------------------------------------------------------------------
  Table                   Purpose                 Typical grain
  ----------------------- ----------------------- -----------------------
  `Centers`               Core centre profile,    One row per centre
                          location, settlement    
                          type, and operational   
                          information             

  `Registrars`            Registrar details       One row per registrar
                          linked to a centre      

  `Equipment`             Equipment and related   One row per
                          availability records    centre-equipment item
                          linked to a centre      
  -----------------------------------------------------------------------

### Relationships

-   `Centers[Center_ID]` **1 → many** `Registrars[Center_ID]`
-   `Centers[Center_ID]` **1 → many** `Equipment[Center_ID]`

![alt](/Images/Modelling.png)

Relationships use `Center_ID` as the linking key and should normally be
configured as active, one-to-many, with single-direction filtering from
`Centers` to the related tables.

## Dataset

The initial assessment dataset used for the dashboard contained:

-   **2,258** unique Civil Registration Centres
-   **2,110** registrar records
-   **2,092** centres with registrar names recorded
-   **166** centres without a registrar recorded
-   Coverage across **28 states and the FCT** (29 state/FCT entries)

The source dataset did not cover Abia, Anambra, Borno, Lagos, Niger,
Osun, Sokoto, and Kebbi at the time of this snapshot.

Operational status in the initial dataset:

  Status                   Centres   Share
  ---------------------- --------- -------
  Functional                 1,980   87.7%
  Partially Functional         164    7.3%
  Non-Functional               114    5.0%

Settlement type in the initial dataset:

  Settlement type     Centres   Share
  ----------------- --------- -------
  Urban                 1,130   50.0%
  Rural                   860   38.1%
  Semi-Urban              268   11.9%

**Important:** These figures describe the initial assessment dataset gotten from my resourcefulness & used during development. They should not be presented as current data.


## Skills employed

**A. Data preparation and transformation**
 
- Data cleaning and preprocessing
- Data validation and quality checks
- Data profiling and error identification 

**Data modelling**
- Relational data modelling
- One-to-many relationship design

**Power BI and DAX**
- DAX measures and calculated metrics
- KPI development
- Percentage and ratio calculations

**Data visualisation and dashboard development**
- Interactive dashboard design
- KPI cards and performance indicators
- Geographic and spatial visualisation
- State-level and LGA-level comparisons
- Operational status analysis

## Limitations

-   The initial dataset covered only the states and FCT entries listed
    in the dataset; it was not a complete assessment of all 36
    states and the FCT.
-   Findings depend on the accuracy, completeness, and timing of the
    submitted centre assessments.
-   Dashboard indicators describe the information captured in the source
    data and do not replace physical verification or operational audits.
-   Infrastructure and equipment availability do not, on their own,
    establish service quality or registration performance.

## Future Enhancements

Potential next steps include: - Refreshing the model with validated
nationwide assessment data. - Adding assessment dates and tracking
changes in centre readiness over time. - Introducing
intervention-priority indicators based on agreed operational criteria. -
Improving geospatial analysis as GPS coverage and accuracy improve. -
Developing controlled, role-based views for different management and
operational users. - Establishing a repeatable data-refresh and
quality-assurance process.

------------------------------------------------------------------------

*Developed to support data-informed planning and strengthening of Civil
Registration and Vital Statistics in Nigeria.*
