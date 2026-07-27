# Contract-Test Plan — US-06 Batch Score Saving

| # | Test Name | Input / Context | Expected Outcome | Expected Response |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Valid batch — happy path** | Auth Class Master, 3 students, 2 subjects, valid scores, open term | Success — `batch.commit()` resolves | All score documents written; success toast shown |
| **2** | **Score out of range** | Score of 105 entered | Client rejects before write | Cell highlighted red; error message shown |
| **3** | **Non-numeric input** | `"abc"` entered in score cell | Client rejects before write | Cell highlighted red; save button disabled |
| **4** | **Unauthenticated caller** | No Auth session | `PERMISSION_DENIED` | Write rejected; message "You must be logged in" |
| **5** | **Teacher unassigned subject** | Teacher writes to subject outside `assignedSubjects` | `PERMISSION_DENIED` | Write rejected; message "Not authorised" |
| **6** | **Firestore unavailable** | Firestore SDK times out | `UNAVAILABLE` | Error banner shown; scores kept in memory |
| **7** | **Duplicate submission** | Class Master clicks Save twice with identical scores | Overwrites existing document | Same documents updated; no duplicates created |
| **8** | **Write to closed term** | `termId` references term with `status: "closed"` | `PERMISSION_DENIED` | Write rejected; message "This term is closed" |