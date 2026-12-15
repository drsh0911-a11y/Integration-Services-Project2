# SSIS ETL Package: SQL Server Data Flow

A SQL Server Integration Services (SSIS) project built in Visual Studio during the ITI data
engineering training. The package runs a **Data Flow Task** that extracts the `dbo.Student`
table from a SQL Server source (OLE DB) and loads it into a `Student_Destination` table.

## Contents
| File | Purpose |
|---|---|
| `Package.dtsx` | The SSIS package (control flow + data flow) |
| `Project.params` | Project parameters |
| `*.dtproj` / `*.slnx` | Visual Studio project and solution |

## Run
Open the solution in Visual Studio with the SSIS extension, point the OLE DB connection manager
at your SQL Server instance, and execute the package.
