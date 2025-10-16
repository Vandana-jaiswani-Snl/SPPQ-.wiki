# OnPremise.Api Controllers Menu

---

## ProcqualController

- **Purpose:**  
  Provides API endpoints for updating and correcting process-related tables in Oracle, checking process ownership, and retrieving pending mandatory training requests.

- **Imports & Dependencies:**  
  - `IProcqualRepository` (injected, provides business/data access logic)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Newtonsoft.Json` (for JSON serialization)
  - `System.Data` (for DataSet)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for process qualification and related operations.

- **Constructor:**  
  - `ProcqualController(IProcqualRepository procqualRepository)`
    - **Purpose:** Injects the repository for process qualification operations.
    - **Input:** `IProcqualRepository procqualRepository`
    - **Output:** None

- **Methods:**

  ### UpdateProcessTable
  - **Route:** PUT `api/Procqual/UpdateProcessTable`
  - **Purpose:** Updates the process table in Oracle.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**  
    - Calls `procqualRepository.UpdateProcessTable()`.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.UpdateProcessTable()`

  ### UpdateProcessGoverningStandards
  - **Route:** PUT `api/Procqual/UpdateProcessGoverningStandards`
  - **Purpose:** Updates the governing standards table in Oracle.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**  
    - Calls `procqualRepository.UpdateProcessGoverningStandards()`.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.UpdateProcessGoverningStandards()`

  ### UpdateProcessReferences
  - **Route:** PUT `api/Procqual/UpdateProcessReferences`
  - **Purpose:** Updates the process references table in Oracle.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**  
    - Calls `procqualRepository.UpdateProcessReferences()`.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.UpdateProcessReferences()`

  ### CorrectProcessReferences
  - **Route:** GET `api/Procqual/CorrectProcessReferences/{Start_Date}/{End_Date}`
  - **Purpose:** Corrects process references between specified dates.
  - **Modifiers:** public
  - **Inputs:** `string Start_Date, string End_Date`
  - **Control Flow:**  
    - Calls `procqualRepository.CorrectProcessReferences()` with formatted dates.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.CorrectProcessReferences()`

  ### UpdateProcessStandards
  - **Route:** PUT `api/Procqual/UpdateProcessStandards`
  - **Purpose:** Updates the process standards table in Oracle.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**  
    - Calls `procqualRepository.UpdateProcessStandards()`.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.UpdateProcessStandards()`

  ### UpdateProcessOwners
  - **Route:** PUT `api/Procqual/UpdateProcessOwners`
  - **Purpose:** Updates the process owners table in Oracle.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**  
    - Calls `procqualRepository.UpdateProcessOwners()`.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.UpdateProcessOwners()`

  ### UpdateEmployeeQualifications
  - **Route:** PUT `api/Procqual/UpdateEmployeeQualifications`
  - **Purpose:** Updates the employee qualifications table in Oracle.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**  
    - Calls `procqualRepository.UpdateEmployeeQualifications()`.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.UpdateEmployeeQualifications()`

  ### CorrectEmployeeQualifications
  - **Route:** GET `api/Procqual/CorrectEmployeeQualifications/{Start_Date}/{End_Date}`
  - **Purpose:** Corrects employee qualifications between specified dates.
  - **Modifiers:** public
  - **Inputs:** `string Start_Date, string End_Date`
  - **Control Flow:**  
    - Calls `procqualRepository.CorrectEmployeeQualifications()` with formatted dates.
    - Returns JSON with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.CorrectEmployeeQualifications()`

  ### IsProcessOwner
  - **Route:** GET `api/Procqual/IsProcessOwner`
  - **Purpose:** Checks if the given employee is a process owner.
  - **Modifiers:** public
  - **Inputs:** `string employeeId`
  - **Control Flow:**  
    - Calls `procqualRepository.IsProcessOwner(employeeId)`.
    - Returns result as JSON.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult`
  - **Method Called:** `IProcqualRepository.IsProcessOwner()`

  ### GetPendingRequestTraining
  - **Route:** GET `api/Procqual/GetPendingRequestTraining/{EMPLOYEE_NO}`
  - **Purpose:** Retrieves pending mandatory training requests for an employee.
  - **Modifiers:** public, async
  - **Inputs:** `string EMPLOYEE_NO`
  - **Control Flow:**  
    - Calls `procqualRepository.GetPendingRequestTraining(EMPLOYEE_NO)` asynchronously.
    - Returns result as JSON.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `Task<ContentResult>`
  - **Method Called:** `IProcqualRepository.GetPendingRequestTraining()`

---