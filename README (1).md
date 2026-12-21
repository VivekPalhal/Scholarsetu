<div align="center">

# ScholarSetu

**Helping students submit complete and correct scholarship applications**

![Status](https://img.shields.io/badge/status-design%20stage-orange) ![Team](https://img.shields.io/badge/team-InnovX-blue)

</div>

> **Project status:** idea and design stage. The application is not built yet. Everything below describes what we plan to build.

## Contents
[Problem](#the-problem) · [Solution](#our-solution) · [Features](#planned-features) · [User flow](#user-flow) · [Architecture](#architecture) · [Eligibility](#eligibility-engine) · [Documents](#document-checks) · [Data and API](#data-model) · [Tech stack](#tech-stack) · [Plan](#24-hour-build-plan) · [Testing](#testing-and-success-targets) · [Privacy](#risks-privacy-and-safeguards) · [Roadmap](#roadmap) · [Team](#team-innovx)

## The problem
A student who hears about a scholarship still has to find out whether she qualifies, which certificates she needs, whether her scans are readable and where to apply. One wrong or missing document can delay the application or cost her the scholarship.

We are designing for college students, especially first-generation, rural and regional-language learners, and for the college staff who help them.

## Our solution
ScholarSetu (“setu” means bridge) will answer three questions:

1. **Can I apply?**
2. **What do I need?**
3. **Are my documents ready?**

Students will still apply on the official portal. ScholarSetu helps them get ready.

| Existing platform | What it does well | What we propose to add |
|---|---|---|
| National Scholarship Portal, MahaDBT | Official application and status | Preparation before applying |
| myScheme | Finds schemes and checks eligibility | A check of the student's own files |
| Buddy4Study, Vidyasaarathi | Helps students discover scholarships | Reasons for each result and a list of fixes |
| DigiLocker | Stores and shares issued documents | Which documents each scholarship needs |

## Planned features
| Feature | Description | Priority |
|---|---|---|
| Eligibility check | Each condition shown as met, not met or unknown | Core |
| Document checklist | Documents needed for the chosen scholarship | Core |
| Document checks | Blur, wrong document and name mismatch | Core |
| Readiness report | What is complete and what to fix | Core |
| Search | Find scholarships from typed English questions | Core |
| Source-based answers | Answers from official text, with the source | Stretch |
| Hindi and Marathi queries | Questions in regional languages | Stretch |

## User flow
```mermaid
flowchart TD
  F[Find a scholarship] --> C[Enter details]
  C --> E{Eligibility}
  E -- Not met --> N[Show the reason] --> F
  E -- Met or unknown --> K[See document checklist]
  K --> U[Upload sample documents]
  U --> V{Readable and matching?}
  V -- No --> X[Explain what to fix] --> U
  V -- Yes --> R[Readiness report]
  R --> O[Apply on the official portal]
```

## Architecture
```mermaid
flowchart LR
  S[Student] --> W[Next.js web app]
  W -->|REST| A[FastAPI backend]
  A --> E[Rules engine]
  A --> D[Document checker]
  A --> Q[Search: multilingual-E5]
  A -.stretch.-> L[Source-based answers]
  D --> B[OpenCV blur check]
  D --> O[PaddleOCR]
  O --> K[Keyword rules]
  E --> P[(PostgreSQL)]
  A --> P
```

## Eligibility engine
Fixed rules, written from official guidelines and checked by a person, decide eligibility. **AI never does.** Missing information gives *unknown*, not *not met*.

Draft example, **not yet verified**:
```json
{
  "scheme": "AICTE Pragati",
  "verified": false,
  "rules": [
    {"field": "gender", "op": "eq", "value": "female"},
    {"field": "family_income", "op": "lte", "value": 800000},
    {"field": "admission", "op": "in", "value": ["first_year", "lateral_second_year"]}
  ]
}
```

### Initial scholarships
| Scheme | Where to verify |
|---|---|
| AICTE Pragati (girl students) | [AICTE](https://aicte.gov.in) and [NSP](https://scholarships.gov.in) |
| Rajarshi Chhatrapati Shahu Maharaj fee scheme | [MahaDBT](https://mahadbt.maharashtra.gov.in) |
| Dr. Panjabrao Deshmukh hostel allowance | [MahaDBT](https://mahadbt.maharashtra.gov.in) |

## Document checks
| Step | Method |
|---|---|
| 1. Quality | OpenCV flags blurred scans |
| 2. Reading | PaddleOCR extracts text, including Devanagari |
| 3. Type | Keyword rules identify income certificate, domicile certificate or marksheet |
| 4. Matching | Name is compared with the student profile |
| 5. Confirmation | Student confirms uncertain readings |

## Data model
```mermaid
erDiagram
  STUDENT ||--o{ DOCUMENT : uploads
  SCHEME ||--|{ RULE : has
  SCHEME ||--|{ REQUIREMENT : needs
  STUDENT { int id string name string course int year int family_income }
  SCHEME { int id string name string source_url date checked_on }
  RULE { int id string field string operator string value }
  REQUIREMENT { int id string document_type }
  DOCUMENT { int id string type json ocr_fields json flags }
```

## Planned API
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/profile` | Save student details |
| GET | `/schemes?q=` | Search scholarships |
| POST | `/schemes/{id}/check` | Check each condition |
| POST | `/documents` | Upload and check a sample document |
| GET | `/schemes/{id}/report` | Get the readiness report |
| POST | `/ask` | Stretch: answer with source |

## Tech stack
| Layer | Choice |
|---|---|
| Frontend | React (Next.js) |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| OCR and images | PaddleOCR, OpenCV |
| Search | multilingual-E5 |
| Language model | To be chosen (stretch) |

## 24-hour build plan
| Hours | Work |
|---|---|
| 0–5 | Verify rules for 3 scholarships; create sample documents |
| 5–11 | Profile, search, eligibility check, checklist |
| 11–17 | Upload, OCR, 3 document types, blur and name checks |
| 17–21 | Readiness report; then question answering (stretch) |
| 21–24 | Test, fix and prepare the demo |

## Testing and success targets
These are targets, not results.
- Every hand-written eligibility test case passes.
- Document checks are tested on unseen layouts, reporting errors caught and false alarms.
- If question answering is built, at least 18 of 20 questions are answered with the correct source or correctly declined.

## Risks, privacy and safeguards
| Risk | Safeguard |
|---|---|
| Outdated rules | Show the source and date for every rule |
| OCR errors | Ask the student to confirm |
| Personal data | Use only sample documents we create; add consent, encryption and deletion before real use |

## Roadmap
- [x] Define the problem and design the solution
- [ ] Verify scholarship rules
- [ ] Build the core prototype
- [ ] Pilot with students at our college
- [ ] Add more scholarships, states and languages

## Team InnovX
**CSMSS Chhatrapati Shahu College of Engineering**, Chhatrapati Sambhajinagar, Maharashtra, India

| Member | Role |
|---|---|
| **Vivek Palhal** (Team Leader) | System design, development, testing and demo |
| **Gitanjali Borde** | Research, coordination, communication and presentation |

## References
1. Kumar, R. and Bhandari, S. [Why many marginalised students can't access scholarships](https://idronline.org/article/education/why-many-marginalised-students-cant-access-scholarships/), India Development Review, 2025.
2. [PaddleOCR](https://www.paddleocr.ai)

---
<div align="center">ScholarSetu is a student project and is not affiliated with any government scholarship portal.</div>
