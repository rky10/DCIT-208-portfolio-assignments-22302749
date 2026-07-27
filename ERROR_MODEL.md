# Error Model — US-06 Batch Score Saving

| Error Case | Outcome / Status | Error Code | User-Facing Message | Expected Logging |
| :--- | :--- | :--- | :--- | :--- |
| **Unauthenticated write** | Firestore rejects | `PERMISSION_DENIED` | *"You must be logged in to save scores."* | Log: timestamp, attempted path, no UID |
| **Teacher writes unassigned subject** | Firestore rejects | `PERMISSION_DENIED` | *"You are not authorised to enter scores for this subject."* | Log: timestamp, userId, subjectId, reason |
| **Score outside 0–100** | Client rejects | `validation/out-of-range` | *"Score must be between 0 and 100."* | Log: client-side only — no write |
| **Network failure / timeout** | Promise rejects | `UNAVAILABLE` | *"Save failed — check your connection."* | Log: timestamp, userId, error code |
| **Write to closed term** | Firestore rejects | `PERMISSION_DENIED` | *"This term is closed."* | Log: timestamp, userId, termId |
| **Duplicate submission** | Overwrites silently | `scores/duplicate-overwrite` | No error shown — updates existing record. | Log: if term finalised, write to `correctionLog` |