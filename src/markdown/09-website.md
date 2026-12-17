# Website System


This document describes the website 

## Document Purpose

The goal of this document

## Context 

this is the description of the NACC system context

![Website-Context-Diagram](images/structurizr-WebsiteContext.svg)



## Architecture

![Website-Container-Diagram](images/structurizr-WebsiteContainers.svg)

## Code

- [scan-website](https://github.com/naccdata/scan-website): the public SCAN website at [scan.naccdata.org](https://scan.naccdata.org). It tells Alzheimer's Disease Research Centers (ADRCs) and researchers how to take part in SCAN, and shows how many MRI and PET scans each center has submitted, using a nightly summary from [loni-table-data](https://github.com/naccdata/loni-table-data).
- [clariti-marketing-website](https://github.com/naccdata/clariti-marketing-website): the public CLARiTI website at [clariti.naccdata.org](https://clariti.naccdata.org). Staff edit its content in Sanity, and its Study Interest Form adds people who want to take part to the CLARiTI Access Core's REDCap project (PID 173).
- [annual-report-website](https://github.com/naccdata/annual-report-website): NACC's yearly Annual Report website at annual-report.naccdata.org (launching January 2027), with a page for each ADRC. Comms provides the content, and center names, leaders, and headshots come from the NACC Directory in REDCap.
- [website-tools](https://github.com/naccdata/website-tools): the interactive tools that naccdata.org pages show in iframes: score calculators, the NACC Directory and REC directory, data summaries, and the NPI-Q interviewer certification. The directory is built from NACC Directory reports in REDCap, and the data summaries use counts that the `nacc-reporting` pipeline in [dagster-workspace](https://github.com/naccdata/dagster-workspace) publishes from each monthly freeze. The legacy Query System and MRI preview pages are retired.
