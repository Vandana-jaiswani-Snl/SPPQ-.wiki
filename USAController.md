# OnPremise.Api Controllers Menu

---

## USAController

- **Purpose:**  
  Provides an API endpoint to retrieve the USA service password, likely for integration or configuration purposes.

- **Imports & Dependencies:**  
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Serilog` (logging, not used in this file)
  - `Newtonsoft.Json` (not used in this file)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for exposing the USA service password.

- **Constructor:**  
  - `USAController(string servicePassword)`
    - **Purpose:** Initializes the controller with the USA service password.
    - **Input:** `string servicePassword`
    - **Output:** None
    - **Control Flow:**  
      - Assigns the input password to a private field.
      - Catches and rethrows exceptions with stack trace.

- **Methods:**

  ### GetUSAServicePassword
  - **Route:** GET `[controller]/GetUSAServicePassword`
  - **Purpose:** Returns the USA service password.
  - **Modifiers:** public
  - **Inputs:** None
  - **Control Flow:**
    - Returns the value of `_servicePassword`.
    - Catches and rethrows exceptions with stack trace.
  - **Output:** `string` (the service password)
  - **Method Called:** None
  - **See Also:**  
    - The password is set via the constructor and may be retrieved from configuration or a secure store.

---