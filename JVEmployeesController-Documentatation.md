# OnPremise.Api Controllers Menu

---

## JVEmployeesController

- **Purpose:**  
  Manages API endpoints for updating and inserting JV (Joint Venture) employee and company data in SQL Server and Oracle databases.

- **Imports & Dependencies:**  
  - `IJvEmployeesRepository` (injected, provides data access)
  - `JV_COMPANY_ADMIN`, `JV_EMPLOYEES_ADMIN` (data models for company and employee)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Newtonsoft.Json` (for JSON serialization)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for JV employee and company operations.

- **Constructor:**  
  - `JVEmployeesController(IJvEmployeesRepository jvEmployeesRepository)`
    - **Purpose:** Injects the repository for JV employee data.
    - **Input:** `IJvEmployeesRepository jvEmployeesRepository`
    - **Output:** None

- **Methods:**

  ### UpdateAzureJVTable
  - **Route:** PUT `api/JVEmployees`
  - **Purpose:** Updates or inserts JV employee data in the SQL Server table.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Calls `jvEmployeesRepository.UpdateJvEmployees()`.
    - Returns a JSON result with status code and message.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IJvEmployeesRepository.UpdateJvEmployees()`
  - **See Also:**  
    - [IJvEmployeesRepository](../Domain/Repository/IJvEmployeesRepository.cs)

  ### UpdateJvCompanyTableOracl
  - **Route:** POST `api/JVEmployees/UpdateJvCompanyTableOracl`
  - **Purpose:** Updates or inserts JV company data in the Oracle table.
  - **Modifiers:** public
  - **Inputs:** `JV_COMPANY_ADMIN _COMPANY_ADMIN`
  - **Control Flow:**
    - Calls `jvEmployeesRepository.UpdateJvCompanyTableOracl(_COMPANY_ADMIN)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IJvEmployeesRepository.UpdateJvCompanyTableOracl()`
  - **See Also:**  
    - [JV_COMPANY_ADMIN](../Domain/JV/JV_COMPANY_ADMIN.cs)

  ### InsertJvCompanyTableOracl
  - **Route:** POST `api/JVEmployees/InsertJvCompanyTableOracl`
  - **Purpose:** Inserts JV company data into the Oracle table.
  - **Modifiers:** public
  - **Inputs:** `JV_COMPANY_ADMIN _COMPANY_ADMIN`
  - **Control Flow:**
    - Calls `jvEmployeesRepository.InsertJvCompanyTableOracl(_COMPANY_ADMIN)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IJvEmployeesRepository.InsertJvCompanyTableOracl()`
  - **See Also:**  
    - [JV_COMPANY_ADMIN](../Domain/JV/JV_COMPANY_ADMIN.cs)

  ### InsertJvPersonnelTableOracle
  - **Route:** POST `api/JVEmployees/InsertJvPersonnelTableOracle`
  - **Purpose:** Inserts JV personnel data into the Oracle table.
  - **Modifiers:** public
  - **Inputs:** `JV_EMPLOYEES_ADMIN _EMPLOYEES_ADMIN`
  - **Control Flow:**
    - Calls `jvEmployeesRepository.InsertJvPersonnelTableOracle(_EMPLOYEES_ADMIN)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IJvEmployeesRepository.InsertJvPersonnelTableOracle()`
  - **See Also:**  
    - [JV_EMPLOYEES_ADMIN](../Domain/JV/JV_EMPLOYEES_ADMIN.cs)

  ### UpdateJvPersonnelTableOracle
  - **Route:** POST `api/JVEmployees/UpdateJvPersonnelTableOracle`
  - **Purpose:** Updates JV personnel data in the Oracle table.
  - **Modifiers:** public
  - **Inputs:** `JV_EMPLOYEES_ADMIN _EMPLOYEES_ADMIN`
  - **Control Flow:**
    - Calls `jvEmployeesRepository.UpdateJvPersonnelTableOracle(_EMPLOYEES_ADMIN)`.
    - Returns a JSON result with status code.
    - On exception, returns error details in JSON.
  - **Output:** `ContentResult` (JSON)
  - **Method Called:** `IJvEmployeesRepository.UpdateJvPersonnelTableOracle()`
  - **See Also:**  
    - [JV_EMPLOYEES_ADMIN](../Domain/JV/JV_EMPLOYEES_ADMIN.cs)

---