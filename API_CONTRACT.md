# API / Interface Contract — US-06 Batch Score Saving

## Resource & Operation
* **Resource / Operation Name:** Save student scores for a term — `scores/batchWrite`
* **Equivalent Operation:** Firestore batch write to collection `scores`
* **Document Path per Score:** `/scores/{studentId}_{subjectId}_{termId}`
* **Operation:** `set` (create or overwrite)
* **SDK Method:** `writeBatch().set()` committed via `batch.commit()`

## Path Parameters
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `studentId` | `string` | **Yes** | Unique ID of the student |
| `subjectId` | `string` | **Yes** | Unique ID of the subject |
| `termId` | `string` | **Yes** | Unique ID of the active term |

## Request Body Fields (Per Document)
| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `studentId` | `string` | **Yes** | Must match an existing student in the class |
| `subjectId` | `string` | **Yes** | Must match a configured subject for the class |
| `termId` | `string` | **Yes** | Must match an existing open term |
| `rawScore` | `number` | **Yes** | Numeric value between 0 and 100 inclusive |
| `enteredBy` | `string` | **Yes** | UID of the authenticated user submitting scores |
| `enteredAt` | `timestamp` | **Yes** | Server timestamp at time of write |

## Authentication & Authorization
* **Auth:** Firebase Auth ID token automatically attached via SDK. Token carries custom claim `role: "classmaster"` or `role: "subjectteacher"`.
* **Rules:**
  * Class Master can write scores for any student in their assigned class.
  * Subject Teacher can only write scores where `subjectId` is listed in their `assignedSubjects` array.
  * Parents and unauthenticated callers are denied all writes.