# OnPremise.Api Controllers Menu

---

## NDSController

- **Purpose:**  
  Provides API endpoints for retrieving NDS (likely "Normalized Data Structure") related data such as level types, processes, governing standards, owners, references, and standards.

- **Imports & Dependencies:**  
  - `INdsRepository` (injected, provides data access)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `System.Data` (for DataTable)
  - `Newtonsoft.Json` (for JSON serialization)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for NDS operations.

- **Constructor:**  
  - `NDSController(INdsRepository ndsRepository)`
    - **Purpose:** Injects the repository for NDS data.
    - **Input:** `INdsRepository ndsRepository`
    - **Output:** None

- **Methods:**

  ### LevelTypes
  - **Route:** GET `api/NDS/LevelTypes`
  - **Purpose:** Returns all level types as a JSON DataTable.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `ndsRepository.LevelTypes()`.
    - Serializes the result to JSON and returns as content.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `INdsRepository.LevelTypes()`
  - **See Also:**  
    - [INdsRepository](../Domain/Repository/INdsRepository.cs)

  ### Processes
  - **Route:** GET `api/NDS/Processes`
  - **Purpose:** Returns all processes as a JSON DataTable.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `ndsRepository.Processes()`.
    - Serializes the result to JSON and returns as content.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `INdsRepository.Processes()`

  ### ProcessGoverningStandards
  - **Route:** GET `api/NDS/ProcessGoverningStandards`
  - **Purpose:** Returns governing standards for processes as a JSON DataTable.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `ndsRepository.ProcessGoverningStandards()`.
    - Serializes the result to JSON and returns as content.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `INdsRepository.ProcessGoverningStandards()`

  ### ProcessOwners
  - **Route:** GET `api/NDS/ProcessOwners`
  - **Purpose:** Returns process owners as a JSON DataTable.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `ndsRepository.ProcessOwners()`.
    - Serializes the result to JSON and returns as content.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `INdsRepository.ProcessOwners()`

  ### ProcessReferences
  - **Route:** GET `api/NDS/ProcessReferences`
  - **Purpose:** Returns process references as a JSON DataTable.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `ndsRepository.ProcessReferences()`.
    - Serializes the result to JSON and returns as content.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `INdsRepository.ProcessReferences()`

  ### ProcessStandards
  - **Route:** GET `api/NDS/ProcessStandards`
  - **Purpose:** Returns process standards as a JSON DataTable.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `ndsRepository.ProcessStandards()`.
    - Serializes the result to JSON and returns as content.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `INdsRepository.ProcessStandards()`

---