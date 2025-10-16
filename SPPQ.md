
***
Our processes maintained in the [System of Processes and Personnel Qualifications (SPPQ)](https://sppq.azurewebsites.net/home?iss=https%3A%2F%2Fsnl.okta.com) application embody the practices that we, as a company, rely upon to ensure quality and consistency in our deliverables. They define how we conduct our business and are aligned with our corporate business scope. In today's business environment, we must be flexible and responsive to opportunities as they arise, while remaining competitive from both cost and quality standpoints. Our System of Processes helps us in this environment by providing a well-defined system of proven processes we employ in our work. The guidance the processes provide also facilitates the broadening of our individual capabilities.

# Technical Summary: Application Tasks

---

## Overview

This application is a multi-project .NET Core solution designed for process management, document control, user qualification, and integration with external systems (such as Oracle, SQL Server, and Power Apps). It exposes a set of RESTful APIs and web interfaces for managing business processes, employee qualifications, document standards, and notifications.

---

## Key Functional Areas

### 1. Process Management
- **Controllers:** `ProcqualController`, `PipController`, `BestPracticeController`, `DCSController`, `PidbController`
- **Tasks:**
  - Insert, update, and correct process records and their relationships.
  - Manage process owners, governing standards, references, and status.
  - Retrieve process and subprocess information for various business apps (e.g., DCS, PIDB).
  - Support for process activation and email notifications.

### 2. Document & Standards Management
- **Controllers:** `StandardsController`, `StandardsExportDataController`
- **Tasks:**
  - Retrieve, add, and update training documents and document metadata.
  - Search and report on documents (new, removed, revised).
  - Export document and user-document data for integration or reporting.
  - Handle document rescind, approval, and revision workflows.

### 3. Employee & Qualification Management
- **Controllers:** `JVEmployeesController`, `ProcqualController`, `BestPracticeController`
- **Tasks:**
  - Insert and update employee and company records in SQL Server and Oracle.
  - Manage employee qualifications, pending training requests, and process ownership.
  - Integrate with external HR and qualification systems.

### 4. User Context & Security
- **Controllers:** Inherit from `BaseApiController` (e.g., `ProcessActivationEmailRecipientsController`)
- **Tasks:**
  - Automatic API token management and user context loading.
  - Role-based authorization for sensitive operations.
  - Secure access to user information, roles, and permissions.

### 5. Notification & Logging
- **Controllers:** `WeatherForecastController` (demo), `ProcessActivationEmailRecipientsController`
- **Tasks:**
  - Send notifications and emails for process activation and other events.
  - Centralized logging using Splunk for error tracking and auditing.

### 6. Integration & Configuration
- **Tasks:**
  - Securely retrieve service passwords and configuration from Azure Key Vault.
  - Support for multiple environments (Development, Test, Production).
  - Dependency injection for repositories and services.

---

## Technical Highlights

- **RESTful API Endpoints:** For CRUD operations on processes, documents, employees, and standards.
- **Database Integration:** Oracle, SQL Server, and Power Apps for data storage and retrieval.
- **Security:** Role-based access control, token management, and secure configuration.
- **Logging:** Splunk integration for centralized error and event logging.
- **Reporting:** Dynamic document and process reports for business analysis.
- **Extensibility:** Modular controllers and repository pattern for maintainability.

---

## Example Tasks by Controller

- **ProcessActivationEmailRecipientsController:**  
  Loads user context, displays process activation email recipient UI, handles errors and logs to Splunk.

- **BestPracticeController:**  
  Inserts best practice data and documents, returns results in JSON.

- **DCSController:**  
  Retrieves process and subprocess data for DCS app, returns as JSON.

- **JVEmployeesController:**  
  Updates/inserts JV employee and company data in SQL Server and Oracle.

- **StandardsController:**  
  Manages training documents, document metadata, and reporting.

- **ProcqualController:**  
  Updates process tables, governing standards, references, owners, and employee qualifications.

---

## Summary

The application automates and secures business process management, document control, employee qualification tracking, and notification workflows, with robust integration to external systems and centralized logging for operational transparency.