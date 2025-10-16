# Classes Defined for Dependency Injection

Below are the main classes registered for dependency injection in your solution:

---

## SPPQ.WebApp
- `SppqControllerActivator`  
  Registered as a singleton for `IControllerActivator`.  
  Used to customize controller activation, likely for dependency injection and configuration.

---

## SPPQ.Api
- `SppqControllerActivator`  
  Registered as a singleton for `IControllerActivator`.  
  Handles controller activation with custom configuration and dependencies.

- `HttpContextAccessor`  
  Registered as a singleton for `IHttpContextAccessor`.  
  Provides access to the current HTTP context throughout the application.

---

## OnPremise.Api
- `SppqControllerActivator`  
  Registered as a singleton for `IControllerActivator`.  
  Used for custom controller activation and dependency injection.

---

## Common Service Registrations
- `IHttpContextAccessor`  
  Registered in API projects to provide HTTP context access.

- Browser Detection Service  
  Registered via `AddBrowserDetection()` for device/browser info.

---

**Note:**  
Other services (like MVC controllers, authentication handlers, and browser detection) are registered via framework extension methods and are not custom classes.  
If you need details on specific interfaces or want to see all service registrations, let me know!