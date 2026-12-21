# Architecture (planned)

```mermaid
flowchart LR
  S[Student] --> W[Next.js web app]
  W --> A[FastAPI backend]
  A --> E[Rules engine]
  A --> D[Document checks: OpenCV, PaddleOCR, keyword rules]
  A --> Q[Search: multilingual-E5]
  A -.stretch.-> L[Source-based answers]
  E --> R[(Verified rules)]
  A --> P[(PostgreSQL)]
```

## User flow
```mermaid
flowchart TD
  F[Find a scholarship] --> C[Enter details and check eligibility]
  C --> U[Upload sample documents]
  U --> V{Readable and matching?}
  V -- No --> X[Show what to fix] --> U
  V -- Yes --> Y[Readiness report]
  Y --> O[Apply on the official portal]
```

## Design decisions
- Fixed, human-checked rules decide eligibility. AI never does.
- Missing information gives "unknown", not "not met".
- Uncertain OCR readings are confirmed by the student.
