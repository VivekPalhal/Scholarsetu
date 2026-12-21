# Data design (planned)

| Table | Main fields |
|---|---|
| students | id, name, gender, course, year, family_income, domicile |
| schemes | id, name, source_url, checked_on, verified |
| rules | id, scheme_id, field, operator, value, message |
| requirements | scheme_id, document_type |
| documents | id, student_id, type, ocr_fields, flags |

## API
| Method | Path | Purpose |
|---|---|---|
| POST | /profile | Save student details |
| GET | /schemes?q= | Search scholarships |
| POST | /schemes/{id}/check | Met, not met or unknown per condition |
| POST | /documents | Upload and check a sample document |
| GET | /schemes/{id}/report | Readiness report |
| POST | /ask | Stretch goal: answer with source |
