# Star Schema

The `FactPublicationAuthors` fact table is organized at the publication–author grain. Each relationship connects one dimension row to the corresponding rows in the fact table.

```mermaid
flowchart LR
    Dates["Dim_Date<br/>Publication year"] -->|DateID| Fact["FactPublicationAuthors<br/>One row per publication and author"]
    Faculties["Dim_Faculties<br/>Author's faculty"] -->|FacultyID| Fact
    Lecturers["Dim_lecturers<br/>Faculty author"] -->|LecturerID| Fact
    Programs["Dim_StudyPrograms<br/>Author's study program"] -->|StudyProgramID| Fact
    Publications["Dim_PublicationType<br/>Publication details and type"] -->|PublicationID| Fact
    Venues["Dim_Venue<br/>Journal or proceedings"] -->|VenueID| Fact
    Quartiles["Dim_CiteScoreRank<br/>Quartile"] -->|RankID| Fact
```

| Dimension | Relationship key | Purpose |
| --- | --- | --- |
| `Dim_Date` | `DateID` | Groups trends by publication year. |
| `Dim_Faculties` | `FacultyID` | Supports comparisons across faculties. |
| `Dim_lecturers` | `LecturerID` | Links publications to matched faculty authors. |
| `Dim_StudyPrograms` | `StudyProgramID` | Supports trend and collaboration analysis across programs. |
| `Dim_PublicationType` | `PublicationID` | Stores publication titles and types. |
| `Dim_Venue` | `VenueID` | Groups journals and other publication venues. |
| `Dim_CiteScoreRank` | `RankID` | Groups publications by the quartiles used in the model. |
