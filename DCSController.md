# OnPremise.Api Controllers Menu

---

## DCSController

- **Purpose:**  
  Handles API requests for Distributed Control System (DCS) data, specifically process and subprocess information.

- **Imports & Dependencies:**  
  - `IDcsRepository` (injected, provides data access)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `System.Data` (for DataSet)
  - `Newtonsoft.Json` (for JSON serialization)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for DCS operations.

- **Constructor:**  
  - `DCSController(IDcsRepository dcsRepository)`
    - **Purpose:** Injects the repository for DCS data.
    - **Input:** `IDcsRepository dcsRepository`
    - **Output:** None

- **Methods:**

  ### GetProcessSubporcessDCS
  - **Route:** GET `api/DCS/GetProcessSubporcessDCS`
  - **Purpose:** Returns process and subprocess data for the DCS app in JSON format.
  - **Modifiers:** public, async
  - **Inputs:** None
  - **Control Flow:**
    - Creates a new `DataSet`.
    - Calls `dcsRepository.GetPorcessSubprocessDCS()` asynchronously.
    - Serializes the result to JSON and returns as content.
    - On exception, sets HTTP status to BadRequest and returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IDcsRepository.GetPorcessSubprocessDCS()`
  - **See Also:**  
    - [IDcsRepository](../Domain/Repository/IDcsRepository.cs)

---

If you need the menu for other controllers, let me know which one next!