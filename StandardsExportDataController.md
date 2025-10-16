# OnPremise.Api Controllers Menu

---

## StandardsExportDataController

- **Purpose:**  
  Provides API endpoints for exporting standards-related data, specifically for inserting document and user-document records. All responses are returned in JSON format.

- **Imports & Dependencies:**  
  - `IStandardsExportDataRepository` (injected, provides business/data access logic)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Newtonsoft.Json` (for JSON serialization)
  - `System.Data` (for DataSet, not directly used in output)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for standards export data operations.

- **Constructor:**  
  - `StandardsExportDataController(IStandardsExportDataRepository repository)`
    - **Purpose:** Injects the repository for standards export data operations.
    - **Input:** `IStandardsExportDataRepository repository`
    - **Output:** None
    - **Control Flow:**  
      - Throws `ArgumentNullException` if the repository is null.

- **Methods:**

  ### InsertTblDocData
  - **Route:** PUT `api/StandardsExportData/InsertTblDocData`
  - **Purpose:** Inserts document data into the relevant table.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `repository.InsertTblDocData()`.
    - Returns the result as a string.
    - On exception, throws with context.
  - **Output:** `string`
  - **Method Called:** `IStandardsExportDataRepository.InsertTblDocData()`

  ### InsertTblUserTblDocData
  - **Route:** PUT `api/StandardsExportData/InsertTblUserTblDocData`
  - **Purpose:** Inserts user-document data into the relevant table.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `repository.InsertTblUserTblDoc()`.
    - Returns the result as a string.
    - On exception, throws with context.
  - **Output:** `string`
  - **Method Called:** `IStandardsExportDataRepository.InsertTblUserTblDoc()`

  ### InsertTblUserTblDocDataFirstTime
  - **Route:** PUT `api/StandardsExportData/InsertTblUserTblDocDataFirstTime`
  - **Purpose:** Inserts user-document data for the first time into the relevant table.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `repository.InsertTblUserTblDocFirstTime()`.
    - Returns the result as a string.
    - On exception, throws with context.
  - **Output:** `string`
  - **Method Called:** `IStandardsExportDataRepository.InsertTblUserTblDocFirstTime()`

---