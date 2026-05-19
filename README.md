# ProjectsI036

## Repository Overview

This workspace contains two Visual Studio solutions created for Microsoft SQL Server integration and reporting exercises:

- `Integration Services Project2` — an SSIS package solution for ETL workflows.
- `Report ProjectI036` — an SSRS report solution containing a report and shared data source.

## Projects

**Integration Services Project2**

- Location: [Integration Services Project2/Integration Services Project2.sln](Integration%20Services%20Project2/Integration%20Services%20Project2.sln)
- Key files:
  - [Integration Services Project2/Package.dtsx](Integration%20Services%20Project2/Package.dtsx)
  - [Integration Services Project2/Integration Services Project2.dtproj](Integration%20Services%20Project2/Integration%20Services%20Project2.dtproj)
  - Packaged output: [Integration Services Project2/bin/Development/Integration Services Project2.ispac](Integration%20Services%20Project2/bin/Development/Integration%20Services%20Project2.ispac)

Notes: Open the solution in Visual Studio with SQL Server Data Tools (SSDT) to edit, build, and deploy the SSIS project. Use the Integration Services Catalog (SSISDB) or deploy the `.ispac` file to your target SQL Server instance.

**Report ProjectI036**

- Location: [Report ProjectI036/Report ProjectI036.sln](Report%20ProjectI036/Report%20ProjectI036.sln)
- Key files:
  - [Report ProjectI036/Report1.rdl](Report%20ProjectI036/Report1.rdl)
  - [Report ProjectI036/SDS1.rds](Report%20ProjectI036/SDS1.rds)

Notes: Open the report project in Visual Studio (SSDT for Reporting Services) to preview and deploy reports. Deploy to a Report Server (SSRS) using the project deploy settings or manually upload the `.rdl` via the Report Manager web UI.

## Prerequisites

- Visual Studio with SQL Server Data Tools (SSDT) for SSIS and SSRS development
- SQL Server with Integration Services (for running/deploying SSIS)
- SQL Server Reporting Services (for hosting reports)

## Build & Deploy (Quick Steps)

1. Open the appropriate solution in Visual Studio.
2. For SSIS: Build the project and deploy the produced `.ispac` to the Integration Services Catalog, or use the legacy package deployment if applicable.
3. For SSRS: Set the TargetServerURL in the project properties or upload the `.rdl` via the Report Manager to publish the report.

## Configuration

- Connection strings and environment-specific parameters may be in `Project.params` files inside each project folder. Update those before deploying to a non-development environment.

## Where to Look

- SSIS package definition: [Integration Services Project2/Package.dtsx](Integration%20Services%20Project2/Package.dtsx)
- Report definition: [Report ProjectI036/Report1.rdl](Report%20ProjectI036/Report1.rdl)

## Author / Next Steps

If you want, I can:

- Add deployment scripts (PowerShell) for SSIS/SSRS.
- Add environment-specific README sections with connection-string examples.

---
Generated on May 19, 2026.
