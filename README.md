# Academic Publications Data Warehouse

A third-semester Data Warehouse Lab project at Universitas Multimedia Nusantara, completed in 2025. The Power BI model combines academic publications from 2020–2025 with faculty reference data to analyze publication trends, journal quartiles, and collaboration across study programs.

## Data pipeline

1. **Import the sources.** Load the Excel bibliographic export and the CSV faculty directory into Power Query.
2. **Clean and match records.** Standardize researcher names and publication types, and match researchers to study programs and faculties. Group journal percentiles into quartiles Q1–Q4. The source workbook labels its percentile column as SJR.
3. **Build the star schema.** Load `FactPublicationAuthors` at the publication–author grain. Seven dimensions filter the fact table through one-to-many relationships. [View the schema diagram and relationship keys](docs/star-schema.md).
4. **Build the reports.** Use DAX and Power BI visuals to compare quartile distributions by faculty, track weighted publication trends by study program, and count publications shared by pairs of programs in a collaboration matrix.

## Data quality and governance

- The documented dashboard shows **745 fact rows**. A publication can contribute several rows when it has multiple faculty authors.
- Unmapped publication venues use `VenueID = -1`. The documented dashboard shows **0 rows** with that key. The `Completeness %` measure tracks venue mapping coverage.
- The project also documents a date-range-based refresh simulation in Power BI Desktop and tests of faculty-level row-level security.

## Tools

Power BI Desktop for the model and reports, Power Query (M) for ETL, and DAX for measures. Excel and CSV are the two input formats.

This repository documents the model design and how to read its outputs. The source records were provided as coursework material.
