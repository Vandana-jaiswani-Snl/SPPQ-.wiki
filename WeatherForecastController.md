# OnPremise.Api Controllers Menu

---

## WeatherForecastController

- **Purpose:**  
  Provides an API endpoint to generate and return a list of weather forecasts with random data. Includes a private method for sending test emails (not exposed as an API endpoint).

- **Imports & Dependencies:**  
  - `WeatherForecast` (model for forecast data)
  - `KeyVaultSecrets` (for user name info)
  - `SendEmailBody` (for email payloads, used in private method)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Newtonsoft.Json` (for JSON serialization)
  - `System.Net.Http` (for HTTP client in email method)

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for weather forecast demo and test email functionality.

- **Constructor:**  
  - `WeatherForecastController()`
    - **Purpose:** Default constructor, no dependencies injected.
    - **Input:** None
    - **Output:** None

- **Methods:**

  ### GetStuff
  - **Route:** GET `[controller]`
  - **Purpose:** Returns a list of 5 randomly generated weather forecasts.
  - **Modifiers:** public, async
  - **Inputs:** None
  - **Control Flow:**
    - Creates a random number generator.
    - Generates 5 `WeatherForecast` objects with random temperature and summary.
    - Sets `CertNameCount` to the current user name from `KeyVaultSecrets`.
    - Returns the array as an enumerable.
  - **Output:** `Task<IEnumerable<WeatherForecast>>`
  - **Method Called:** None (uses model and static data)
  - **See Also:**  
    - [WeatherForecast](../Models/WeatherForecast.cs)

  ### SendEmail (private)
  - **Purpose:** Sends a test email using an external notification API.
  - **Modifiers:** private, async
  - **Inputs:** None
  - **Control Flow:**
    - Constructs a `SendEmailBody` object with test data.
    - Serializes the payload to JSON.
    - Sends an HTTP POST request to the notification API.
    - Returns true if the response status is OK, otherwise false.
  - **Output:** `Task<bool>`
  - **Method Called:** None (uses HTTP client and JSON serialization)
  - **See Also:**  
    - [SendEmailBody](../GlobalClasses/SendEmailBody.cs)

---