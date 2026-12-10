# Backend

Database schema and data-processing script for the Dean of Students Impact Dashboard. The backend stores dashboard data in MySQL and turns it into the JSON file the frontend displays.

**Status:** completed.

## Contents

| File | Purpose |
|---|---|
| `databaseSample.sql` | Current database schema (MySQL Workbench export, Nov 11) |
| `databaseSample.mwb` | MySQL Workbench model for the schema; open it in Workbench to view or edit the diagram |
| `linker.py` | Reads the database and builds the dashboard JSON (`data/SQL-data.json`) |
| `databaseSample_old.sql` | Earlier schema draft, kept for reference |
| `linker_old.py` | Earlier connection test, kept for reference |

The two SQL files in the repository root are older drafts. Use only `backend/databaseSample.sql`.

## Requirements

- MySQL 8.0 or later. The schema uses `VISIBLE` index syntax, which MariaDB does not support.
- Python 3
- `mysql-connector-python`

```
pip install mysql-connector-python
```

## Running

From the `backend/` folder:

```
python linker.py
```

The script connects to the `dashboardData` database, builds one block of data per semester, runs consistency checks, and writes `data/SQL-data.json`.

## Database tables

| Table | Purpose |
|---|---|
| `units` | Offices in the Dean of Students portfolio. Names are unique (up to 20 characters). Should be changed rarely and only by administrators. |
| `form_info` | One row per uploaded dataset: the unit, the upload date (set from the database date), and the number of responses. |
| `data_points` | The answers for each form, stored as `key` and `value` pairs. Each key is unique within a form. |
| `students` | UMBC IDs, stored only to record uniqueness. Nothing else should be done with them, and they should never be shown to users. |
| `unit_aggregates` | Monthly rollups per unit: students served and new students. Dashboard queries should read these instead of the raw data. |
| `generic_fillable` | Placeholder table with a single ID column. |

The SRS describes a larger data model with users, roles, questions, responses, and sessions. Those tables are not in this schema yet.

## Output format

`linker.py` writes a JSON file shaped like the sample data used by the frontend prototype. Its top-level keys are:

| Key | Contents |
|---|---|
| `meta` | Flag marking the data as sample data, plus a note |
| `semesters` | Semester names |
| `enrollment` | Enrollment per semester |
| `units` | Unit IDs and names |
| `reach` | Unique students reached, and how many used one, two, or three or more units |
| `unitStats` | Students served by each unit |
| `participation` | Participants by population group (undergraduate, graduate, transfer, first-generation, veteran, international) |
| `monthlyEssentials` | Unique and repeat visits by month |

The script checks that no unit serves more unique students than the portfolio reached, and that undergraduate plus graduate participants equal the unique students reached, overall and per unit. Enrollment totals and population fractions in the script are placeholders, not official figures.
