# OnPremise.Api Controllers Menu

---

## PidbController

- **Purpose:**  
  Provides API endpoints for managing PIDB (Power Apps Integration Database) operations, including inserting program and revision data, and updating or deleting process-related records.

- **Imports & Dependencies:**  
  - `IPutrRepository` (injected, provides data access and business logic)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Newtonsoft.Json` (for JSON serialization)
  - `System.Data` (for DataSet, though not directly used in output)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for PIDB operations.

- **Constructor:**  
  - `PidbController(IPutrRepository repository)`
    - **Purpose:** Injects the repository for PIDB data operations.
    - **Input:** `IPutrRepository repository`
    - **Output:** None
    - **Control Flow:**  
      - Throws `ArgumentNullException` if the repository is null.

- **Methods:**

  ### InsertPutrProgramsData
  - **Route:** PUT `[controller]/InsertPutrProgramsData`
  - **Purpose:** Inserts program data into the PIDB.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `repository.InsertPrograms()`.
    - Returns the result as a string.
    - On exception, throws with context.
  - **Output:** `string`
  - **Method Called:** `IPutrRepository.InsertPrograms()`

  ### InsertRevisionData
  - **Route:** PUT `[controller]/InsertRevisionData`
  - **Purpose:** Inserts revision data into the PIDB.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `repository.InsertRevisions()`.
    - Returns the result as a string.
    - On exception, throws with context.
  - **Output:** `string`
  - **Method Called:** `IPutrRepository.InsertRevisions()`

  ### UpdateCodeCmteEventProcess
  - **Route:** POST `[controller]/UpdateCodeCmteEventProcess`
  - **Purpose:** Updates code committee event process records.
  - **Modifiers:** public
  - **Inputs:** `int NewProcessID, int PreviousProcessID`
  - **Control Flow:**
    - Calls `repository.UpdateCodeCmteEventProcess(NewProcessID, PreviousProcessID)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IPutrRepository.UpdateCodeCmteEventProcess()`

  ### DeleteDcsTblDocByProcessId
  - **Route:** POST `[controller]/DeleteDcsTblDocByProcessId`
  - **Purpose:** Deletes DCS table document by process ID.
  - **Modifiers:** public
  - **Inputs:** `int ProcessId`
  - **Control Flow:**
    - Calls `repository.DeleteDcsTblDcsProcess(ProcessId)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IPutrRepository.DeleteDcsTblDcsProcess()`

  ### UpdateDcsTblDcsProcess
  - **Route:** POST `[controller]/UpdateDcsTblDcsProcess`
  - **Purpose:** Updates DCS table process records.
  - **Modifiers:** public
  - **Inputs:** `int NewProcessID, int PreviousProcessID`
  - **Control Flow:**
    - Calls `repository.UpdateDcsTblDcsProcess(NewProcessID, PreviousProcessID)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IPutrRepository.UpdateDcsTblDcsProcess()`

  ### UpdatePidbBaseSettings
  - **Route:** POST `[controller]/UpdatePidbBaseSettings`
  - **Purpose:** Updates PIDB base settings for a process.
  - **Modifiers:** public
  - **Inputs:** `int NewProcessID, int PreviousProcessID`
  - **Control Flow:**
    - Calls `repository.UpdatePidbBaseSettings(NewProcessID, PreviousProcessID)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IPutrRepository.UpdatePidbBaseSettings()`

---