# OnPremise.Api Controllers Menu

---

## PipController

- **Purpose:**  
  Provides API endpoints for managing PIP (Process Improvement Program) data, including inserting PIP status, inserting PIP records, and updating PIP process relationships.

- **Imports & Dependencies:**  
  - `IPipRepository` (injected, provides data access and business logic)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Newtonsoft.Json` (for JSON serialization)
  - `System.Data` (for DataSet, not directly used in output)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for PIP operations.

- **Constructor:**  
  - `PipController(IPipRepository repository)`
    - **Purpose:** Injects the repository for PIP data operations.
    - **Input:** `IPipRepository repository`
    - **Output:** None
    - **Control Flow:**  
      - Throws `ArgumentNullException` if the repository is null.

- **Methods:**

  ### InsertPipStatus
  - **Route:** PUT `[controller]/InsertPipStatus`
  - **Purpose:** Inserts PIP status data.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `repository.InsertTblStatus()`.
    - Returns the result as a string.
    - On exception, throws with context.
  - **Output:** `string`
  - **Method Called:** `IPipRepository.InsertTblStatus()`

  ### InsertPip
  - **Route:** PUT `[controller]/InsertPip`
  - **Purpose:** Inserts a new PIP record.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `repository.InsertPip()`.
    - Returns the result as a string.
    - On exception, throws with context.
  - **Output:** `string`
  - **Method Called:** `IPipRepository.InsertPip()`

  ### UpdatePipWwbPip
  - **Route:** POST `[controller]/UpdatePipWwbPip`
  - **Purpose:** Updates the relationship between PIP and WebPip processes.
  - **Modifiers:** public
  - **Inputs:** `int NewProcessID, int PreviousProcessID`
  - **Control Flow:**
    - Calls `repository.UpdatePipWebPip(NewProcessID, PreviousProcessID)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IPipRepository.UpdatePipWebPip()`

---