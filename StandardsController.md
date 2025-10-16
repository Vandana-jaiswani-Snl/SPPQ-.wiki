# OnPremise.Api Controllers Menu

---

## StandardsController

- **Purpose:**  
  Provides API endpoints for managing and retrieving training documents, document metadata, and standards-related records. Supports operations for updating, adding, and searching documents, as well as generating reports.

- **Imports & Dependencies:**  
  - `IStandardsRepository` (injected, provides business/data access logic)
  - `Microsoft.AspNetCore.Mvc` (controller base)
  - `Newtonsoft.Json` (for JSON serialization)
  - `System.Data` (for DataSet)
  - Data models: `TrainingMartixDoc`, `GetTrainingDoc`, `SearchFilter`, `UpdateTraining`, `AddingTraining`, `GoverningStdsTrainingFromQuery`

- **Class:**  
  - **Type:** public class  
  - **Inherits:** Controller  
  - **Description:** ASP.NET Core controller for standards and training document operations.

- **Constructor:**  
  - `StandardsController(IStandardsRepository repository)`
    - **Purpose:** Injects the repository for standards operations.
    - **Input:** `IStandardsRepository repository`
    - **Output:** None

- **Methods:**

  ### GetTrainingRecordById
  - **Route:** GET `api/Standards/GetTrainingRecordById`
  - **Purpose:** Retrieves a training record by document ID.
  - **Inputs:** `int docId`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetDocById()`

  ### GetTrainingMatrixDoc
  - **Route:** POST `api/Standards/GetTrainingMatrixDoc`
  - **Purpose:** Retrieves training matrix documents for given doc and employee IDs.
  - **Inputs:** `TrainingMartixDoc trainingMartixDoc`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetTrainingMatrixDoc()`

  ### GetTrainingDocByUserAndDocIds
  - **Route:** POST `api/Standards/GetTrainingDocByUserAndDocIds`
  - **Purpose:** Retrieves training documents for a user and document IDs.
  - **Inputs:** `GetTrainingDoc getTrainingDoc`
  - **Output:** `ContentResult` (JSON IEnumerable)
  - **Method Called:** `IStandardsRepository.getTrainginDocByUserIDandDocIds()`

  ### GetProcessStandardsDoc
  - **Route:** POST `api/Standards/GetProcessStandardsDoc`
  - **Purpose:** Retrieves process standards document information.
  - **Inputs:** `GetTrainingDoc getTrainingDoc`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetProcessStandardsDoc()`

  ### GetAvailableDocuments
  - **Route:** POST `api/Standards/GetAvailableDocuments`
  - **Purpose:** Retrieves available documents for a given set of doc IDs and document class.
  - **Inputs:** `GetTrainingDoc getTrainingDoc`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetAvailableDocuments()`

  ### GetDocumentsInfoIncludeRescinded
  - **Route:** POST `api/Standards/GetDocumentsInfoIncludeRescinded`
  - **Purpose:** Retrieves document info including rescinded documents.
  - **Inputs:** `GetTrainingDoc getTrainingDoc`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetDocumentsInfoIncludeRescinded()`

  ### GetDocumentIdForSearch
  - **Route:** POST `api/Standards/GetDocumentIdForSearch`
  - **Purpose:** Retrieves document IDs based on a search filter.
  - **Inputs:** `SearchFilter searchFilter`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetDocumentIdForSearch()`

  ### GetTrainingDocByUserAndId
  - **Route:** GET `api/Standards/GetTrainingDocByUserAndId`
  - **Purpose:** Retrieves training documents for a user and a single document ID.
  - **Inputs:** `int docId, string UserNum`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetUserDocsById()`

  ### UpdateTraining
  - **Route:** POST `api/Standards/UpdateTraining`
  - **Purpose:** Updates a training record.
  - **Inputs:** `UpdateTraining traningRecord`
  - **Output:** `ContentResult` (JSON status)
  - **Method Called:** `IStandardsRepository.UpdateTraningRecord()`

  ### AddTraining
  - **Route:** POST `api/Standards/AddTraining`
  - **Purpose:** Adds a new training record.
  - **Inputs:** `AddingTraining trainingRecord`
  - **Output:** `ContentResult` (JSON status)
  - **Method Called:** `IStandardsRepository.AddTraningRecord()`

  ### GetDocsForStandardsViewer
  - **Route:** GET `api/Standards/GetDocsForStandardsViewer`
  - **Purpose:** Retrieves documents for standards viewer dropdown.
  - **Inputs:** None
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetDocsForStandardsViewer()`

  ### GetDocsForNewDocsReport
  - **Route:** GET `api/Standards/GetDocsForNewDocsReport`
  - **Purpose:** Retrieves documents for the new documents report.
  - **Inputs:** `DateTime currentDate, int maxDocIdForLastMonth`
  - **Output:** `ContentResult` (JSON DataTable)
  - **Method Called:** `IStandardsRepository.GetDocsForNewDocsReport()`

  ### GetDocsForRemovedDocsReport
  - **Route:** GET `api/Standards/GetDocsForRemovedDocsReport`
  - **Purpose:** Retrieves documents for the removed documents report.
  - **Inputs:** `DateTime 