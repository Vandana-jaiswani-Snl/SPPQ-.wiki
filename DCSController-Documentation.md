# DCSController Documentation

## Name
**DCSController**

---

## Detail & Purpose
Handles API requests for DCS (Distributed Control System) related data.  
Provides an endpoint to retrieve process and subprocess information for the DCS app.  
Returns results in JSON format.

---

## Imports & Dependencies (Line by Line)
- `using System;`  
  Provides base .NET types and exception handling.
- `using System.Collections.Generic;`  
  Supports generic collections (not directly used in this file).
- `using System.Linq;`  
  Enables LINQ queries (not directly used in this file).
- `using System.Threading.Tasks;`  
  Supports asynchronous programming.
- `using Microsoft.AspNetCore.Mvc;`  
  Supplies ASP.NET Core MVC controller base classes and attributes.
- `using OnPremise.Api.Domain.Repository;`  
  Imports the `IDcsRepository` interface for dependency injection.
- `using System.Data;`  
  Provides ADO.NET data structures (`DataSet`).
- `using Newtonsoft.Json;`  
  Used for JSON serialization.

---

## Classes

### DCSController
- **Type:** Class
- **Modifier:** public
- **Description:** ASP.NET Core MVC controller for DCS operations.
- **InheritFrom:** `Controller`
- **Dependencies:**  
  - `IDcsRepository` (injected via constructor)

#### Methods

---

### Constructor

#### `DCSController(IDcsRepository dcsRepository)`
- **Purpose:**  
  Initializes the controller with a repository for DCS data operations.
- **Modifiers:**  
  public
- **Inputs:**  
  - `IDcsRepository dcsRepository`: The repository instance for DCS data access.
- **Control Flow:**  
  - Assigns the repository to a private field.
- **Output:**  
  None (constructor).
- **Method Called:**  
  None directly.
- **See Also:**  
  - `IDcsRepository`

---

### Method: GetProcessSubporcessDCS

#### `public async Task<ContentResult> GetProcessSubporcessDCS()`
- **Purpose:**  
  Retrieves process and subprocess data for the DCS application.
- **Modifiers:**  
  public, async
- **Inputs:**  
  None (no parameters).
- **Control Flow:**  
  - Creates a new `DataSet`.
  - Calls `dcsRepository.GetPorcessSubprocessDCS()` asynchronously.
  - Serializes the result to JSON and returns it as content.
  - On exception, sets HTTP status to BadRequest and returns error details in JSON.
- **Output:**  
  `ContentResult` (JSON string with data or error).
- **Method Called:**  
  - `IDcsRepository.GetPorcessSubprocessDCS()`
  - `JsonConvert.SerializeObject()`
- **See Also:**  
  - `IDcsRepository`

---

## See Also
- [IDcsRepository](../Domain/Repository/IDcsRepository.cs)
- [Controller (ASP.NET Core)](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.controller)