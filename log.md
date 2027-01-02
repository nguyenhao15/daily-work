### 2027-01-02

- 18:56:06 | mindx
  → feat(maintenance): take approvers from the workflow configuration Maintenance no longer names the SPACE manager for review steps; the nodes' configured approvers are the only source. Every environment needs them set up before this runs, otherwise tickets cannot be created. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 18:46:40 | mindx
  → chore: record the impersonation review lessons Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 18:46:40 | mindx
  → feat(admin): let admins view the app as another user, read-only An admin can start a 30-minute view from user management. The backend blocks every write by default and records each start in impersonationLog. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 17:18:20 | mindx
  → chore: record the server-searched picker lesson Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 17:18:20 | mindx
  → feat(web): configure node approvers in the workflow builder Add the approver list and form to the node action panel, with person, department and position pickers and an effective period in Vietnam time. The employee picker now searches on the server, and error retry buttons no longer submit a surrounding form. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 16:32:53 | mindx
  → chore: record review lessons and the business time zone rule Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 16:32:53 | mindx
  → feat(workflow): configure fixed approvers per node action Add the ASSIGN_APPROVER action type, the process_node_approver table with an effective period, its admin API and publish check. Approvers are added to the module's assignees, one task per person. A routing rule without staff now assigns the department manager. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 16:14:50 | mindx
  → docs(maintenance): plan configurable approvers per workflow node Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 16:14:50 | mindx
  → fix(audit): write audit logs after commit and widen module check constraints An audit with module WORKFLOW violated audits_module_check and broke the session, so creating a maintenance ticket failed. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 13:26:44 | mindx
  → chore: align the modal layout rule for web forms Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 13:26:44 | mindx
  → fix(web): add the close-ticket button and keep task dialog actions visible Also make the technician error match its field label. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 13:26:44 | mindx
  → feat(maintenance): add CLOSED outcome and send REWORK to the manager Align the plan, builder guide and engine doc with the drawn diagram. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 13:26:44 | mindx
  → feat(web): submit maintenance workflow tasks from ticket detail Send flat, edited-only fields on ticket PUT and replace the missing available-actions call with buttons built from the current node's transitions. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 13:26:44 | mindx
  → docs(maintenance): plan the web phase and add the workflow builder guide Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 11:49:57 | mindx
  → feat: Add workflow admin permissions and enhance transition controller - Implemented @PreAuthorize annotations for admin-only access on workflow process transition endpoints. - Created WorkflowPermissions class to centralize permission expressions. - Updated WorkflowProcessTransitionController to enforce admin permissions on create, update, soft delete, and hard delete operations. - Enhanced unit tests to cover new permission checks and workflow logic. - Updated documentation to reflect changes in workflow plan and task submission requirements. 

- 11:29:36 | mindx
  → feat: Enhance workflow process validation and error handling - Added new error code `INVALID_WORKFLOW_DIAGRAM` to `WorkflowErrorCode` for better error categorization. - Implemented `WorkflowDiagramProblem` and `WorkflowDiagramValidator` to validate workflow diagrams before publishing. - Updated `WorkflowProcessFacade` to check diagram validity during updates and publishing. - Enhanced `ProcessNodeRepository` with a method to find non-deleted nodes by process ID and type. - Added tests for workflow diagram validation and publishing scenarios, ensuring proper error handling for invalid diagrams. - Updated documentation to reflect changes in workflow engine design and validation processes. 

- 11:12:28 | mindx
  → feat: add payment tracking contract module - Implement contract entity, repository, service, controller, DTOs, mapper, enums, permissions, and exception handling - Add PAYMENT_TRACKING to ModuleEnum - Add V1__create_payment_contract.sql migration and unit tests for PaymentContractServiceImpl - Remove legacy CRM Contract entity - Update application.properties 

- 11:06:29 | mindx
  → Add WorkflowNodeVisitFlowTest and enhance WorkflowProcessEngineImplTest - Introduced WorkflowNodeVisitFlowTest to validate workflow node visit logic with various approval modes and transitions. - Updated WorkflowProcessEngineImplTest to reflect changes in transition context codes and ensure accurate event publishing. - Added documentation reference for engine target design in DOCUMENT_INDEX.md. - Removed empty CLAUDE.md file from new-frontend. 

- 10:12:36 | mindx
  → fix(maintenance): wire workflow events and assign each step - start and complete the MAINTENANCE workflow through WorkflowProcessItemEvent - assign each of the 5 steps; ignore client branch and assignee overrides - PUT keeps omitted fields, cannot change status of a ticket with a workflow - ticket creation now fails without a PUBLISHED MAINTENANCE workflow - update engine guide, rules and add the 5-step plan The web PUT payload still does not match the endpoint; fix before release. Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 09:40:45 | mindx
  → chore(agents): check view file line limit in review gate and trim agent rules - review-gate.sh fails a web view file that newly exceeds the line limit;   add scripts/test-review-gate.sh - load only the rules and skills that match a change - keep the line limit statement in STYLES.md only - separate the Claude and Antigravity review processes Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 09:17:33 | repo
  → base 

- 09:17:25 | repo
  → base 

- 00:43:22 | mindx
  → feat(settings): add settings.json to exclude specific markdown files from Claude processing 

- 00:41:02 | mindx
  → Refactor learn skill documentation for clarity and consistency; update AGENTS.md and CLAUDE.md with new command handling guidelines; create DOCUMENT_INDEX.md for improved document navigation; revise ARCHITECT_INDEX.md for better readability and accuracy. 

- 00:22:06 | repo
  → base 

- 00:22:06 | repo
  → gate 

- 00:05:43 | c
  → bad 

- 00:04:03 | c
  → bad 

- 00:01:05 | c
  → base 

---

### 2027-01-01

- 23:22:02 | mindx
  → refactor: remove obsolete skills and documentation files - Deleted `run-workflow` skill documentation as it is no longer needed. - Removed `gen-skills` and `module-boundary-protection` skills due to redundancy. - Cleaned up `writing-guidelines` skill and related references. - Updated `development-guide.md` to reflect changes in frontend review processes. - Adjusted `FORM_ARCHITECTURE.md` and `MODULE_IMPORT_EXPORT_GUIDELINES.md` for clarity and consistency. - Refined `SCHEMA_ARCHITECTURE.md` to include new entity file structure rules. - Enhanced `ActionConfigSelector`, `ActionDefineList`, and `WorkFlowDefineList` components by optimizing state management. - Removed unnecessary imports in `EdgeConfigModal.tsx` for cleaner code. 

- 23:03:33 | gate-test
  → init 

- 17:32:09 | PersonalTracking
  → feat(ci): add TestFlight deployment workflow and update eas.json for production environment refactor(readwise): remove QuoteWidget and related services from the project 

- 16:42:54 | PersonalTracking
  → fix(mobile): rename assetSync.db so Metro resolves it as source Metro lists .db as an asset extension, so './assetSync.db' was looked up as a SQLite asset and the iOS bundle failed. Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com> 

- 16:42:45 | PersonalTracking
  → fix(mobile): rename assetSync.db so Metro resolves it as source Metro lists .db as an asset extension, so './assetSync.db' was looked up as a SQLite asset and the iOS bundle failed. Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com> 

- 16:38:19 | PersonalTracking
  → feat(db): run asset sync migration with Flyway Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 16:34:23 | PersonalTracking
  → feat(rules): add mobile-specific paths and update symlinks for Claude rules and skills 

- 16:26:38 | PersonalTracking
  → fix(review): send deleted wallets on pull, track asset sync migration Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

- 16:24:05 | PersonalTracking
  → feat(sync): sync assets, savings, investments and asset transactions Co-Authored-By: Claude Sonnet 5.6 <noreply@anthropic.com> 

---

### 2026-12-31

- 23:24:35 | mindx
  → docs: add ARCHITECT_INDEX line-range map 

---

### 2026-12-30

- 22:15:46 | mindx
  → docs(rules): capture modal sticky footer, multi-select reset, CTA parity, and schema text globs 

---

### 2026-12-29

- 23:10:14 | PersonalTracking
  → feat(expense): add subscription module exports to expense index 

- 21:15:47 | mindx
  → docs: add AGENTS.md for automated phase review and PR workflow guidelines 

- 19:48:49 | mindx
  → feat(router): add modular router architecture design specification 

- 05:17:36 | mindx
  → refactor(EmployeeDirectoryTable): improve code formatting and enhance loading spinner display 

---

### 2026-12-28

- 21:57:21 | mindx
  → refactor(ProfileHeader): improve layout spacing and clean up button components 

- 21:43:12 | mindx
  → feat: add Flyway dependencies and configure migration settings; refactor department and position forms for improved structure and accessibility 

---

### 2026-12-27

- 20:19:23 | PersonalTracking
  → refactor(statCard): improve code readability and formatting for TONE_STYLES and component structure 

- 20:09:15 | PersonalTracking
  → chore: update .gitignore to include .ipa files and fix package.json formatting 

- 19:29:38 | mindx
  → refactor(hr-fe): format imports and set form mode to 'onBlur' in EmployeeForm 

- 17:57:41 | mindx
  → feat(auth): enhance OTP request handling in axios client to avoid authorization header for OTP requests 

- 17:48:33 | mindx
  → feat(auth): implement OTP authentication flow with email verification - Add OtpAuthenticationPrincipal to represent authenticated users with OTP. - Create OtpTokenFilter to handle OTP token validation and authentication. - Introduce SecureCredentialGenerator for generating temporary passwords and OTPs. - Update application properties to include OTP configuration settings. - Implement OtpAuthService with methods for initiating and verifying OTP login. - Add tests for OtpAuthService to ensure correct OTP handling and rate limiting. - Enhance UserServiceImpl to support OTP-based login and account creation. - Create frontend components for OTP verification and resend functionality. - Update API actions and hooks to support OTP login flow. - Modify LoginPage to handle OTP challenges and display appropriate UI. 

- 11:23:47 | PersonalTracking
  → fix(wallet): filter out deleted wallets in getUnSyncedWallets method 

- 09:56:19 | mindx
  → feat: integrate ComboboxComponent for module and action type selection in ProcessNodeActionsPanel and DepartmentRoutingToolbar; enhance SingleCombobox for better accessibility and styling 

- 09:49:09 | mindx
  → feat: enhance DepartmentRoutingServiceImpl to normalize input values and update related tests; improve frontend components with better state handling and accessibility features 

- 09:41:35 | mindx
  → feat: implement workflow process management features - Add hooks for managing workflow processes including fetching, creating, updating, and deleting processes. - Introduce context and state management for workflow process workspace. - Create new pages and components for department routing and workflow builder. - Define types and schemas for workflow processes, transitions, and department routing. - Implement utility functions for building canvas graphs for workflow visualization. - Update API endpoints for workflow process interactions. 

- 09:09:11 | mindx
  → refactor: remove ManualRoutingStrategy and update related classes - Deleted ManualRoutingStrategy class and its implementation. - Refactored imports in ProcessTaskInfoDto, ProcessTaskRequestDto, and ProcessTaskEntity to use new enums. - Updated ProcessTaskService interface and its implementation to include new methods for task completion and cancellation. - Introduced new event classes for workflow actions and transitions. - Removed CriteriaRuleEvaluator and its implementation due to redundancy. - Updated ProcessAssignConfigRepository and ProcessTaskRepository to remove unused methods. - Added AssignTypeEnum for better task assignment handling. - Removed associated tests for CriteriaRuleEvaluator. 

- 09:00:22 | mindx
  → Refactor PaymentContractServiceImpl to use ContractValidationHelper for validation and normalization; remove unused dependencies and methods. Add new repository for ProcessNodeAction and update related tests. Enhance DepartmentRoutingRepository with active rule query. Implement unit tests for new workflow process features and ensure existing functionality is preserved. 

---

### 2026-12-26

- 22:20:08 | mindx
  → feat: implement access control for business units in SecurityRepoUtil and update related services 

- 21:58:22 | mindx
  → feat: refactor PaymentContract to use Long instead of UUID for identifiers and add idempotencyKey 

- 21:33:03 | mindx
  → feat: add payment tracking contract module - Implement contract entity, repository, service, controller, DTOs, mapper, enums, permissions, and exception handling - Add PAYMENT_TRACKING to ModuleEnum - Add V1__create_payment_contract.sql migration and unit tests for PaymentContractServiceImpl - Remove legacy CRM Contract entity - Update application.properties 

---

### 2026-12-24

- 05:31:08 | PowerPlatforms
  → Add workflows for verifying caller and writing audit logs - Created PTA_V2_Child_VerifyCaller workflow to validate caller's email and role against SharePoint lists. - Implemented PTA_V2_Child_WriteAuditLog workflow to log actions performed on contracts. - Refactored PTA_V2_CreateContract workflow to utilize new verification and logging workflows, enhancing modularity and readability. - Removed redundant compose actions and replaced them with structured payloads for better data handling. 

---

### 2026-12-23

- 21:33:42 | PowerPlatforms
  → Add new environment variable definitions and workflow for PTA V2 Create Contract - Introduced a new workflow definition for PTA V2 Create Contract with ID 11A1B2C3-96F8-F111-A2D0-00224819A344. - Added environment variable definitions for:   - Audit Logs (space_pta_list_AuditLogs)   - Customer Deposits (space_pta_list_CustomerDeposits)   - Deposit Requests (space_pta_list_DepositRequests)   - Invoice Lines (space_pta_list_InvoiceLines) 

- 05:05:46 | PowerPlatforms
  → Add detailed specifications for Payment and Deposit processing and SharePoint Lists schema - Introduced a comprehensive document outlining the payment declaration flow, cache recalculation, and refund processes in the Payment Tracking system. - Added specifications for handling deposits, holds, and compensation, including test cases for various scenarios. - Created a new document detailing the schema for nine SharePoint lists, including data types, indexing, and permissions for each table. 

---

### 2026-12-22

- 05:06:44 | PowerPlatforms
  → feat: Add invoice logic documentation outlining architecture, workflows, and data sources for PaymentTrackingSystem 

- 05:03:12 | PowerPlatforms
  → feat: Update canvas app standards to discourage use of modifyButtonGalleryComponent and clarify required inputs for CanvasComponent instances 

---

### 2026-12-21

- 20:24:48 | PowerPlatforms
  → Refactor workflow JSON and XML files for PTA_HandlePaidTrack and PTA_HandlePnL_OnPaymentDetailCreated - Added missing newline at the end of JSON files for PTA_HandlePaidTrack and PTA_HandlePnL_OnPaymentDetailCreated. - Updated XML declaration in the corresponding data XML files to ensure proper encoding. - Modified default values for SharePoint list GUIDs in PTA_HandlePnL_OnPaymentDetailCreated workflow. - Enhanced the structure of the PTA_HandlePnL_OnPaymentDetailCreated workflow by adding metadata and conditions for better clarity and functionality. - Included templateName field in multiple workflow JSON files for consistency. - Updated environment variable definition for space_pta_list_workflow with a new default value. 

- 05:23:41 | PowerPlatforms
  → feat: Update PTA_DiscountApproval workflow to use manual trigger and enhance approval logic - Removed unnecessary connection references for Dataverse. - Introduced manual trigger with a new schema for approval results. - Simplified approval handling logic and added checks for workflow completion. - Enhanced email notifications with HTML formatting for better presentation. - Added error handling responses for failed workflows. feat: Add new PTA_Workflow_SyncToApproval workflow - Created a new workflow to sync approval status to Dataverse. - Implemented logic to check if the workflow should sync based on approval status. - Added error handling for failed sync operations. - Defined connection references for SharePoint and Dataverse. chore: Add XML metadata for PTA_Workflow_SyncToApproval workflow 

---

### 2026-12-20

- 19:48:01 | PowerPlatforms
  → Update Authority Space App components and workflows - Updated DocumentUri.msapp to reflect changes in the app. - Modified Customizations.xml to update OrganizationVersion and CRMServerServiceabilityVersion. - Changed Solution.xml to reflect new versioning and updated email address for the publisher. - Refactored ASA_GIVE_ACCESS_TO_APP workflow JSON to improve connection handling and parameter usage. - Updated workflow state and status codes in ASA_GIVE_ACCESS_TO_APP data XML. 

- 19:42:40 | PowerPlatforms
  → Add new environment variable definitions and values for various schemas - Created environment variable definitions and values for:   - space_list_TransportRecords   - space_list_ValueAttributeType   - space_list__MaintenanceAssignList   - space_list_so_siteConfigItemList   - space_pta_list_administrationProcessDB   - space_pta_list_workflow   - space_pta_site   - space_site_AssetInfomation   - space_site_AssetManagement   - space_site_MaintenanceRequest - Updated settings template with new environment variables and connection references. 

- 16:28:48 | PowerPlatforms
  → Enhance workflows with environment parameterization and improve email handling - Added new environment parameter (ENV) to multiple workflows for better environment management. - Updated email handling logic in workflows to dynamically assign requester and approver emails based on the environment. - Refactored discount approval workflows to ensure consistent handling of approval results and notifications. - Introduced new actions to retrieve contract, customer, and renting records in the contract approval workflow. - Improved attachment handling and notification messages in discount approval workflows. - Standardized input controls across forms to use classic controls for consistent behavior and styling. 

- 09:38:32 | PowerPlatforms
  → Add new workflow for generating payment preview report and update solution configuration - Added new RootComponent in Solution.xml for the payment preview report workflow. - Created PTA_Get_PreviewReport workflow JSON file to handle report generation logic. - Added corresponding XML data file for the new workflow. - Introduced UX guidance and patterns for Canvas App forms in SKILL.md. - Documented SharePoint list provisioning process in SKILL.md. - Included UX guidance for error messaging and navigation in SKILL.md. - Updated skills.template.json to include new sharepoint-list-provisioning skill. 

- 00:09:01 | PowerPlatforms
  → Add new workflows for payment tracking and PnL allocation - Created PTA_HandlePaidTrack workflow with associated JSON definition. - Added PTA_HandlePnL_OnPaymentDetailCreated workflow for handling payment detail creation. - Introduced environment variable definition for SharePoint list workflow. - Updated data-loading standards to improve bulk write practices in PowerApps. 

---

### 2026-12-19

- 14:31:09 | PowerPlatforms
  → Update workflows for maintenance, asset addition, email sending, and event writing - Modified state and status codes in MA-Daily_Remind_Maintance workflow to reflect new operational states. - Enhanced JSON schema formatting in MA-NewAssetAddingFlow for better readability and structure. - Improved variable initialization and JSON parsing in MA-SendMail workflow, ensuring consistent formatting and error handling. - Updated XML declaration in MA-SendMail and MA-WriteEvent workflows to ensure proper encoding. - Refined event writing logic in MA-WriteEvent workflow, including schema adjustments and improved error handling. 

- 14:28:50 | PowerPlatforms
  → fix: Update coauthoring guidelines and enhance standards for Canvas Apps 

- 11:27:00 | PowerPlatforms
  → feat: Add new workflow and environment variable definitions for Asset Management - Introduced a new workflow for writing events in Asset Management. - Added multiple environment variable definitions related to asset events, field definitions, license assignments, license records, mail templates, manager group members, manager groups, stock balance, template fields, templates, and value lists. - Established standards for canvas apps, forms, layouts, UI design, data loading, and Power Automate flows. - Implemented mandatory progress tracking and error learning protocols. - Created a task orchestration router to guide developers on required reading before task execution. 

- 00:27:01 | PowerPlatforms
  → Refactor UX guidance standards and introduce asset architecture documentation - Updated UX guidance standards to streamline descriptions and emphasize core invariants for user experience. - Added new asset architecture documentation outlining implementation guidelines for SharePoint lists, flows, and custom fields. - Created domain and capability reference for asset architecture detailing naming conventions, keys, enumerations, and event logging. - Introduced coauthoring and modern control patterns for Canvas Apps to enhance collaborative development practices. - Established procedures for building Canvas App forms using native controls and configuration JSON for custom fields. - Documented a comprehensive development workflow for MindX Asset, including step-by-step procedures and human gates for project management. - Added UX guidance skill documentation to ensure consistent user experience across screens and forms. 

---

### 2026-12-18

- 22:14:30 | PowerPlatforms
  → Update Asset Management solution with new environment variables and workflow adjustments - Updated Customizations.xml to include a new connection reference for asset approval. - Modified Solution.xml to reflect changes in organization serviceability version and added new root components and missing dependencies. - Adjusted workflow state and status codes for multiple workflows to ensure proper execution. - Removed unused properties from the New Asset Adding Flow workflow. - Added new environment variable definitions for Asset Intake and Asset Workflow Processing. - Updated default value for the Order Information environment variable definition. 

- 21:54:28 | PowerPlatforms
  → Add new skills for Power Apps and Power Automate - Introduced `mindx-canvas-responsive` skill for implementing responsive Canvas App layouts and component patterns. - Added `power-apps-canvas-mcp` skill for connecting and synchronizing Power Apps Canvas Apps and Component Libraries. - Created `power-apps-canvas-responsive` skill for building maintainable, responsive Power Apps Canvas screens and structured forms. - Implemented `power-automate-flow-engineering` skill for designing, managing, and debugging Microsoft Power Automate Cloud Flows. - Added reference document for delivery and architecture in Power Automate flow engineering. - Introduced `ui-text-labeling` skill for writing and reviewing user-facing text in Vietnamese for MindX Asset app. 

- 21:39:47 | PaymentTracking
  → Add new workflows and environment variable definitions for Payment Tracking System - Created workflow PTA_Get_CustomerDB with associated JSON and XML files. - Added workflow PTA_NewDiscountApprpove_Noti with JSON and XML definitions. - Introduced multiple environment variable definitions for various entities including:   - space_pta_list_App_Version   - space_pta_list_BookingTour   - space_pta_list_ContractDocuments   - space_pta_list_ContractTemplate   - space_pta_list_Contracts_Management   - space_pta_list_Coupon_DB   - space_pta_list_CurrencyDB   - space_pta_list_CustomerDB   - space_pta_list_Discount_Record   - space_pta_list_End_Drop_Record   - space_pta_list_Field_Db   - space_pta_list_KPI_SaleSpaceDB   - space_pta_list_KPI_Space_SPL   - space_pta_list_Payment_Record   - space_pta_list_Payment_Tracking   - space_pta_list_PnL_Records   - space_pta_list_Renting_Records   - space_pta_list_Space_Product_DB   - space_pta_list_Value_Contract_Tags   - space_pta_list_Value_Payment_Methods   - space_pta_list_Value_UTM   - space_pta_list_administrationProcessDB   - space_pta_list_invoiceRecords   - space_pta_list_paymentDetails   - space_pta_list_provincesDataset   - space_pta_list_representativeDB   - space_pta_site 

- 21:38:03 | PaymentTracking
  → first commit 

---

### 2026-12-17

- 22:21:35 | AssetManagement
  → Add new workflows and update existing ones for asset management - Created new workflow for Maintenance Assign Calendar (MA-MaintenanceAssignCalendar). - Updated New Asset Adding Flow (MA-NewAssetAddingFlow) to use parameters for SharePoint site and list IDs. - Introduced new workflow for Repair Request Created Mail (MA-RepairRequestCreatedMail) with detailed email actions. - Added XML data definitions for the new Repair Request workflow. - Updated Get Product Data workflow (MAGet_ProductData) to utilize parameters for SharePoint site and list IDs. - Added environment variable definitions for Item Group and Maintenance Assign List. - Updated Supplier environment variable to reference the correct site. 

- 18:37:15 | AssetManagement
  → Merge branch 'main' of https://github.com/nguyenhao15/AssetManagementPowerApps 

- 18:36:02 | AssetManagement
  → Enhance Canvas App UI standards and component specs with new guidelines for clickable gallery items and overlays; update .gitignore to exclude MindX Asset files. 

---

### 2026-12-16

- 05:58:28 | AssetManagement
  → Add new skills for managing Power Automate flows and debugging - Introduced `create-flow` skill for guided flow creation with validation and environment management. - Added `debug-flow` skill to assist users in diagnosing and troubleshooting failed flow runs. - Implemented `diagnose-flow` skill for deep autonomous diagnosis of specific failed flow runs. - Created `manage-flows` skill for comprehensive flow lifecycle management, including publishing, testing, and batch operations. - Established symlinks in `.claude/skills/` for all new skills to ensure standalone functionality. - Updated `CLAUDE.md` with asset management instructions and rules for Canvas Apps and Power Automate standards. 

- 05:54:58 | AssetManagement
  → Add new workflows and environment variable definitions for asset management - Created workflow for maintaining asset properties: [MA] - MaintainceUpdate_AssetProps - Created workflow for adding new assets: [MA] - NewAssetAddingFlow - Created workflow for retrieving product data: [MA] Get_ProductData - Added environment variable definitions for various asset-related lists including:   - list_AssetCate   - list_AssetItemRecords   - list_AttachmentLibrary   - list_AttributeList   - list_InventoryList   - list_ItemInfomation   - list_Orderinfomation   - list_ProductAttributes   - list_PurchasingList   - list_RepairationProblem   - list_RepairationRequest   - list_Supplier   - list_TransferRecords   - list_TransportRecords   - list_ValueAttributeType   - site_AssetInfomation   - site_AssetManagement   - site_MaintenanceRequest 

- 05:54:38 | AssetManagement
  → first commit 

- 05:52:44 | SiteOperation
  → first commit 

---

### 2026-12-14

- 20:38:42 | SiteOperation
  → Refactor SITEOPERTION solution and workflows - Updated Solution.xml to change the description of the solution and set shipping method codes. - Modified workflow state and status codes for SO - Assign Task Created, SO - Assign Task Completed, and SO - Daily Task Reminder. - Improved Vietnamese translations in the SO - Child - Send Shift Email workflow. - Removed obsolete environment variable definitions and values for space_VersionControlList, space_buList, space_configList, space_securityGroupList, and space_staffList. - Added new environment variable definition for space_list_so_siteConfigItemList. - Updated display names for environment variable definitions related to assignment lists. 

- 05:20:55 | PowerPlatformAuthority
  → Add missing dependencies and update JSON configuration - Updated the JSON configuration file for the Authority Space App to ensure proper formatting by adding a newline at the end of the file. - Modified the Solution.xml to include a new missing dependency for the environment variable "space_list_contact" required by the Authority Space App. - Noted a binary change in the DocumentUri.msapp file, indicating updates to the app's binary resources. 

---

### 2026-12-13

- 23:07:32 | PowerPlatformAuthority
  → Refactor workflows for improved error handling and email notifications - Updated APA_ASSIGN_TO_BU workflow to streamline business unit checks and email alerts for not found scenarios. - Enhanced APA_UPDATE_TICKET workflow with better handling of authority levels and security group assignments. - Introduced conditional checks for empty inputs and added metadata for tracking. - Improved email formatting and recipient handling for success and failure notifications. 

- 15:54:53 | SiteOperation
  → Add workflows for task assignment and daily reminders - Created SO-AssignTaskCreated workflow to handle task assignments, including email notifications to relevant staff. - Implemented SO-DailyTaskReminder workflow to send daily reminders for open tasks, including email notifications with task details. - Added environment variable definitions and values for business unit and assignment lists to support the workflows. - Included XML definitions for the new workflows and environment variables to ensure proper integration with SharePoint and Office 365 services. 

- 12:05:02 | SiteOperation
  → Update space_spaceoperationsystem_9c888_DocumentUri.msapp with new binary changes 

- 10:28:30 | SiteOperation
  → Refactor submission handling and update workflow responses - Updated .gitignore to allow canvas*-src directories. - Revised criteria evaluation architecture in documentation for clarity and added new submission rules. - Incremented app version in CanvasApp metadata. - Enhanced GetSubmissionAttachment workflow to handle file content more robustly. - Added new Respond_OK action in UploadSubmissionAttachment workflow to return detailed response after file upload. - Adjusted file creation parameters in UploadSubmissionAttachment workflow for improved functionality. 

- 09:05:57 | SiteOperation
  → feat: Update environment variables and workflows for shift management - Modified Solution.xml to set ShippingMethodCode to nil and added missing dependencies for new_ENV and space_configSite. - Enhanced SO-Child-SendShiftEmail workflow to include environment variable checks and conditional email sending based on environment. - Updated default value for environment variable space_shiftManagerPosition from X-001-04 to X-001-03. - Added new environment variable definition for space_so_developerMail with default value xspace@mindx.com.vn. 

---

### 2026-12-12

- 17:43:24 | SiteOperation
  → Refactor SO-UploadSubmissionAttachment workflow: - Reordered parameters for consistency. - Removed unnecessary runAfter properties from Compose actions. - Updated Upload_File_SP action to include host details. - Added Update_File_Metadata action to update file metadata after upload. - Enhanced response structure for both success and error cases. - Set templateName to null for clarity. 

- 17:14:09 | SiteOperation
  → feat: Update workflows and environment variable definitions - Added new workflow for getting submission attachments (SO-GetSubmissionAttachment). - Added new workflow for uploading submission attachments (SO-UploadSubmissionAttachment). - Updated existing workflows to improve date handling and metadata. - Added new environment variable definitions for criteria categories, tags, and subcategories. - Removed unnecessary missing dependencies in Solution.xml. - Updated metadata for actions in workflows to ensure proper operation tracking. 

- 10:03:19 | SiteOperation
  → Refactor workflows to enhance variable initialization and error handling - Updated variable initialization actions in SO-Child-CommitShifts to ensure proper execution order. - Improved error filtering and response handling in SO-Child-CommitShifts. - Adjusted required fields in SO-Child-GetStaff and SO-Child-UpdateRequests to streamline input validation. - Enhanced condition expressions in SO-Child-SendShiftEmail and SO-Child-UpdateRequests for better clarity and performance. - Added metadata to various actions across workflows for improved traceability. - Refined JSON body structures in SO-ShiftBatchCommit and SO-ShiftBatchPreview for consistency. - Updated response schemas in SO-ShiftBatchPreview and SO-SingleShiftNotification to include additional properties. 

---

### 2026-12-11

- 22:23:05 | SiteOperation
  → Update space_spaceoperationsystem_9c888_DocumentUri.msapp with new binary changes 

- 21:33:21 | SiteOperation
  → Add new workflows for shift management and notifications - Created SO - Shift Batch Preview workflow to handle batch preview operations. - Added SO - Shift Status Closing workflow for managing shift status updates. - Implemented SO - Single Shift Notification workflow for notifying staff about shift changes. - Removed obsolete environment variable definitions related to SharePoint sites and booking slots. - Cleaned up environment variable values for unused configurations. 

---

### 2026-12-10

- 22:10:54 | SiteOperation
  → Add missing dependencies for SPACE OPERATION SYSTEM in Solution.xml - Added missing dependencies for EnvironmentVariableDefinitions related to business units, staff, and room lists. - Updated the Solution.xml to ensure proper linkage for the space_spaceoperationsystem_9c888 component. 

- 22:09:07 | SiteOperation
  → Update shift management documentation and flows - Enhanced `canvas-app.md` to include new functionalities for shift registration and management, including the addition of `scrShiftOverview` and `scrShiftSchedule` screens. - Updated data model in `data-model.md` to reflect changes in `ShiftRequest` structure, including the introduction of `requestType` and modifications to `status`. - Revised flow documentation in `flows.md` to clarify the new batch scheduling process, including the separation of preview and commit phases in shift management. 

- 05:35:00 | SiteOperation
  → Add new environment variable definitions and values for WorkingBusiness, so_Attachments, so_ShiftRequest, so_WorkingShift, so_criteriaMaster, so_criteriaVersion, so_submissionDetails, and so_submissions 

---

### 2026-12-09

- 22:35:12 | SiteOperation
  → Add new skills for Power Apps and Power Automate; remove deprecated skills and add documentation - Introduced new skills for Power Apps Canvas MCP, Power Apps Canvas Responsive, and Power Automate Flow Engineering with detailed usage instructions. - Removed deprecated skills related to data source management, flow browsing, flow building, and canvas app configuration. - Added .gitignore file to exclude build artifacts, logs, and sensitive information. - Created CLAUDE.md for agent instructions and guidelines. - Added criteria evaluation architecture documentation detailing SharePoint list structures and JSON handling for the Site Operation module. 

- 21:39:42 | SiteOperation
  → Add new workflows and environment variable definitions for SharePoint integration - Created workflow SUT_GETAPPVERSION to retrieve application version from SharePoint. - Created workflow SUT_GETENVVALUEFROMPOWERAPP to fetch environment values from Power Apps. - Added environment variable definitions for SharePoint site URLs and related configurations. - Introduced new environment variable definitions for BookingSlots, BookingTickets, UsingLogs, and SecurityGroups. - Defined environment variables for version control and request configurations. - Established environment variable definitions for staff and operational sites. - Updated environment variable values to reflect the latest configurations. 

- 21:39:14 | SiteOperation
  → first commit 

- 20:56:11 | PowerPlatformAuthority
  → Remove obsolete files and update workflow states - Deleted background image and document URI files as they are no longer needed. - Removed the GET APP VERSION workflow and its associated data files. - Deleted the GET ENV VALUE FROM POWER APP workflow and its associated data files. - Removed several environment variable definitions and their values that are no longer in use. - Updated the Solution.xml to reflect the removal of components and added missing dependencies for the Authority Space App. - Changed the state and status codes for multiple workflows to reflect their new active states. 

---

### 2026-12-08

- 05:25:44 | BookingSystem
  → Add initial phase execution documents and standards for Canvas App development 

- 05:24:08 | BookingSystem
  → Add MindxBookingSystem solution and workflows - Created Solution.xml for MindxBookingSystem with necessary metadata and components. - Added User role with defined privileges for the MindxBookingSystem. - Implemented new workflows for booking requests, processing from client, and sending email notifications. - Defined environment variables for SharePoint site and booking tickets. - Established environment variable definitions for various components including business unit sites and room lists. 

---

### 2026-12-06

- 19:23:46 | PowerPlatformAuthority
  → feat: Update app version and tags in space_authorityspaceapp metadata; modify additional URIs and binary file 

- 19:10:53 | PowerPlatformAuthority
  → fix: Update workflow state and status codes for improved functionality 

- 18:43:40 | PowerPlatformAuthority
  → feat: Update AuthoritySpaceApp components and workflows - Updated JSON configuration for space_authorityspaceapp_7354b_AdditionalUris0_identity.json to include new LoadingModalComponent and Image22_8. - Modified workflows APA_ADD_TO_SECURITY_GROUP to integrate shared_office365users API for user search functionality. - Adjusted workflow APA_ADD_TO_SECURITY_GROUP state codes for better error handling. - Fixed boolean comparison in APA_UPDATE_TICKET workflow to use string "True" instead of boolean true for consistency. 

- 17:49:30 | PowerPlatformAuthority
  → Update Authority Space App workflows and metadata for improved functionality and versioning 

- 17:11:54 | PowerPlatformAuthority
  → Refactor workflows and update JSON configurations for improved user search functionality - Updated the JSON configuration for the AuthoritySpaceApp Canvas app to remove redundant entries and ensure proper formatting. - Modified the APA_ADDTONEWSTAFF workflow to enhance user search capabilities by integrating a new "Search_for_users" action and removing the deprecated "Get_user_profile" action. - Adjusted the ASA_GET_REGISTERY_ACCESS_APP workflow to swap connection references and streamline email retrieval processes. - Enhanced the ASA_GIVE_ACCESS_TO_APP workflow to utilize the new user search functionality, ensuring accurate group membership checks based on user email. 

- 16:25:58 | PowerPlatformAuthority
  → Update space_library_5d62d_DocumentUri.msapp with new binary changes 

- 08:08:53 | BookingSystem
  → first commit 

---

### 2026-12-05

- 20:44:46 | PowerPlatformAuthority
  → Add new workflows and update existing ones for Authority Space App - Introduced new connection references for content conversion and Microsoft Forms in Customizations.xml. - Added new workflows:   - ASA_AUTOINVITEUSERTOSG_ALL_USERGROUPWHENHASNEWREQU   - ASA_GET_REGISTERY_ACCESS_APP   - ASA_GIVE_ACCESS_TO_APP - Updated existing workflows to set StateCode to 0 and StatusCode to 1 for better workflow management. - Added new RootComponents in Solution.xml for the new workflows. - Updated GETAPPVERSION and GETENVVALUEFROMPOWERAPP workflows to reflect the new state and status codes. 

- 17:30:03 | PowerPlatformAuthority
  → Add new workflows and environment variable definitions for AuthoritySpaceApp - Created workflow for updating tickets: APA_UPDATE_TICKET. - Added workflow to get application version: GETAPPVERSION. - Introduced workflow to retrieve environment value from Power App: GETENVVALUEFROMPOWERAPP. - Defined environment variable for new environment: new_ENV. - Added environment variable definitions for various SharePoint lists including:   - space_VersionControlList   - space_buList   - space_businessUnitSite   - space_configList   - space_list_Department   - space_roomLists   - space_securityGroupList   - space_staffList   - space_staffSite   - space_version_AuthApp 

---

### 2026-11-29

- 13:04:49 | mindx
  → feat: Refactor form components to utilize FormProvider and useFormContext for improved state management 

- 10:45:37 | mindx
  → feat: Enhance booking space module with new features and improvements 

- 10:32:58 | mindx
  → feat: Implement booking space module with context and utility functions - Added constants for booking options including timeline hours, campus options, time range options, capacity filters, and space types. - Created dummy data for booking spaces with predefined availability and amenities. - Developed BookingWorkspaceContext to manage state and actions related to booking spaces. - Introduced utility functions for filtering booking spaces and reservations, computing metrics, and resolving attendee names. - Refactored BookingHomeScreen to utilize the new BookingWorkspace component structure. - Established types for booking spaces, reservations, and time slots using Zod for validation. - Updated routing to lazy load the BookingHomeScreen component. - Enhanced shared components to include metric cards for displaying booking metrics. 

- 09:45:21 | mindx
  → feat: add booking space components including header, card stats, filter, and overview 

---

### 2026-11-28

- 20:28:36 | mindx
  → feat: add booking space module with routing and home screen component 

---

### 2026-11-25

- 20:42:17 | mindx
  → feat: add facility maintenance module with routing and home screen component 

---

### 2026-11-24

- 17:49:51 | mindx
  → feat: update API versioning for facility maintenance endpoints and add new API constants 

- 05:36:27 | PersonalTracking
  → feat: enhance updateTransfer to use SQL expressions for ownerId and handle missing transfers 

- 05:31:44 | PersonalTracking
  → fix: include id in update payloads for various services to ensure correct record updates 

- 05:03:33 | PersonalTracking
  → feat: implement Trash functionality with TrashScreen, TrashItemCard, and trashService 

---

### 2026-11-23

- 22:20:25 | PersonalTracking
  → test: update HabitLogRequest constructor calls in HabitLogServiceImplTest 

- 22:10:55 | PersonalTracking
  → feat: implement sync actions and handle deleted records migration 

---

### 2026-11-22

- 18:56:56 | mindx
  → feat: implement soft delete functionality for facility maintenance categories and requests 

- 18:19:02 | mindx
  → feat: introduce facility maintenance category and subcategory controllers - Add FacilityMaintenanceCategoryController with endpoints to create, retrieve, list, and update categories - Add FacilityMaintenanceSubCategoryController with endpoints to create, retrieve, list, and update subcategories 

- 14:48:09 | mindx
  → feat: implement facility maintenance request queries and introduce query utils - Implement retrieval, pagination, update, and deletion methods in FacilityMaintenanceRequestServiceImpl and interface - Introduce FacilityMaintenanceQueryUtils for building maintenance request specifications - Extend FacilityMaintenanceRequestRepository with JpaSpecificationExecutor - Rename BASEMENT to BRANCH in ScopeView and StaticSpecs - Simplify filter handling in DynamicSpecificationBuilder 

- 10:08:44 | mindx
  → feat: implement facility maintenance services and update mappers and repositories - Implement FacilityMaintenanceCategoryService, FacilityMaintenanceSubCategoryService, and FacilityMaintenanceRequestService with implementations - Rename FacilityMaintenanceSubCategory to FacilityMaintenanceSubCategoryRepository and add active query methods - Add findByActiveTrue method to FacilityMaintenanceCategoryRepository - Update FacilityMaintenanceRequestMapper and FacilityMaintenanceSubCategoryMapper to accept request DTOs - Add nested category and subcategory objects to FacilityMaintenanceInfoDto 

- 08:25:37 | mindx
  → feat: introduce facility maintenance mappers and update entity indexes - Add FacilityMaintenanceCategoryMapper, FacilityMaintenanceSubCategoryMapper, and FacilityMaintenanceRequestMapper - Introduce FacilityMaintenanceSubCategoryNestObject DTO - Change openingDate type to LocalDate in BusinessUnitRequest - Update index definitions in RoomUnitEntity and FacilityMaintenanceRequestsEntity 

---

### 2026-11-21

- 17:58:38 | mindx
  → feat: introduce DTOs for facility maintenance requests and categories - Add request, info, and nested object DTOs for facility maintenance categories and subcategories - Introduce FacilityMaintenanceRequest and FacilityMaintenanceInfoDto - Remove reWork field from FacilityMaintenanceRequestsEntity 

- 17:15:49 | mindx
  → feat: introduce RoomUnitController and implement facility maintenance categories - Introduce RoomUnitController with endpoints to create and retrieve room units - Add endpoints to BusinessUnitController for code lookup, listing, pagination, and deletion - Add FacilityMaintenanceCategoryEntity, FacilityMaintenanceSubCategoryEntity, and their repositories - Update FacilityMaintenanceRequestsEntity with relationships to business unit, category, and subcategory entities - Add FacilityMaintenanceRequestRepository 

- 16:52:22 | mindx
  → feat: implement room unit management and introduce BusinessUnitController - Add BusinessUnitController with endpoints to create, update, and retrieve business units - Implement RoomUnitService, RoomUnitServiceImpl, and RoomUnitRepository for room unit CRUD operations - Update RoomUnitEntity to reference BusinessUnitEntity by ID and add indexes for room unit name and type - Extend RoomUnitMapper with entity-to-DTO and update mappings - Update room unit DTOs with validation constraints, enum types, and field adjustments - Remove obsolete BusinessUnitLookupService 

- 15:21:12 | mindx
  → feat: link room units to business units and introduce RoomUnitMapper - Associate RoomUnitEntity with BusinessUnitEntity via business technical code and remove redundant buId from BaseAuditExtendAndBusinessCodeModel - Update RoomUnitInfoDto and RoomUnitNestObject to include nested business unit data - Add RoomUnitMapper for request and entity mapping - Update BusinessUnitService to retrieve BusinessUnitNestObject by business code instead of ID 

- 14:35:18 | mindx
  → feat: enhance maintenance item management; add new endpoints for retrieving and updating maintenance items, and implement delete functionality 

---

### 2026-11-17

- 06:21:02 | mindx
  → feat: implement maintenance item management; add CRUD operations, update DTOs, and enhance frontend forms 

---

### 2026-11-11

- 21:12:12 | PersonalTracking
  → feat: add debt cancellation handling and update debt UI labels 

---

### 2026-11-10

- 05:29:00 | PersonalTracking
  → refactor: calculate daily average expense based on calendar days and update query dependencies 

---

### 2026-11-09

- 21:23:49 | PersonalTracking
  → feat: add navigation and update title in TotalEstimateExpense component 

- 21:22:24 | PersonalTracking
  → feat: add expense estimate screen and enhance estimate item card component 

- 20:46:00 | PersonalTracking
  → feat: add TotalEstimateExpense component and update expense estimation utility 

- 20:23:45 | PersonalTracking
  → refactor: extract expense estimation logic into a custom hook and update overview date ranges 

- 05:19:40 | PersonalTracking
  → refactor: update transaction UI components and remove unused card view 

---

### 2026-11-08

- 12:39:50 | PersonalTracking
  → fix: filter out deleted transactions in expense query 

- 12:12:22 | PersonalTracking
  → refactor: improve expense suggestion evaluation and date calculation logic 

---

### 2026-11-07

- 21:01:34 | PersonalTracking
  → refactor: improve mobile layout and input components 

- 19:59:44 | PersonalTracking
  → refactor: improve transaction handling and balance updates in debt and transfer services 

- 19:52:09 | PersonalTracking
  → refactor: use SQL template literals for atomic balance updates and pass transaction contexts in services 

- 17:34:53 | PersonalTracking
  → refactor: remove unused tabs configuration from transaction screen 

- 17:32:21 | PersonalTracking
  → refactor: adjust padding and layout in transaction screens 

- 17:29:28 | PersonalTracking
  → refactor: clean up console logs and improve error handling across modules 

- 17:26:12 | PersonalTracking
  → fix: add flex-1 to title and use nullish coalescing for value in StatCard 

- 17:22:59 | PersonalTracking
  → refactor: update UI components and improve layout styling across mobile screens 

- 17:03:57 | PersonalTracking
  → refactor: refactor expense suggestion logic and improve error handling in transaction forms 

- 16:58:58 | PersonalTracking
  → feat: add expense suggestion screen and stat card components 

- 16:15:02 | PersonalTracking
  → fix: prevent multiple navigation clicks on subscription card and improve list tap handling 

- 16:08:43 | PersonalTracking
  → refactor: update subscription components and add filter bar and overview actions 

- 15:31:40 | PersonalTracking
  → feat: enhance subscription management with frequency picker and category handling - Added SubscriptionFrequencyPicker component for selecting subscription frequencies. - Updated CreateSubscription and UpdateCategoryForm to handle subscription data. - Enhanced category services to support subscription creation and updates. - Introduced SubscriptionTypeSelector for better subscription configuration. - Improved UI components for subscription cards and lists, including delete functionality. - Refactored form elements for subscriptions to streamline user input. - Added utility functions for subscription frequency management. - Updated schemas to include subscription-related fields and validation. 

- 14:38:47 | PersonalTracking
  → feat(subscription): add subscription management features - Added subscription creation and overview components. - Implemented hooks for managing subscriptions (create, read, update, delete). - Integrated subscription services with the database. - Updated schemas to include description for subscriptions. - Enhanced UI with subscription lists and forms. - Refactored existing code to accommodate new subscription module. 

- 14:02:53 | PersonalTracking
  → feat: implement expense handling features including fill info retrieval and transaction creation 

- 11:45:10 | PersonalTracking
  → feat: add FrenquencyTransactionList component and integrate into overview 

---

### 2026-11-06

- 05:34:39 | PersonalTracking
  → feat: enhance StatCard component with loading state handling 

---

### 2026-11-05

- 22:11:03 | PersonalTracking
  → feat: integrate CurrentTransactionList component; enhance overview and transaction handling 

- 21:21:03 | PersonalTracking
  → feat: add WalletOverviewList and CurrentTransactionList components; enhance WalletHomeScreen and TransactionList functionality 

- 21:01:15 | PersonalTracking
  → feat: update various components for improved layout and functionality 

- 20:07:21 | PersonalTracking
  → Implement code changes to enhance functionality and improve performance 

- 19:58:59 | PersonalTracking
  → feat: update HabitLog service and controller to return generated logs 

- 19:48:04 | LocalFirstApp
  → feat(wallet): enhance UpdateForm with logging and update layout padding 

- 05:00:28 | LocalFirstApp
  → feat(expense): add DailyStatCard and ExpenseStatCard components, update OverView to include daily expense stats 

---

### 2026-11-04

- 20:57:46 | LocalFirstApp
  → feat(habit): enhance HabitListToday with header component and completion tracking feat(overview): refactor OverView to use FlatList for sections and integrate HabitListToday 

---

### 2026-11-02

- 05:19:17 | LocalFirstApp
  → feat(expense): add getEveryDayExpenses service and hook for daily expense tracking 

---

### 2026-11-01

- 22:22:04 | LocalFirstApp
  → chore: remove dependencies from package.json 

- 08:47:09 | LocalFirstApp
  → feat: refactor HomeScreen and UserProfile components, add HabitListToday and OverView, and update SubscriptionList styles 

---

### 2026-10-31

- 14:47:00 | LocalFirstApp
  → feat(subscription): add new subscription features and components - Added new subscription migration for "steep bulldozer". - Removed old SubscriptionCard and SubscriptionList components. - Introduced new PreviewSubscriptions component to display current month subscriptions. - Created SubscriptionCard and SubscriptionList components for rendering subscription details. - Enhanced subscription hooks with CRUD operations for subscriptions. - Updated HomeScreen to utilize the new PreviewSubscriptions component. - Modified subscription schema to ensure categoryId is not null. - Updated subscription types to include category information. 

- 13:43:03 | LocalFirstApp
  → feat: implement subscription management with create, read, and update functionalities 

---

### 2026-10-28

- 22:29:32 | LocalFirstApp
  → feat: add app.json configuration and update package dependencies for Expo and React 

- 20:50:01 | LocalFirstApp
  → feat: enhance investment and saving forms with improved state management and error handling 

- 20:49:57 | LocalFirstApp
  → feat: enhance investment and saving forms with improved state management and error handling 

---

### 2026-10-26

- 21:18:41 | LocalFirstApp
  → feat: add NumberInputControlForm and integrate it into SavingFormElements 

---

### 2026-10-25

- 21:48:07 | LocalFirstApp
  → refactor: update saving form inputs, date pickers, category card details, and eas config 

- 16:23:48 | LocalFirstApp
  → fix(ios): enable UIScene lifecycle support for iOS 27 SDK 

- 15:25:30 | LocalFirstApp
  → fix: update SQLite migration script for table schema adjustments and foreign key ordering 

- 13:12:05 | LocalFirstApp
  → feat: add update asset transaction screen and refactor asset transaction service logic 

- 11:04:42 | LocalFirstApp
  → feat: add UpdateTransactionScreen and wire up transaction navigation and form updates 

- 10:34:14 | LocalFirstApp
  → feat: add update screen and form components for saving assets 

- 09:16:24 | LocalFirstApp
  → feat: add support for editing investments and assets with new screens and hooks 

---

### 2026-10-24

- 22:05:05 | LocalFirstApp
  → feat: add update asset screen and update transaction form submission UI 

- 21:04:41 | LocalFirstApp
  → refactor: remove local storage security badges and update privacy text in asset screens and forms 

- 21:03:24 | LocalFirstApp
  → refactor: relocate AssetHomeScreen and update styling and footer text 

- 20:55:23 | LocalFirstApp
  → refactor: refactor habit form values handling and update mobile UI styling and database schema 

- 18:15:22 | LocalFirstApp
  → feat: add asset management screens and navigation layout for mobile module 

- 15:31:13 | LocalFirstApp
  → feat: expand asset module with comprehensive transaction services and accounting engines 

- 10:18:35 | LocalFirstApp
  → feat: add investment and asset transaction services with schema updates 

- 09:08:45 | LocalFirstApp
  → feat: add description field to assets and integrate with investment creation service 

- 08:57:27 | LocalFirstApp
  → feat: implement asset module with navigation, services, hooks, and UI views 

---

### 2026-10-22

- 21:28:17 | PersonalTracking
  → feat: Add investmnet mapper 

- 21:05:23 | LocalFirstApp
  → feat: add database schemas and types for asset management module 

- 05:28:52 | PersonalTracking
  → feat: update investment service and repository to support new investment management features 

---

### 2026-10-21

- 21:36:47 | PersonalTracking
  → feat: enhance asset and investment management with new DTOs, mappers, and services 

---

### 2026-10-20

- 05:15:47 | PersonalTracking
  → refactor: restructure asset, investment, and savings entities while removing funding entity 

---

### 2026-10-19

- 21:30:09 | PersonalTracking
  → feat: add core domain entities and repositories for asset management module 

---

### 2026-10-18

- 21:25:04 | LocalFirstApp
  → feat(category): add type prop to CategoryIcon and update usage in TransactionItemRows feat(sync): implement buildConflictUpdateColumns utility for sync conflict resolution fix(expense): adjust placeholder text in ExpenseFormElements fix(UpdateExpenseForm): add console log for item details during form update 

- 14:34:48 | PersonalTracking
  → debug: Add iconName in payload 

- 14:10:04 | LocalFirstApp
  → feat(category): update category handling to include iconName and improve UI interactions 

- 09:25:44 | LocalFirstApp
  → feat(expense): add delete transaction functionality and update button component 

- 05:21:00 | LocalFirstApp
  → fix(expense): correct enum value from 'NOT_NECESSARY' to 'NO_NECESSARY' 

- 05:16:12 | PersonalTracking
  → refactor: use getAllActiveHabits in HabitLogServiceImpl to generate daily logs for all active habits 

---

### 2026-10-17

- 22:48:00 | LocalFirstApp
  → fix(expense): correct enum value for transaction type feat(sync): add logging for unsynced data in push service 

- 21:08:00 | LocalFirstApp
  → feat(sync): enhance sync error handling and success notifications 

- 19:27:09 | LocalFirstApp
  → feat(habit): implement habit rescheduling functionality and UI updates 

- 14:11:16 | LocalFirstApp
  → feat(habit): implement CreateHabitForm and UpdateHabitForm components with form handling and validation; enhance UpdateCreateHabitScreen for habit updates 

- 12:04:03 | LocalFirstApp
  → feat(sync): enhance auto-sync functionality with improved connection handling and trigger conditions 

- 11:14:22 | LocalFirstApp
  → feat(formatting): integrate formatPrice utility for consistent currency formatting across transaction and wallet components 

- 10:54:17 | LocalFirstApp
  → feat(debt): add DebtFilterInput component and integrate filtering functionality; update debt services and schema for status filtering 

- 08:58:14 | LocalFirstApp
  → feat(eslint): enhance import restrictions and add module-specific rules for relative paths 

- 08:02:03 | LocalFirstApp
  → feat(sync): implement auto-sync functionality and add sync engine; enhance habit and expense services with sync triggers 

- 06:26:12 | PersonalTracking
  → Debug: Add @Valid to syncservices controller 

- 05:44:01 | LocalFirstApp
  → feat(date): refactor formatDate function and add toLocalDateString utility; update logDate format in HabitLogPush interface 

---

### 2026-10-16

- 22:14:15 | LocalFirstApp
  → feat(database): create new habits table and migrate existing data, update journal and migrations for new schema 

- 21:31:16 | LocalFirstApp
  → feat(expense): add unsynced debts and transactions retrieval, enhance habit and transfer services with unsynced data methods 

- 05:26:21 | PersonalTracking
  → debug: Fix the way to create new habit log 

- 05:24:49 | LocalFirstApp
  → feat(sync): enhance sync functionality with full reload option and UI updates in SyncCard 

- 04:34:15 | PersonalTracking
  → feat(sync): remove habit and habit log limits in SyncServiceImpl and add auditDto to HabitInfoRecord and HabitLogInfoRecord 

---

### 2026-10-15

- 22:33:10 | LocalFirstApp
  → feat(sync): integrate wallet syncing into syncService and update SyncCard component 

- 22:26:20 | PersonalTracking
  → feat(sync): remove habit and habit log limits in SyncServiceImpl and add auditDto to HabitInfoRecord and HabitLogInfoRecord 

- 22:14:07 | PersonalTracking
  → feat(sync): remove habit and habit log limits in SyncServiceImpl and add auditDto to HabitInfoRecord and HabitLogInfoRecord 

- 21:58:33 | LocalFirstApp
  → feat(chart): add BarChart and CompletedCard components; integrate them into HabitDetailScreen for visual progress representation 

- 21:21:26 | LocalFirstApp
  → feat: Refactor habit management screens and components - Implemented HabitDetailScreen to display detailed information about a habit. - Updated HabitHomeScreen to utilize HabitLogList for better organization of habit logs. - Added FrenquencyCard component to show habit frequency details. - Enhanced HabitCardInfomation to include habit details and frequency. - Introduced new hooks for fetching habits and habit logs by ID. - Updated habit log service to filter logs by date range. - Added utility functions for habit type and frequency label retrieval. - Removed unused DurationFilter component from shared components. - Improved navigation and data handling across habit-related screens. 

- 20:14:23 | LocalFirstApp
  → feat(habit): enhance habit management with new components and hooks; implement habit overview and list features, improve date handling in queries, and refactor existing components for better UI and functionality 

- 05:34:52 | PersonalTracking
  → feat(sync): remove habit and habit log limits in SyncServiceImpl and add auditDto to HabitInfoRecord and HabitLogInfoRecord 

---

### 2026-10-14

- 22:17:42 | LocalFirstApp
  → feat(habit): add CompletedCard component and update HabitList to support ListHeaderComponent 

- 21:40:03 | LocalFirstApp
  → feat(habit): implement habit management components and services, including HabitCheckboxButton, HabitIconBadge, HabitList, and HabitLogCard 

- 19:53:16 | LocalFirstApp
  → feat(habit): add habit syncing functionality and new habit screens - Added new migration for fluffy captain america habit. - Updated journal to include new habit version. - Refactored habit layout to use HabitHomeScreen component. - Created HabitHomeScreen component to display habit information. - Implemented syncing for habits and habit logs in syncServices. - Updated types for Habit and HabitLog to include new fields. - Modified database schema to reflect changes in habit structure. 

- 04:56:16 | LocalFirstApp
  → feat(sync): update sync services to include habits and habit logs, and modify transaction push type 

---

### 2026-10-13

- 22:04:06 | PersonalTracking
  → feat(sync): comment out unused fields and methods in SyncRequestDto and SyncServiceImpl 

- 21:50:46 | LocalFirstApp
  → feat(sync): enhance pushData to include categories and wallets in sync 

- 21:06:51 | LocalFirstApp
  → feat(sync): refactor services to use consolidated service methods and enhance push functionality 

- 20:30:30 | LocalFirstApp
  → feat(sync): refactor sync services and add new types for habit management feat(uuid): replace UUID generation with uuidv7 library refactor(weather): remove debug log from HourlyForecastList component 

- 20:28:05 | PersonalTracking
  → feat(habit): update habit entity to use Boolean for isActive and adjust related services 

- 19:59:48 | PersonalTracking
  → feat(database): migrate ID fields from Long to UUID across multiple entities and DTOs 

- 18:16:29 | PersonalTracking
  → feat(sync): comment out habit and habit log synchronization in SyncServiceImpl 

- 18:04:59 | LocalFirstApp
  → feat(sync): add types for server data models and remove unused interfaces 

---

### 2026-10-12

- 22:34:19 | LocalFirstApp
  → Refactor code structure for improved readability and maintainability 

- 22:28:43 | LocalFirstApp
  → feat(config): update app.json to include infoPlist for encryption and add eas.json for build configuration 

- 22:14:58 | LocalFirstApp
  → feat(auth): refactor authentication context and hooks; update login form with branding image 

- 21:34:58 | LocalFirstApp
  → feat(database): add habits and habit_logs tables with necessary fields and constraints; update migration and journal files 

- 21:10:00 | LocalFirstApp
  → feat(habit): add habit and habit log schemas with validation and transformation functions 

- 20:46:27 | LocalFirstApp
  → feat(env): update .gitignore to include local env files and remove deprecated .env file feat(transfer): enhance transfer service to include ownerId, deletedAt, and userId in transfer details 

- 20:41:01 | PersonalTracking
  → feat(sync): enhance synchronization with new SyncResponseDto and support for habits and habit logs 

---

### 2026-10-11

- 22:04:17 | LocalFirstApp
  → feat: update backend API URL, enhance TransferList component with item separator, and improve error handling in useWeather hook 

- 21:30:53 | PersonalTracking
  → feat(audit): add auditDto to various mappers and entities for enhanced tracking 

- 21:29:13 | LocalFirstApp
  → feat(sync): enhance sync service with detailed debt and transaction handling, remove debug logs 

- 20:37:16 | PersonalTracking
  → feat(sync): implement unsynced data retrieval for debts, transactions, and categories with lastSyncTime parameter 

- 19:55:57 | PersonalTracking
  → feat(sync): enhance synchronization process with lastSyncTime parameter and add support for unsynced debts, transfers, and transactions 

- 15:45:52 | LocalFirstApp
  → feat(debt): enhance debt transaction forms and handling with new features and improvements 

- 11:26:53 | LocalFirstApp
  → feat(debt): add create and update debt transaction functionality - Introduced CreateDebtTransaction and UpdateDebtTransaction forms for managing debt transactions. - Implemented CreateDebtTransactionScreen to handle both creation and updating of transactions based on the presence of an ID. - Added DebtOptionsForm for selecting debts and WalletFormOptions for selecting wallets within the transaction forms. - Enhanced debt transaction services to support updating transactions, including wallet balance adjustments. - Updated schemas to include description fields and removed unnecessary fields from base columns. - Refactored DebtTransactionCard and DebtTransactionList components to accommodate new data structures. - Added new hooks for managing debt transactions and fetching debt details. - Updated journal and migrations to include new transaction types. 

- 10:08:18 | LocalFirstApp
  → feat(debt): add DebtTransactionCard and DebtTransactionList components, enhance debt transaction handling 

- 10:01:04 | LocalFirstApp
  → feat(debt): enhance debt management features with detailed views and improved forms 

- 08:51:10 | LocalFirstApp
  → feat(debt): implement debt creation and update forms, enhance debt management features 

- 07:41:05 | LocalFirstApp
  → feat(debt): add new debt entry and refactor debt services - Added a new debt entry for "gifted_scorpion" in the journal. - Updated migrations to include the new debt SQL file. - Refactored debt-related hooks to utilize a consolidated debt service. - Enhanced error handling in the create debt hook. - Improved debt transaction service to follow the new service structure. - Updated transaction services to handle income and expense logic more accurately. - Adjusted transaction schema to ensure proper data handling and defaults. 

---

### 2026-10-10

- 23:34:10 | LocalFirstApp
  → feat(debt): implement debt creation and transaction services, enhance debt schema 

- 23:00:39 | LocalFirstApp
  → feat(sync): implement local-first sync engine and state management architecture 

- 23:00:23 | PersonalTracking
  → feat(sync): implement synchronization features with new SyncController and SyncService, add unsynced data retrieval methods 

- 21:59:53 | LocalFirstApp
  → feat(category): enhance CategoryItemCard and CategoryList rendering logic 

- 21:21:27 | LocalFirstApp
  → feat: add new migration and update category selection UI - Added migration for "cuddly_old_lace" and updated journal with new entry. - Refactored CategoryNewFormOptions to use BottomSheetModalContainer for improved UI. - Updated CategoryList to utilize BottomSheetSectionList for better performance and layout. - Enhanced BottomSheetSelect styling for better user experience. - Created BottomSheetModalContainer for consistent modal behavior across the app. - Updated syncServices to handle new wallet data during synchronization. 

- 17:26:54 | LocalFirstApp
  → feat: add user and category schemas, implement sync service for data pulling - Introduced a new snapshot JSON file (0007_snapshot.json) defining the database schema for users, categories, debts, transactions, and wallets. - Updated the migration journal to include the new migration (0007_crazy_the_hood). - Added a sync service to handle initial data pulling from the server, including transactions, categories, and wallets. - Modified the UserProfile component to trigger data synchronization on press. - Enhanced the categories schema to use integer types for boolean fields. - Added logging for debugging purposes in category hooks and lists. 

- 15:50:22 | LocalFirstApp
  → feat(migrations): add new wallet schema migration and update related files - Created a new SQL migration file `0006_illegal_frog_thor.sql` to introduce a new wallet schema. - Updated the migration journal to include the new migration. - Modified `migrations.js` to import and register the new migration. - Refactored `UserProfile.tsx` to remove unused imports and clean up code. - Updated `transactions.ts` schema to change `excludedFromReports` and `inCome` fields to boolean types. - Adjusted `wallet.ts` schema to set default values for `walletType` and added a new `priority` field. - Enhanced `walletSchema.ts` to include additional wallet types and updated wallet type options for UI. 

- 14:34:56 | LocalFirstApp
  → feat(auth): refactor authentication flow and enhance user profile handling 

- 12:21:47 | LocalFirstApp
  → feat(auth): enhance login functionality with user profile upsert and refactor LoginForm 

- 11:55:59 | LocalFirstApp
  → feat(auth): implement login and logout functionality with user schema validation - Added login and logout actions in authAction.ts. - Created authApi for handling API requests related to authentication. - Developed LoginForm component for user login with validation using zod. - Introduced useAuthentication hook for managing login state and errors. - Updated useAuth hook to handle login and logout actions. - Created LoginScreen component to render the login form. - Added user schema and login schema in userSchema.ts for validation. - Updated shared module exports to include new auth schemas. - Added migration for new database entries related to authentication. 

- 11:29:16 | LocalFirstApp
  → feat(auth): implement authentication context and hooks; add auth store and user schemas 

- 10:21:03 | LocalFirstApp
  → feat(transfer): add delete transfer functionality and enhance transfer forms; refactor related components and hooks 

- 09:55:48 | LocalFirstApp
  → feat(transfer): implement update transfer functionality with new forms and screens; refactor transfer components and services 

- 07:24:02 | LocalFirstApp
  → feat(transfer): enhance transfer overview with filtering and new components; refactor transfer services and schemas 

---

### 2026-10-09

- 22:22:41 | LocalFirstApp
  → refactor: clean up code formatting and remove unnecessary newlines in transaction and transfer services 

- 22:17:44 | LocalFirstApp
  → feat: implement category creation and update forms; refactor category management screens and hooks 

- 21:46:49 | LocalFirstApp
  → feat: update mobile component conventions and engineering standards; refactor screens to use FlatList/SectionList for data rendering 

- 04:48:36 | LocalFirstApp
  → feat(date-picker): enhance modal toggle logic and add disabled state to button 

---

### 2026-10-08

- 22:02:40 | LocalFirstApp
  → feat(date-filter): add DateFilter and DurationFilter components for improved date selection 

- 20:20:49 | LocalFirstApp
  → feat(transaction): implement filter functionality for transactions and update related components 

- 05:20:13 | LocalFirstApp
  → feat(category): refactor CategoryList and CategoryNewFormOptions to improve category creation handling and UI structure 

- 05:17:30 | LocalFirstApp
  → fix(transaction): correct income handling by updating income checks to string comparison 

---

### 2026-10-07

- 22:00:42 | LocalFirstApp
  → feat(wallet): add BalanceCard component and implement wallet balance calculation logic 

- 21:26:31 | LocalFirstApp
  → feat(transaction): add update transaction functionality, including new forms and hooks for transaction management 

- 20:39:30 | LocalFirstApp
  → feat(wallet): implement wallet creation and update functionality, refactor wallet components and services for improved structure 

- 20:04:39 | LocalFirstApp
  → feat(wallet): implement wallet detail and home screens, add wallet list and detail components, enhance wallet data handling 

- 19:24:24 | LocalFirstApp
  → feat(transaction): enhance transaction home screen with wallet filtering and privacy settings, refactor transaction list for improved data handling 

- 19:01:45 | LocalFirstApp
  → feat(transaction): enhance transaction handling with category and wallet references, improve privacy formatting, and refactor components for better structure 

- 05:25:56 | LocalFirstApp
  → feat(transfer): add transfer date and fee handling, update TransferElementForm and CreateTransferForm components 

---

### 2026-10-06

- 21:26:34 | LocalFirstApp
  → feat(transfer): implement TransferElementForm with amount, source, destination wallets, and description inputs 

- 21:15:51 | LocalFirstApp
  → feat(expense): add category management features - Implemented CreateNewCategoryScreen for adding new categories. - Added CategoryList component to display categories in a structured format. - Created category services for handling category creation and retrieval. - Removed unused useTransactions hook and related code. - Updated expense module index to include new category screens and components. - Refactored transaction-related components and services to improve organization. - Introduced transfer management components and services for handling transfers. - Added wallet management features including creation and updating of wallets. 

- 20:49:04 | LocalFirstApp
  → feat(debt): add debt and debt transaction schemas, services, and database migrations 

- 20:16:08 | LocalFirstApp
  → feat(expense): enhance ExpenseFormElements and related components with income handling and category filtering 

- 05:25:19 | LocalFirstApp
  → Feat: - Update new column icon for category - Add Cateogry Icon component - Enahance error state 

---

### 2026-10-05

- 22:25:28 | LocalFirstApp
  → feat(database): add wallets table and update transactions schema feat(expense): enhance category and expense forms with additional fields and validation fix(expense): correct category form options import and improve error handling refactor(expense): streamline expense form components and improve code readability fix: remove unused transactionName field from transactions schema 

- 21:24:41 | LocalFirstApp
  → feat: refactor expense module and add category creation functionality - Remove createWallet screen and related components. - Introduce CategoryFormElements for category creation. - Update CategoryFormOptions to navigate to the new CreateNewCategoryScreen. - Add CreateNewCategoryScreen for handling category creation with form validation. - Enhance categoryServices to include createCategory and updateCategory functions. - Implement updateWalletBalance function in walletService for wallet balance updates. - Introduce categoryIcons and habitIcons constants for icon selection. - Update IconSelector component to support dynamic icon lists. - Modify category schema to include iconName and inCome fields. - Update shared index to export new components and constants. 

---

### 2026-10-04

- 21:43:50 | LocalFirstApp
  → feat(scripts): add premobile script to run database generation 

- 21:40:21 | LocalFirstApp
  → feat(database): add initial database schema and migration setup - Implemented SQL schema for categories, transactions, and wallets in 0000_tidy_namorita.sql. - Created a snapshot file for the database schema in meta/0000_snapshot.json. - Added a journal file for migration tracking in meta/_journal.json. - Configured migrations in migrations.js to utilize the new SQL schema. - Updated metro.config.js to support .sql file imports. - Enhanced _layout.tsx to include migration handling during app startup. - Expanded WalletFormElements and CreateNewWalletScreen to support new wallet properties. - Updated CreateNewExpenseScreen to reset form after submission. - Improved SelectOptionsForm and TextInputComponent for better user experience. - Added eslint rules to enforce strict import boundaries and prevent deep imports. - Included babel-plugin-inline-import as a dev dependency for SQL file imports. - Created drizzle.config.ts for database migration generation. 

- 19:34:52 | LocalFirstApp
  → feat: add headerChildren to BottomSheetSelect and update wallet form components 

- 19:08:29 | LocalFirstApp
  → feat: add wallet form options and bottom sheet modal for date picker component 

- 16:14:37 | LocalFirstApp
  → feat: add chip select form components and update expense form elements 

- 15:12:31 | LocalFirstApp
  → refactor: restructure mobile UI components and add formatting utilities 

- 10:29:23 | LocalFirstApp
  → feat: implement transaction management screens and components, including wallet creation and transaction listing 

- 09:23:24 | LocalFirstApp
  → feat: implement calculator functionality with custom keypad and quick amount suggestions 

- 06:31:16 | LocalFirstApp
  → feat: enhance transaction and wallet services with create, update, and soft delete functionalities 

- 05:45:02 | LocalFirstApp
  → feat: implement expense tracking schemas and validation with Zod 

---

### 2026-10-03

- 22:39:53 | LocalFirstApp
  → feat: restructure and enhance local-first architecture documentation - Removed outdated RelationDatabase, Schema, and Writers documentation. - Added new guidelines for Local-First architecture and data standards. - Introduced Monorepo architecture constraints and import boundaries. - Created detailed implementation guide for Local-First feature modules. - Established a comprehensive workflow for managing the monorepo structure and dependencies. - Updated global CSS variables to use lowercase hex values for consistency. - Enhanced ESLint configuration to recognize module paths. - Simplified linting command in package.json for better usability. 

- 22:20:09 | LocalFirstApp
  → chore: remove unused ESLint config, update TypeScript and Node.js types in package.json, and adjust module paths in tsconfig 

- 21:32:36 | LocalFirstApp
  → feat: Initialize mobile and server applications with shared library - Added mobile application structure with components, screens, and utilities. - Implemented ScreenWrapper, EmptyComponent, and FieldRow for UI consistency. - Integrated Axios client for API requests with token management. - Established local storage using AsyncStorage and SecureStore for token management. - Created Supabase client for database interactions. - Set up SQLite database with drizzle-orm for local data management. - Defined schemas for categories, transactions, and wallets in the shared library. - Configured Tailwind CSS for styling in the mobile app. - Established TypeScript configuration for both mobile and server applications. - Created server application to initialize shared contracts and schemas. - Updated package.json for monorepo structure and workspace management. 

- 20:52:46 | LocalFirstApp
  → feat(database): add categories schema, enhance transactions and wallets schemas 

- 13:42:21 | mindx
  → feat: implement UserSecurityDto and UserSecurityCacheService for enhanced user details management 

- 10:32:18 | mindx
  → feat: refactor workflow engine by reorganizing enums and DTOs into WorkflowProcess package, removing unused classes 

- 09:35:26 | mindx
  → feat: implement workflow process controllers with CRUD operations for process, instance, task, and transition management 

- 09:03:57 | LocalFirstApp
  → chore: update dependencies and improve code structure - Updated Expo-related packages in package.json to latest versions. - Removed unused imports in Habit component. - Cleaned up CreateNewExpenseScreen by removing console log and unused register function. - Refactored TrafficCamera components to remove unnecessary React import and added cachePolicy to Image components. - Changed traffic camera base URL from HTTP to HTTPS for security. - Replaced inline ListEmptyComponent in SelectOptionModalComponent with a new EmptyComponent for better reusability. - Added EmptyComponent to handle empty states in SelectOptionModalComponent. - Updated wallet schema to include description and isActive fields. 

- 08:34:16 | mindx
  → feat: enhance context data handling by introducing ContextDataDto and updating buildContextJson methods 

---

### 2026-10-02

- 05:32:34 | mindx
  → feat: enhance workflow and task assignment logic by refining action code handling and improving exception messages 

---

### 2026-10-01

- 21:19:31 | mindx
  → feat: improve task and workflow handling by refining entity data usage and enhancing method signatures 

- 05:21:53 | mindx
  → feat: refine transition event handling by conditionally setting entity data based on process node type 

- 05:19:06 | mindx
  → feat: enhance workflow transition handling by adding process node ID to task requests and updating transition logic 

---

### 2026-09-30

- 22:38:23 | mindx
  → feat: enhance task management by adding process node ID to task requests and refactoring task creation logic 

- 19:21:59 | mindx
  → Merge remote-tracking branch 'origin/main' # Conflicts: #	backend/src/main/java/com/example/demo01/domains/jpa/Core/WorkflowProcess/ProcessOrchestra/strategy/impl/InternalRoutingStrategy.java #	backend/src/main/java/com/example/demo01/domains/jpa/Core/WorkflowProcess/utils/CriteriaRuleEvaluatorImpl.java 

---

### 2026-09-29

- 21:30:02 | mindx
  → feat: update approval mode handling and task status; set default approval mode to ALL and change task status to OPEN 

---

### 2026-09-28

- 21:42:51 | mindx
  → feat: enhance task management with new dispatch and submission logic, including event handling for task completion 

- 20:32:20 | mindx
  → refactor: update ProcessTaskAuthorizationService methods to use ProcessTaskInfoDto and enhance task validation logic 

- 05:29:31 | mindx
  → feat: enhance user caching and security; add USER_SECURITY_CACHE configuration, update authorities handling in CustomUserDetails, and implement transactional logout with cache eviction 

---

### 2026-09-27

- 23:07:29 | mindx
  → feat: refactor caching mechanism; replace Caffeine with RedisCacheManager, update task handling with AssignTypeEnum, and enhance department service methods 

- 22:57:38 | PersonalTracking
  → feat(debt): add originalAmount to debt transaction payload and improve transaction date formatting 

- 22:53:08 | PersonalTracking
  → feat(debt): enhance debt transaction forms with improved data handling and logging 

- 22:34:10 | PersonalTracking
  → feat(debt): add transactional support to debt operations and enhance date handling in forms 

- 22:11:31 | PersonalTracking
  → feat(debt): update DebtEntity and DebtTransactionEntity to remove cascade option, enhance DebtTransactionService with DebtType, and improve wallet balance updates 

- 18:46:00 | PersonalTracking
  → fix(debt): update sending payload in CreateDebtForm and format imports in useDebt hook 

- 17:10:51 | mindx
  → feat: enhance department routing; add subWorkflow fields to DTOs, implement context builder and event listener for department processes, and refactor event handling 

- 08:45:11 | mindx
  → feat: implement routing strategies for task assignment; add DirectExtract, Internal, and Manual routing strategies, enhance existing classes, and update TaskType enum 

---

### 2026-09-26

- 21:41:23 | mindx
  → feat: update ProcessAssignConfigInfoDto; remove processNodeId field and clean up AssignTypeEnum; add new routing strategy interfaces and implementations 

- 13:08:34 | mindx
  → feat: Introduce AssignConfigDto and enhance DepartmentRouting with new fields - Added AssignConfigDto to encapsulate assignment configuration details. - Updated DepartmentRoutingInfoDto and DepartmentRoutingRequestDto to include assignType and taskType. - Enhanced DepartmentRoutingRule to store assignType and taskType. - Modified DepartmentRoutingService to retrieve assignment configurations based on department and position. - Implemented CriteriaRuleEvaluator and its implementation for evaluating criteria rules. - Introduced new event classes for workflow orchestration: EventTypeEnum, TaskSubmittingEvent, WfEntityCreatedEvent, WfEntityDeletedEvent, WorkflowCompletedEvent, and WorkflowProcessItemEvent. - Updated WorkflowProcessEngine to handle new workflow logic and context evaluation. - Enhanced repository interfaces to support new query methods for assignment configurations and workflow instances. - Expanded FilterOperator enum to include additional operators for dynamic filtering. - Updated ModuleEnum to include WORKFLOW module. 

- 08:01:13 | mindx
  → feat: enhance workflow process management; add CriteriaRule to various DTOs and entities, implement new methods in services, and refactor repositories for improved functionality 

---

### 2026-09-25

- 04:45:50 | mindx
  → feat: refactor workflow event DTOs and services; rename packages and update imports for better organization 

---

### 2026-09-24

- 21:19:01 | mindx
  → feat: add ProcessTask entity, DTOs, mapper, service, and repository for task management; implement DepartmentRoutingController 

- 20:19:00 | PersonalTracking
  → fix(transaction): improve transaction update logic and handle null values 

- 20:07:33 | mindx
  → feat: add WorkflowProcessInstance entity, DTOs, mapper, service, and repository for workflow process management 

---

### 2026-09-23

- 21:14:51 | mindx
  → feat: implement DepartmentRouting and ProcessAssignConfig features with DTOs, mappers, and services; update dependencies and configurations 

---

### 2026-09-22

- 21:47:00 | mindx
  → feat: add ProcessAssignConfig entity, DTOs, mappers, and service for process assignment configuration 

- 05:24:27 | mindx
  → Init Process nODE 

---

### 2026-09-21

- 21:13:44 | mindx
  → feat: implement WorkflowProcess entity and related DTOs, mappers, and service for workflow management 

---

### 2026-09-20

- 16:16:01 | mindx
  → feat: enhance workflow management by adding action type handling and improving entity creation logic 

- 09:20:31 | mindx
  → feat: add create draft functionality and enhance WorkflowBuilderPage with draft handling 

- 09:16:09 | mindx
  → feat: refactor workflow schemas and enhance validation rules across various entities 

- 08:53:28 | mindx
  → feat: add create draft version endpoint and refactor workflow version handling 

---

### 2026-09-19

- 20:57:31 | mindx
  → Refactor Workflow Engine Services and Frontend Actions - Updated WorkflowBatchServiceImpl to streamline transition creation and workflow graph retrieval. - Enhanced WorkflowDefineServiceImpl to include workflow ID in version creation. - Modified WorkflowNodeServiceImpl to handle updates for existing nodes and improve entity management. - Improved WorkflowTransitionServiceImpl to manage transitions more effectively, including soft deletes for existing transitions. - Refactored frontend actions for workflow definitions, node action configurations, and node assignees to use updated DTOs and schemas. - Adjusted form components to align with new action and node properties, ensuring consistent naming conventions. - Updated Zod schemas to reflect changes in entity structures and validation requirements. - Enhanced utility functions for compiling and hydrating workflow data to ensure compatibility with new data structures. 

- 17:20:11 | mindx
  → feat: enhance workflow actions and update maintenance detail page with available actions gallery 

- 16:37:21 | mindx
  → feat: add available actions endpoint and integrate with frontend components 

- 15:47:46 | mindx
  → feat: Enhance Maintenance Workflow Integration - Removed updateHistory from MaintenanceDetailResponse. - Introduced MaintenanceCreatedEvent to handle maintenance creation events. - Refactored MaintenanceContextBuilder to build context directly from MaintenanceEntity. - Updated MaintenanceServiceEventListener to handle entity creation and deletion events. - Modified MaintenanceServiceImpl to publish MaintenanceCreatedEvent and handle soft deletes. - Added WfEntityCreatedEvent and WfEntityDeletedEvent for workflow task management. - Implemented methods in WfInstanceService and WfTaskService for better task and instance management. - Enhanced WorkflowEngineService to support workflow cancellation and retrieval of ticket workflow info. - Updated repositories to support new query methods for workflow instances and tasks. 

- 11:27:07 | mindx
  → feat: enhance maintenance component with error handling and improved state management 

- 10:54:04 | mindx
  → feat: enhance maintenance workflow with action handlers and request DTO integration 

- 06:44:31 | mindx
  → feat: implement workflow action handling and enhance maintenance service with event listener 

---

### 2026-09-17

- 21:35:50 | mindx
  → feat: refactor maintenance update process and introduce event listener for task submissions 

- 21:10:00 | mindx
  → feat: enhance task submission with multipart file support and JSON handling 

---

### 2026-09-16

- 22:44:51 | mindx
  → feat: add WfTaskSubmitHandler interface for task submission handling 

---

### 2026-09-15

- 21:22:23 | PersonalTracking
  → chore: update dependencies and improve habit components - Updated Expo and related packages to the latest versions in package.json. - Refactored HabitDateHeader to use gap instead of space-x for better spacing. - Enhanced HabitHomeView to handle loading and error states more gracefully in the FlatList. - Modified HabitNumberCard to use NumberInpuInlineForm for input handling and improved state management. - Updated NumberInpuInlineForm to accept optional label and added onFocus/onBlur props for better input handling. 

- 05:45:58 | mindx
  → feat: enhance maintenance workflow by updating status management and improving audit logging 

---

### 2026-09-14

- 22:19:50 | mindx
  → feat: enhance workflow management by archiving previous versions and improving transition validation 

- 22:08:12 | mindx
  → feat: implement hop count limit to prevent infinite loops in workflow execution 

- 22:01:03 | mindx
  → feat: add WorkflowGraphValidator for workflow validation and enhance batch processing with validation checks 

- 21:49:16 | mindx
  → feat: add workflow status management and enhance publish functionality 

- 21:06:03 | mindx
  → feat: add workflow graph retrieval and enhance batch processing capabilities 

- 19:53:08 | mindx
  → feat: restructure workflow engine forms and components for improved organization and functionality 

- 19:41:56 | mindx
  → feat: remove batch processing functionality from Workflow Engine 

- 05:46:02 | mindx
  → feat: Enhance Workflow Engine with Batch Processing and Versioning - Added batch save, update, and publish version endpoints in WorkflowDefineController. - Introduced WorkflowBatchService for handling batch operations. - Implemented versioning logic in WorkflowDefineService and WorkflowBatchService. - Updated WorkflowNodeService to support syncing nodes in batch. - Enhanced DTOs for WorkflowDefine, WorkflowNode, WfTransition, WfNodeAssignee, and WfNodeActionConfig to accommodate new fields. - Added repository methods for managing soft deletes and fetching active instances. - Updated frontend API to support new batch and versioning functionalities. 

---

### 2026-09-13

- 21:49:12 | mindx
  → feat: implement batch processing for workflow definitions, nodes, assignees, and transitions 

- 11:54:01 | mindx
  → feat: add workflow summary modal and KPI bar components - Implemented WorkflowSummaryKpiBar to display validation results and KPI statistics. - Created WorkflowSummaryModal for summarizing and validating workflow before saving. - Integrated validation logic for workflow graphs, including checks for start/end nodes, isolated nodes, and action configurations. - Added utility functions to compile workflow graph data into a payload format for backend submission. - Enhanced the workflow editor store to manage node and edge data, including new properties for condition expressions. - Updated WorkflowBuilderPage to include a button for opening the summary modal. 

- 10:51:35 | mindx
  → feat: refactor position management forms and enhance workflow builder page layout 

---

### 2026-09-12

- 21:45:05 | mindx
  → feat: add department and position management components and integrate with admin page 

- 19:15:02 | mindx
  → feat: enhance workflow engine with new action configuration fields and update service methods 

- 09:44:53 | Nguyenhao15
  → vault backup: 2026-09-12 09:44:53 

- 09:41:16 | PersonalTracking
  → refactor(habit): update component styles and remove unnecessary imports 

- 07:55:44 | PersonalTracking
  → Fix bug habitlog 

- 07:38:02 | PersonalTracking
  → feat: Refactor habit management screens and forms - Implement HabitLogHistoryCard for displaying habit log history. - Create HabitManageListView for managing habits with toggle functionality. - Introduce HabitForm for creating and editing habits with validation. - Add HabitFormElements for structured habit input fields. - Develop HabitFrequencySection for selecting habit frequency. - Enhance HabitLogFormElements for logging habits with various input types. - Create HabitNumberConfigSection for setting numeric targets. - Update HabitHomeScreen and HabitDetailScreen to use new view components. - Implement utility functions for habit details and confirmation dialogs. - Refactor HabitCreateScreen and HabitEditScreen to utilize new components. 

- 07:14:09 | PersonalTracking
  → Refactor habit log management: split hooks into queries and mutations, add new screens for habit creation, editing, and details - Moved habit log queries and mutations to separate files for better organization. - Implemented new screens: HabitCreateScreen, HabitEditScreen, HabitDetailScreen, and HabitManageListScreen. - Enhanced HabitHomeScreen to support habit logging and progress tracking. - Added utility functions for habit and habit log management. - Updated shared components and utilities for improved functionality and formatting. 

- 06:20:48 | PersonalTracking
  → feat(habit): implement swipeable habit checkbox card design - Added a new design specification for a swipeable habit checkbox card, detailing interactions, architecture, and component specifications. - Introduced `HabitCheckboxCard`, `HabitCardBackground`, and utility functions for swipe gestures. - Created `HabitHomeScreen` to integrate user profile display. - Established type schemas for habit logs and habits, ensuring type safety with Zod. - Removed outdated API flow and component action utility rules to streamline architecture. - Updated import/export rules to prevent circular dependencies and maintain clean module boundaries. - Enhanced UI components with consistent styling and layout adjustments. 

---

### 2026-09-11

- 21:54:59 | PersonalTracking
  → feat(habit): Implement habit management actions, hooks, and schemas 

- 21:50:33 | PersonalTracking
  → feat(wallet): Add update wallet functionality with new screen and form components 

- 21:22:52 | PersonalTracking
  → feat(wallet): Implement CreateWallet feature with form and screen components 

---

### 2026-09-10

- 22:46:03 | Nguyenhao15
  → vault backup: 2026-09-10 22:46:02 

- 22:43:12 | PersonalTracking
  → fix(debt): Simplify error handling in debt operations 

- 22:34:47 | PersonalTracking
  → feat(debt): Enhance debt management screens and components - Implement DebtDetailScreen and DebtDetailComponent for detailed debt views. - Create DebtItemCard for displaying individual debt items in a list. - Add utility functions for debt type and status configurations. - Refactor hooks to include fetching debt details by ID. - Update DebtHomeScreen to utilize DebtItemCard and improve UI with action buttons. - Ensure all components adhere to shared component guidelines. - Introduce type safety improvements in loan schema for walletEntity. - Enforce strict import/export rules across modules to prevent circular dependencies. 

- 22:15:29 | PersonalTracking
  → feat(debt): enhance debt management features with new transaction forms and improved data handling 

- 21:25:44 | PersonalTracking
  → feat(debt): enhance debt transaction management with new forms, screens, and hooks 

- 05:23:50 | PersonalTracking
  → feat(transaction): enhance transaction hooks to support signal for cancellation and improve query invalidation 

---

### 2026-09-09

- 22:49:22 | PersonalTracking
  → feat(transaction): enhance TransactionList and TransactionHomeScreen with date filtering; add UpdateTransferForm component 

- 22:32:12 | PersonalTracking
  → feat: Refactor transfer module with new components and hooks - Remove TransferFormElements component and replace it with a more comprehensive CreateTransferForm. - Introduce TransferCard and TransferList components for better transaction display and management. - Implement DurationFilter component for filtering transactions by date range. - Enhance useTransfer hooks to manage transfer creation, updates, and deletions more effectively. - Update transfer schema to include validation for source and destination wallets. - Add NumberInpuInlineForm for inline number input with currency formatting. - Update CreateTransferScreen and TransferHomeScreen to utilize new components and hooks. 

- 20:50:31 | PersonalTracking
  → feat(transfer): restructure transfer module; implement transfer screens, forms, and actions 

- 20:40:09 | PersonalTracking
  → feat(transaction): add debt and transfer modules; enhance transaction home screen with module navigation and privacy features 

- 20:07:40 | PersonalTracking
  → feat(category): update imports to use type syntax for CategoryInput and CreateCategoryInput; enhance category-related components feat(transaction): add wallet update logic in transaction creation; improve transaction handling feat(wallet): filter active wallets in WalletOptions component; enhance wallet selection experience feat(input): refactor BottomSheetSelect and HeroAmountInput for improved accessibility and styling; update FormWrapperField for better text visibility 

- 05:33:44 | PersonalTracking
  → feat(transaction): enhance transaction update process by setting category and wallet; improve success feedback in UpdateTransactionForm 

- 05:22:37 | PersonalTracking
  → feat(transaction): implement transaction update functionality with new UpdateTransactionForm and TransactionUpdateScreen; enhance transaction list with item selection 

- 04:36:37 | PersonalTracking
  → feat(transaction): enhance CreateNewTransactionForm with currency and description fields; update transaction payload structure 

---

### 2026-09-08

- 22:43:38 | PersonalTracking
  → feat(transaction): update TransactionFormElements to use 'inCome' field and enhance submission feedback with success toast 

- 22:27:09 | PersonalTracking
  → feat(transaction): add TagSelectOptions component and integrate it into TransactionFormElements; enhance CategorySelectOptions with excludedFromReport handling 

- 21:48:48 | PersonalTracking
  → feat(transaction): add HeroAmountInput component and integrate it into TransactionFormElements 

- 21:32:58 | PersonalTracking
  → feat(category): implement category management with API actions and hooks feat(transaction): integrate category selection in transaction form fix(SelectOptionsForm): make label and error props optional 

- 21:11:24 | PersonalTracking
  → feat(wallets): add placeholder to WalletOptions and enhance FormRowWrapper with isHasValue prop 

- 21:00:44 | PersonalTracking
  → feat(transaction): enhance transaction creation form with wallet selection and date picker feat(wallets): add WalletOptions component for wallet selection in forms refactor: improve error handling and loading states in WalletBalance component refactor: streamline form components and remove unused files 

---

### 2026-09-07

- 22:00:23 | Nguyenhao15
  → vault backup: 2026-09-07 22:00:23 

- 21:59:07 | PersonalTracking
  → refactor: enhance authentication handling and error management in layout and transaction screens 

- 21:40:10 | PersonalTracking
  → refactor: remove unused components and implement new FieldWrapper and ScreenWrapper - Deleted DatePickerComponent, InputWithModalComponent, SelectOptionModalComponent, SwitchControl, TagSelectComponent, ToggleInputComponent, and ItemCard components. - Introduced FieldWrapper component for better form field management. - Added ScreenWrapper component to handle safe area views with optional tab bar support. - Updated EmptyPage component to have a default message. - Refactored BaseModal and other view components for improved structure and usability. - Implemented localStore utility for AsyncStorage operations. - Created HomeScreen to aggregate various widgets and components. - Updated AuthStores to include refreshToken management. - Added utility function `cn` for conditional class name management. - Removed deprecated transactionSchema and userSchema validations. 

- 20:11:05 | PersonalTracking
  → Delete the old misstake 

- 20:07:06 | PersonalTracking
  → refactor: simplify FieldRow component and enhance props handling 

- 19:53:31 | PersonalTracking
  → Fix Field Row 

- 19:53:02 | PersonalTracking
  → Merge branch 'main' of github.com:nguyenhao15/expensesTracking 

- 19:50:26 | PersonalTracking
  → Fix the contaier 

---

### 2026-09-06

- 22:23:37 | PersonalTracking
  → feat: add new components and utilities for improved UI and functionality - Introduced TagSelectComponent for tag selection with modal support. - Added ToggleInputComponent for toggle switch functionality. - Created BaseModal for consistent modal presentation. - Implemented DataRowCard for displaying data in a card format. - Developed EmptyPage and ErrorPage for handling empty and error states. - Added FieldRow for form field representation with icons. - Created IconSelector for selecting icons from a predefined list. - Implemented ItemCard for displaying selectable items. - Added LoadingPage for loading state representation. - Developed SafeScreen for safe area handling in screens. - Created TabChoices and TabNavigate for tab navigation functionality. - Implemented ToastComponent for displaying toast messages. - Defined API endpoints in api.endpoint.ts for better API management. - Added app constants in app.const.ts for consistent usage across the app. - Updated index.ts to export new utilities and components. - Introduced dateHelpers.ts for date manipulation utilities. - Added formatValue.ts for various value formatting utilities. - Created habitLogDisplay.ts for mapping habit logs to display format. 

- 21:59:03 | PersonalTracking
  → chore: update TypeScript and ESLint dependencies; refactor axiosClient and shared modules - Updated TypeScript to version 6.0.3 and added typescript-eslint version 8.69.0 in package.json and package-lock.json. - Refactored axiosClient import paths across multiple API files to use the new shared module structure. - Created shared module for axiosClient, queryClient, queryHelpers, and AuthStores to streamline imports. - Updated tailwind.config.js to include new paths for Nativewind classes. - Adjusted tsconfig.json paths to reflect the new directory structure and updated include/exclude patterns. 

- 21:39:52 | PersonalTracking
  → feat: add wallet management hooks and axios client for API interactions - Implemented `useGetWallets`, `useGetWalletBalance`, `useCreateWallet`, and `useUpdateWallet` hooks for wallet management. - Created an `axiosClient` with interceptors for handling authentication and token refresh. - Added a custom query client configuration for React Query. - Developed utility functions for date manipulation and value formatting. - Established validation schemas for various entities including wallets, transactions, loans, and habits. - Introduced Zustand store for managing authentication state and user information. - Enhanced transaction filtering and reporting capabilities with new types and interfaces. 

- 21:28:27 | PersonalTracking
  → fix: update deployment script to pull latest Docker image and optimize service restart 

- 21:25:33 | PersonalTracking
  → Update new workflow configs 

- 21:03:14 | PersonalTracking
  → fix: update SSH connection details for EC2 deployment 

- 20:58:44 | PersonalTracking
  → chore: update dependencies and TypeScript configuration - Upgraded @react-native-community/datetimepicker to version 9.1.0. - Updated various Expo packages to version 57.x.x. - Upgraded React and React DOM to version 19.2.3. - Updated React Native to version 0.86.3. - Upgraded react-native-gesture-handler to version 2.32.0. - Updated react-native-reanimated to version 4.5.1. - Updated react-native-safe-area-context to version 5.7.0. - Updated react-native-screens to version 4.26.0. - Upgraded react-native-worklets to version 0.10.1. - Updated TypeScript to version 6.0.3 and eslint-config-expo to version 57.0.2. - Removed baseUrl from tsconfig.json and simplified the exclude array. 

- 20:05:50 | PersonalTracking
  → Delete old backend 

- 11:52:41 | LocalFirstApp
  → feat(wallet): add CreateNewWalletScreen and WalletFormElements components, integrate wallet creation functionality 

- 11:13:15 | LocalFirstApp
  → feat(expense): add CreateNewExpenseScreen and ExpenseOverviewScreen components - Implemented CreateNewExpenseScreen for creating new expense transactions. - Added ExpenseOverviewScreen to display user profile and overview of expenses. - Created expenseServices for handling transaction creation and retrieval. - Defined transaction and wallet types using Zod for validation. - Introduced various input components including AmountInputComponent, DatePickerComponent, and SelectOptionModalComponent for better user interaction. - Established a baseColumns helper for consistent database schema definitions. - Updated local database schema to include transactions and wallets with necessary fields. - Enhanced utility functions with UUID generation for unique transaction IDs. 

---

### 2026-09-05

- 23:15:32 | LocalFirstApp
  → feat: refactor database implementation and remove WatermelonDB - Removed WatermelonDB and its related files (models, migrations, schema, sync). - Integrated Drizzle ORM with SQLite for local database management. - Updated package.json to include drizzle-orm and expo-sqlite. - Created new schema for wallets and transactions using Drizzle ORM. - Added new screens for transaction management: DetailTransaction, CreateNewTransaction, and TransactionHome. - Updated app layout to include new habits and transaction screens. - Refactored services to use axios.create for better client management. - Improved error handling in local storage service. 

- 21:55:16 | LocalFirstApp
  → feat: Add QuoteWidget and Readwise integration, implement Traffic Camera features, and enhance Weather module - Introduced QuoteWidget to fetch and display random quotes from Readwise. - Created readwiseService for API interactions with Readwise. - Developed TrafficCamera components including TrafficCameraCard, TrafficCameraModal, and TrafficCameraSection for displaying live traffic camera feeds. - Implemented caching and fetching logic for weather data with useWeather hook and related services. - Added HourlyForecastList and WeatherCard components for displaying weather forecasts. - Enhanced HomeScreen to integrate all new features including user profile, quotes, weather, and traffic cameras. 

- 21:14:43 | Nguyenhao15
  → vault backup: 2026-09-05 21:14:43 

- 20:59:49 | Nguyenhao15
  → vault backup: 2026-09-05 20:59:49 

- 20:45:58 | Nguyenhao15
  → vault backup: 2026-09-05 20:45:58 

- 20:43:28 | Nguyenhao15
  → vault backup: 2026-09-05 20:43:28 

- 18:53:37 | Nguyenhao15
  → vault backup: 2026-09-05 18:53:37 

- 18:44:43 | Nguyenhao15
  → vault backup: 2026-09-05 18:44:43 

- 18:43:41 | Nguyenhao15
  → vault backup: 2026-09-05 18:43:41 

- 17:41:07 | mindx
  → feat: enhance EdgeFormElements to utilize dynamic action configurations for dropdown options 

- 17:30:17 | mindx
  → feat: add dagre for layout management and refactor workflow canvas structure 

- 17:07:37 | mindx
  → feat: remove default actions from node form and update node positioning logic 

- 16:36:46 | mindx
  → feat: implement action configuration management in workflow node forms 

- 15:15:16 | mindx
  → feat: add action configuration feature to node form with dynamic action options 

- 13:32:53 | mindx
  → refactor: update asset indexing and improve workflow transaction management 

---

### 2026-09-03

- 20:53:16 | PersonalTracking
  → Debug application properties 

- 20:39:57 | PersonalTracking
  → Add GitHub Actions workflow for building and deploying Docker images to EC2 

- 19:49:25 | Nguyenhao15
  → vault backup: 2026-09-03 19:49:25 

- 05:32:21 | mindx
  → feat: implement workflow action search functionality; add ActionDefineList component and pagination support 

---

### 2026-09-02

- 21:38:13 | mindx
  → feat: add comprehensive Workflow Builder documentation; outline design process, configuration stages, and validation criteria 

- 21:29:49 | mindx
  → feat: update CreateNodeForm and NodeFormElements to handle edit state; improve WorkflowBuilder UI 

- 08:46:40 | mindx
  → feat: enhance workflow forms and components; add dynamic assignee option, improve layout, and update validation logic 

---

### 2026-09-01

- 23:43:29 | mindx
  → feat: update form input components to make 'label' optional and enhance layout for better usability 

- 23:04:55 | mindx
  → feat: enhance CreateNodeForm and NodeFormElements; update assignee handling and add new workflow builder link 

- 20:03:33 | mindx
  → feat: integrate workflow builder with new forms and modals - Added CreateNodeForm and EdgeConfigModal for node and edge configuration. - Implemented NodeFormElements and EdgeFormElements for form inputs. - Introduced WorkflowBuilder component for visual workflow editing. - Updated ProtectedRoute to use consistent string quotes. - Added new routes for WorkflowBuilderPage in admin routes. - Integrated Zustand store for managing workflow editor state. - Added validation schemas for node and edge creation using Zod. - Updated MainLayout for consistent styling and layout adjustments. - Included @xyflow/react for enhanced workflow visualization. 

- 08:14:52 | PersonalTracking
  → Debug test folder 

- 08:08:23 | PersonalTracking
  → Update new action 

- 07:58:23 | PersonalTracking
  → Fix the action only run when the demo folder has changes 

- 07:56:37 | PersonalTracking
  → feat: add EC2 deployment workflow and update project configuration files 

---

### 2026-08-31

- 23:03:45 | Nguyenhao15
  → vault backup: 2026-08-31 23:03:45 

- 20:06:34 | mindx
  → Re update new application.properties 

---

### 2026-08-30

- 21:01:27 | mindx
  → feat: implement workflow management features; add WorkflowPage, WorkflowDefineForm, and WorkFlowDefineList components; enhance AdminPage with StatusConfig integration 

- 19:06:05 | mindx
  → feat: add workflow engine module with actions, api, and hooks - Implemented actions for workflow definitions, instances, tasks, node action configurations, and node assignees. - Created corresponding API services for each action to handle CRUD operations. - Developed hooks for data fetching and mutation using React Query for workflow definitions, instances, tasks, node action configurations, and node assignees. - Updated index files to export new actions, APIs, and hooks for easier imports. 

- 15:37:01 | mindx
  → feat: implement workflow engine components; add controllers, services, and DTOs for action definitions, node configurations, and instances; enhance API endpoints and schema definitions 

- 11:57:03 | mindx
  → feat: implement MaintenanceContextBuilder and integrate workflow context handling; enhance WorkflowEngineService with fresh context data retrieval 

- 11:42:24 | mindx
  → feat: implement workflow completion handling; add event listener and update maintenance status upon workflow completion 

- 10:34:28 | mindx
  → feat: enhance workflow action configuration; refactor WfTaskInfoDto to include actions, update service methods for improved data handling and retrieval 

- 08:54:02 | mindx
  → feat: add DTOs, mappers, and services for workflow action and node action configurations; implement repository methods for enhanced data management 

---

### 2026-08-29

- 21:47:41 | mindx
  → feat: add dynamic actions architecture for Workflow Engine; implement action entities and repositories for flexible UI rendering and behavior configuration 

- 14:00:01 | mindx
  → feat: implement WfTaskController and WfTaskService; add task management functionalities including search, submit, and internal save operations 

- 12:22:51 | mindx
  → feat: implement WfInstanceController and WfInstanceService; add CRUD operations and search functionality for workflow instances 

- 11:45:11 | mindx
  → feat: implement WfNodeAssignee and WfTransition controllers, services, and DTOs; add search, create, update, and delete functionalities with pagination support 

- 11:36:35 | mindx
  → feat: implement soft delete functionality across Workflow Engine entities; add API prefix standards and enhance service methods for better entity management 

- 11:12:30 | mindx
  → feat: implement pagination and filtering standards; add WorkflowDefineController and service methods for searching workflows 

- 10:58:13 | mindx
  → feat: add guidelines for DTO usage, entity retrieval, exception handling, and service architecture in new markdown files 

- 10:26:58 | mindx
  → feat: implement WfNodeAssigneeService and WfNodeAssigneeServiceImpl for fetching assignees by node ID; add toDtoList methods in mappers 

- 10:21:31 | mindx
  → feat: refactor workflow engine components and repositories for improved structure and functionality 

- 09:51:21 | mindx
  → feat: add DTOs and mappers for workflow engine components 

- 09:34:20 | mindx
  → feat: add DTOs, mappers, and services for workflow engine functionality 

- 08:59:47 | mindx
  → feat: simplify JPA relationships by removing unnecessary JoinColumns and adding nullable constraints 

- 08:33:51 | mindx
  → feat: update user creation process with new payload structure and validation 

---

### 2026-08-28

- 22:52:30 | mindx
  → feat: implement user creation form with validation and loading states 

- 22:03:45 | mindx
  → feat: refactor user form components and implement department input handling 

- 05:30:35 | mindx
  → Re config Wf instances 

- 05:26:07 | mindx
  → feat: enforce workflow consistency via composite foreign keys and entity validation hooks 

- 05:07:42 | mindx
  → feat: add workflow engine entities and repositories; implement WfInstance, WfNodeAssignee, WfTask, WfTransition, WorkflowDefine, and WorkflowNode with corresponding enums and repositories 

---

### 2026-08-27

- 20:55:55 | mindx
  → feat: implement workflow engine entities and repositories; add enums for node and assignee types 

---

### 2026-08-26

- 22:26:16 | Nguyenhao15
  → vault backup: 2026-08-26 22:26:16 

- 19:36:49 | mindx
  → feat: update approval policy entity and repository; modify unique constraints and add workflow action mappings 

- 06:14:28 | mindx
  → feat: add workflow approval components and pages; implement WorkflowAction, WorkflowList, and WorkflowConfigPage 

---

### 2026-08-25

- 21:17:13 | mindx
  → feat: implement user and approval policy management; add actions, hooks, and UI components for user and workflow management 

- 05:56:10 | mindx
  → feat: add admin management modules and improve UI components; implement tabs for navigation and create new views for maintenance, registration approval, and user management 

---

### 2026-08-24

- 22:59:04 | mindx
  → Config new way to demo SecurityConfig 

- 22:40:23 | mindx
  → feat: update token handling in response interceptor; streamline access and refresh token extraction from response data 

- 22:29:19 | mindx
  → feat: implement refresh token functionality; add RefreshTokenResponse class and update related services for improved token management 

- 21:49:15 | mindx
  → feat: restructure shared components and improve import paths; add AppHeader, AppLogo, MainLayout, MetricCard, and QuickAccessCard components for enhanced UI and navigation 

- 21:17:25 | mindx
  → feat: refactor routing and layout components; enhance structure by organizing routes and adding Admin and Auth layouts 

---

### 2026-08-23

- 22:19:54 | Nguyenhao15
  → vault backup: 2026-08-23 22:19:54 

- 21:41:21 | Nguyenhao15
  → vault backup: 2026-08-23 21:41:21 

- 21:40:28 | Nguyenhao15
  → vault backup: 2026-08-23 21:40:28 

- 21:34:52 | Nguyenhao15
  → vault backup: 2026-08-23 21:34:52 

- 21:26:54 | Nguyenhao15
  → vault backup: 2026-08-23 21:26:54 

- 18:31:35 | mindx
  → feat: implement maintenance module layout and screens; add MaintenanceLayout, CalendarView, and DummyCreateScreen components, and enhance navigation with Stack 

- 16:18:32 | mindx
  → feat: add maintenance screens and layout; implement DetailMaintenance, MaintenanceLayout, CalendarView, and Create components for improved navigation and functionality 

- 15:40:34 | TutorialVideo
  → Add CartButton component and update index screen layout - Introduced CartButton component to display cart items. - Enhanced index screen with FlatList for offers and improved layout. - Added utility classes in global CSS for consistent styling. - Included clsx for conditional class names management. 

- 10:15:35 | mindx
  → feat: enhance layout and form handling; improve animation options in InitialLayout and refactor CategoryChildItem to remove console log 

- 09:43:02 | mindx
  → feat: update maintenance components; rename tab title for clarity, add CategoryChildItem for maintenance item selection, and enhance MaintenanceOptions with visibleIndex 

- 09:32:36 | PersonalTracking
  → Debug test folder 

- 09:24:18 | mindx
  → feat: update various components for improved functionality and layout; enhance user experience with better data handling and styling adjustments 

- 09:01:07 | LocalFirstApp
  → feat: update package dependencies and enhance BalanceCard component with new UI elements 

- 00:07:28 | LocalFirstApp
  → feat: add UserProfile and BalanceCard components, integrate Be Vietnam Pro font, and define color variables in global CSS 

---

### 2026-08-22

- 23:43:37 | LocalFirstApp
  → feat: add bottom tab navigation with screens for Home, Transaction, Habit, and Profile feat: implement authentication flow with login screen and redirect feat: integrate async storage for token management and secure storage feat: set up local database with WatermelonDB for transactions and wallets feat: create axios client for API interactions with token handling style: configure Tailwind CSS for styling components chore: update TypeScript configuration for path aliases 

- 18:59:51 | mindx
  → feat: refactor maintenance screens and components; implement ScreenWrapper for layout consistency; enhance user experience with improved navigation and structure 

- 16:44:20 | mindx
  → feat: enhance Index and UserProfile components; add images and improve layout; update HeaderComponents and ModuleComponents for better user experience 

- 15:43:35 | mindx
  → feat: enhance user profile display; integrate ModuleComponents and improve layout in Index and TabsLayout 

- 15:07:03 | Nguyenhao15
  → vault backup: 2026-08-22 15:07:03 

- 15:05:21 | Nguyenhao15
  → vault backup: 2026-08-22 15:05:21 

- 14:39:52 | mindx
  → feat: refactor Index component; extract HeaderComponents for better structure and remove unused log out functionality 

- 14:26:15 | mindx
  → feat: implement MaintenanceOptions component and integrate into FormElements; add hooks for category options and proposal management 

- 14:15:46 | mindx
  → feat: add maintenance workflow and approval policy APIs; implement CRUD operations and schemas for better management 

- 12:14:08 | mindx
  → feat: add BasementOptionControl component; integrate into FormElements for improved user selection 

- 11:38:58 | mindx
  → feat: add AttachmentInput and AttachmentControl components; integrate document picker for file uploads in forms 

- 11:29:10 | mindx
  → feat: enhance form components with new inputs; add RadioGroupControl, SwitchInputComponent, and update FormElements layout 

- 10:36:07 | mindx
  → feat: add NumberInput and TextInput components; integrate currency input and enhance form elements for better user experience 

- 10:08:11 | mindx
  → feat: add ComboboxInput and DatePickerInput components; implement DropdownInput and CustomButton; enhance form elements with new date and selection controls 

- 09:33:47 | mindx
  → feat: update dependencies and implement BottomSheetSelect and InlineSelect components; integrate with forms for enhanced user interaction 

- 08:38:20 | mindx
  → feat: implement BottomSheetSelect component and integrate into FormElements; update layouts for improved UI 

---

### 2026-08-21

- 19:22:17 | mindx
  → feat: add @gorhom/bottom-sheet dependency and update CreateMaintenanceScreen layout 

- 19:14:47 | mindx
  → feat: add InlineSelect component for multi-select functionality and integrate into CreateMaintenanceScreen 

- 19:14:42 | mindx
  → feat: add react-native-collapsible dependency for improved UI components 

- 17:51:37 | mindx
  → feat: implement basement management actions, API integration, and hooks for data handling 

- 05:58:37 | mindx
  → feat: add maintenance module with overview, create, and detail screens 

---

### 2026-08-20

- 21:56:24 | mindx
  → feat: implement tab navigation with home, notifications, and profile screens 

- 21:15:18 | Nguyenhao15
  → vault backup: 2026-08-20 21:15:18 

- 21:09:37 | Nguyenhao15
  → vault backup: 2026-08-20 21:09:37 

- 20:48:00 | TutorialVideo
  → Initialize project 

- 19:50:25 | Nguyenhao15
  → vault backup: 2026-08-20 19:50:25 

---

### 2026-08-19

- 23:18:35 | Nguyenhao15
  → vault backup: 2026-08-19 23:18:35 

- 23:12:27 | Nguyenhao15
  → vault backup: 2026-08-19 23:12:27 

- 23:00:57 | Nguyenhao15
  → vault backup: 2026-08-19 23:00:57 

- 22:14:14 | mindx
  → fix: update logo reference in config.ts and streamline maintenance type definitions 

- 06:04:29 | Nguyenhao15
  → vault backup: 2026-08-19 06:04:29 

---

### 2026-08-18

- 20:51:29 | mindx
  → Refactor CSRF configuration in SecurityConfig to streamline token repository setup 

- 20:33:29 | mindx
  → Fix new container 

- 20:29:11 | mindx
  → Config SecurityConfig 

- 19:58:08 | Nguyenhao15
  → vault backup: 2026-08-18 19:58:07 

- 19:55:42 | PersonalTracking
  → feat: implement transaction update modal and add error handling for wallet data fetching 

- 19:12:48 | Nguyenhao15
  → vault backup: 2026-08-18 19:12:48 

- 19:10:45 | Nguyenhao15
  → vault backup: 2026-08-18 19:10:44 

- 05:43:53 | mindx
  → Fix bug bu options control 

---

### 2026-08-17

- 22:15:16 | mindx
  → Add CICD action 

- 21:45:20 | mindx
  → Fix RateLimit case sensitivity and pom.xml 

- 21:12:05 | mindx
  → Fix Lombok and MapStruct configuration for Docker build 

- 19:53:38 | mindx
  → refactor: clean up CustomUserDetails and Session classes; add @Indexed annotation to staffId and format application.properties 

---

### 2026-08-16

- 21:33:51 | mindx
  → feat: enhance authentication flow with logout functionality, loading spinner, and error handling in login screen 

- 21:09:30 | mindx
  → Debug refresh token 

- 18:57:37 | mindx
  → feat: add loading spinner, empty state, and API error state components; update styling utility and integrate clsx and tailwind-merge 

- 18:42:42 | mindx
  → chore: update package.json to include eslint and eslint-config-expo refactor: simplify import path for APP_CONFIG in LoginScreen.tsx feat: export APP_CONFIG from shared index for better modularity 

- 18:31:34 | mindx
  → feat: enhance authentication flow with refresh token support, add device ID handling, and improve UI components 

- 11:53:56 | mindx
  → feat: update app icon, enhance authentication flow, and improve UI components 

- 10:53:11 | mindx
  → Config some global variance 

- 09:51:46 | mindx
  → feat: update dependencies and add axios client - Added new dependencies: @hookform/resolvers, @tanstack/react-query, axios, expo-secure-store, lucide-react-native, react-hook-form, react-native-keyboard-aware-scroll-view, react-native-mmkv, and zod. - Created a new axios client file for API interactions. - Updated favicon link in index.html to use %APP_LOGO_WITH_BACKGROUND% instead of %VITE_APP_LOGO_URL%. 

- 09:06:52 | mindx
  → feat: Integrate Google Fonts and enhance theming; update layout components and global styles for improved UI 

---

### 2026-08-15

- 23:01:15 | mindx
  → Init native wind to project 

- 22:13:40 | mindx
  → Init mobile platform project 

- 20:10:00 | PersonalTracking
  → add new package 

- 19:54:38 | PersonalTracking
  → Enhance WalletsScreen functionality with separate handlers for adding and editing wallets; update DatePickerComponent to streamline date handling; add new wallet type to WalletTypeMapping; log date in AddHabitLogModal for debugging; include .DS_Store in .github directory. 

- 19:12:21 | TutorialVideo
  → Real completed course 

- 18:54:58 | TutorialVideo
  → Completed learning video 

- 17:04:56 | TutorialVideo
  → Display data 

- 15:37:26 | Nguyenhao15
  → vault backup: 2026-08-15 15:37:26 

- 15:19:52 | mindx
  → feat: Add FilterComponent for maintenance management; integrate filtering functionality in MaintenanceListPage and enhance MultipleComboboxComponent with dynamic placeholder 

- 14:23:12 | mindx
  → feat: Enhance MaintenanceDetailPage with processing state handling and modal management; update ActionResponse and ProposalFormsInput for improved functionality 

- 13:19:06 | mindx
  → feat: Update AttachmentsGallery and MediaCard for improved UI and functionality; enhance CompletedForm and maintenance schemas with processing state 

- 12:18:01 | mindx
  → Refactor attachment components and forms for improved functionality and UI consistency - Updated AttachmentCards to accept a single attachment and removed unnecessary props. - Enhanced AttachmentsGallery modal title and styling. - Modified MediaCard to handle video files and display attachments correctly. - Adjusted AssignForm to streamline data handling and improve UI text. - Introduced CompletedForm and FinishForm for better maintenance workflow. - Updated RejectTicket to enhance message styling. - Improved MaintenanceInfoComponent to display status more effectively. - Enhanced UpdateTicketInput to show success toast on update. - Updated ticketTransitionConfig to integrate new forms. - Modified maintenanceSchema to include attachments and description fields. - Enhanced AttachmentField to validate file types and show error messages. - Updated various form components to improve styling and accessibility. - Refined textarea and status components for better UI consistency. 

- 09:48:45 | mindx
  → feat: Enhance maintenance management with update history and status handling 

---

### 2026-08-14

- 22:07:05 | mindx
  → feat: Refactor change type handling and implement ConfirmPopUp component 

- 20:49:48 | mindx
  → feat: Update form architecture guidelines and add ChangeTypeEnum for maintenance management 

- 05:43:52 | mindx
  → feat: Add HR module with staff profile actions, hooks, and user list component 

---

### 2026-08-13

- 20:18:23 | mindx
  → Decouple form inputs from React Hook Form logic Refactor the form architecture to ensure shared input components are independent of specific form libraries. By removing React Hook Form dependencies from the core input wrappers, components become more reusable and easier to test. Integration logic, such as controllers and validation schemas, is moved to the form level within feature modules. This maintains a strict separation between UI presentation and state management, following a refined three-tier architectural pattern. 

- 06:02:27 | mindx
  → Fix bugs 

- 05:55:33 | mindx
  → feat: Implement RejectTicket component and update ticket transition configuration 

---

### 2026-08-12

- 21:18:29 | mindx
  → feat: Config Full api Technical solutions 

- 05:42:54 | mindx
  → feat(proposal): update indexValue generation in ProposalForm and add logging in ProposalFormsInput 

- 05:42:50 | mindx
  → feat(maintenance): implement proposal management components and enhance UI elements 

---

### 2026-08-11

- 22:51:14 | Nguyenhao15
  → vault backup: 2026-08-11 22:51:14 

- 22:45:17 | mindx
  → feat(attachment): implement attachment management components and functionality 

- 06:08:42 | mindx
  → feat: Add new maintenance detail page 

- 05:10:42 | mindx
  → feat(maintenance): refactor maintenance form components and enhance attachment handling 

---

### 2026-08-10

- 22:03:04 | mindx
  → feat(maintenance): enhance form validation and error handling in maintenance components 

- 21:39:39 | mindx
  → feat(maintenance): add CreateMaintenanceComponent and related form inputs feat(maintenance): implement MaintenanceCard component for displaying maintenance details fix: correct import paths and update maintenance schema references style: enhance FieldWrapper and LoadingButton components 

- 20:40:26 | mindx
  → Add Attachment Control component 

- 20:27:20 | mindx
  → Config Category maintenance 

- 20:07:07 | mindx
  → feat(maintenance): export CategoryCombobox from module index Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 20:05:04 | mindx
  → feat(maintenance): add CategoryCombobox component Thin wrapper around ComboboxComponent that fetches category options via useGetCategoryOptions, maps them to SelectOption[], and supports isMultiple toggle for single/multi select. Shows disabled+loading state while data is being fetched. Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 20:03:06 | mindx
  → docs: add CategoryCombobox implementation plan Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 20:02:02 | mindx
  → docs: add CategoryCombobox component design spec Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 06:27:53 | mindx
  → feat: add form architecture guidelines and module boundary protection skills - Introduced a new skill for form architecture guidelines, detailing a 3-tier architecture for form components using React Hook Form. - Added a module boundary protection skill to enforce module public APIs and avoid deep imports. - Updated minimal UI design skill to include modal consistency guidelines. - Enhanced module creation guidelines with references to the new skills. - Improved documentation links for better navigation and accessibility. - Refactored FieldWrapper component to support required field indication. - Fixed import paths in various components for consistency. 

- 06:22:03 | mindx
  → fix: forward blur handlers in form wrappers Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 06:16:23 | mindx
  → fix: tighten smart form wrapper control Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 06:07:34 | mindx
  → feat: add smart form wrappers Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 06:00:08 | mindx
  → fix: require string select option labels Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 05:55:10 | mindx
  → feat: standardize select option inputs Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

---

### 2026-08-09

- 22:52:26 | mindx
  → feat: add new input components and enhance existing UI elements - Implemented new `BaseNumericFormat`, `ComboboxComponent`, `DatePickerControl`, `RadioGroupField`, `SwitchField`, `TextInputField`, and `TextareaField` components for improved form handling. - Created `FormTextInput` to integrate with React Hook Form, enhancing form validation and error handling. - Added `FieldWrapper` for consistent field layout and error display across input components. - Updated `SingleCombobox` and `button` styles for better user experience and accessibility. - Introduced new `Calendar` component for date selection with improved styling and functionality. - Enhanced `Popover`, `Separator`, and `Switch` components for better UI consistency. - Updated exports in `index.ts` to include new components for easier access. 

- 19:05:44 | mindx
  → Implement basement module with API actions, hooks, and UI components 

- 17:34:03 | mindx
  → Re struture project 

- 16:56:19 | mindx
  → Init base ui config 

- 16:31:23 | mindx
  → Re-Structure project trê 

- 16:05:32 | mindx
  → Render maintenance data to interface 

- 15:45:34 | mindx
  → Config Maintenance items 

- 15:17:40 | mindx
  → Config eslint file 

- 11:35:39 | mindx
  → Add new maintenance features 

- 10:30:24 | mindx
  → Config login and logout action 

- 10:02:43 | mindx
  → Config global context variances 

- 08:34:52 | mindx
  → Config error type from api 

- 00:49:43 | mindx
  → Add skill for development 

- 00:30:41 | mindx
  → Add design skill to agent folder 

---

### 2026-08-08

- 22:10:40 | mindx
  → Config new architecture 

- 21:47:44 | Nguyenhao15
  → vault backup: 2026-08-08 21:47:43 

- 21:42:10 | Nguyenhao15
  → vault backup: 2026-08-08 21:42:09 

- 19:35:52 | mindx
  → Config export file 

- 19:08:26 | mindx
  → Init some branding configs 

- 18:16:54 | mindx
  → Config theme and user apperance 

- 18:06:07 | mindx
  → import font and init theme to project 

- 17:33:29 | mindx
  → Init project and rule 

- 16:55:49 | mindx
  → Re architect the project 

- 16:40:37 | Nguyenhao15
  → vault backup: 2026-08-08 16:40:37 

- 16:38:24 | Nguyenhao15
  → vault backup: 2026-08-08 16:38:24 

- 16:31:59 | Nguyenhao15
  → vault backup: 2026-08-08 16:31:59 

- 16:29:57 | Nguyenhao15
  → vault backup: 2026-08-08 16:29:57 

- 16:12:09 | mindx
  → Init new front end folder 

- 10:13:42 | LocalFirstApp
  → feat: restructure app to focus on transactions - Created new Transactions layout and index files. - Renamed allocations to transactions throughout the app. - Deleted old allocations/new.tsx file and replaced it with transactions/new.tsx. - Implemented TransactionList and TransactionItem components for displaying transactions. - Updated database schema to include transaction details and relationships with wallets. - Added writer methods for creating transactions and handling income allocations. - Enhanced Transaction model to include wallet relationships. - Updated Wallet model to manage associated transactions. 

- 06:20:44 | LocalFirstApp
  → Init transaction 

- 05:48:59 | LocalFirstApp
  → withObservables list 

---

### 2026-08-07

- 21:49:30 | LocalFirstApp
  → Install and configure watermelondb 

- 21:20:36 | LocalFirstApp
  → development build 

- 21:16:08 | LocalFirstApp
  → Install watermelondb 

- 20:58:01 | LocalFirstApp
  → Init account ui 

- 20:48:34 | LocalFirstApp
  → Nested stack inside tab 

- 20:31:54 | LocalFirstApp
  → Settup route 

- 06:06:20 | LocalFirstApp
  → Config Nativewind css to project 

- 05:01:08 | LocalFirstApp
  → first commit 

- 04:53:00 | LocalFirstApp
  → Initial commit Generated by create-expo-app 4.0.0. 

---

### 2026-08-06

- 21:23:50 | TutorialVideo
  → Config Auth Page 

- 20:06:52 | TutorialVideo
  → Init assets and set up Sign In Page 

- 19:36:26 | Nguyenhao15
  → vault backup: 2026-08-06 19:36:25 

---

### 2026-08-05

- 22:28:06 | PersonalTracking
  → Debug test folder 

- 22:02:53 | PersonalTracking
  → Add targetValue to HabitLog and HabitLogRequest; update related components and schemas for consistency 

- 21:29:23 | PersonalTracking
  → Refactor wallet data structures to use Integer for priority and add excludedFromBalance field; update related components for consistency 

- 19:59:15 | PersonalTracking
  → Refactor AmountInputComponent to use numeric textSize; update related components for consistency 

- 19:35:17 | PersonalTracking
  → Fix bug habit log edit mode 

- 05:22:43 | PersonalTracking
  → chore: update dependencies in mobile package.json - downgraded @react-native-community/datetimepicker from ^9.1.0 to 8.4.4 - updated expo from ~54.0.33 to ~54.0.36 - updated expo-updates from ~29.0.18 to ~29.0.19 

---

### 2026-08-04

- 21:56:49 | PersonalTracking
  → Refactor HabitHistoryScreen and related components for improved structure and functionality; add HabitLogHeaderComponent and update hooks for better state management. 

- 20:51:29 | TutorialVideo
  → Completed video 

- 05:25:08 | TutorialVideo
  → Config api 

---

### 2026-08-03

- 21:11:33 | Nguyenhao15
  → vault backup: 2026-08-03 21:11:33 

- 21:07:12 | TutorialVideo
  → Add movie fetching functionality and UI components - Implemented movie fetching from TMDB API with error handling. - Created HeaderApp, MovieCard, and SearchBar components for the UI. - Replaced ScrollView with FlatList for better performance and layout. 

- 05:42:24 | TutorialVideo
  → Init Project 

- 05:38:04 | movie_app_JSMT
  → Initilize Project 

- 05:36:59 | TutorialVideo
  → 

---

### 2026-08-02

- 21:37:44 | movie_app_JSMT
  → Initial commit Generated by create-expo-app 4.0.0. 

- 21:16:50 | mobile_movie_app_JSMT
  → Initial commit Generated by create-expo-app 4.0.0. 

- 17:08:47 | Nguyenhao15
  → vault backup: 2026-08-02 17:08:47 

- 17:05:38 | Nguyenhao15
  → vault backup: 2026-08-02 17:05:38 

- 17:00:25 | Nguyenhao15
  → vault backup: 2026-08-02 17:00:25 

- 16:02:56 | Nguyenhao15
  → vault backup: 2026-08-02 16:02:55 

- 15:52:48 | Nguyenhao15
  → vault backup: 2026-08-02 15:52:48 

- 11:53:46 | PersonalTracking
  → Implements pull sync and refines data models Implements the pull synchronization logic in the backend orchestrator to allow mobile clients to fetch incremental updates. Refactors authentication models by explicitly defining auditing fields and updates JSON property naming to ensure consistency across the synchronization layer. Enhances the mobile UI components using reactive observers to automatically update the display when the local database changes. Also refines the sync utility on the client side to match backend parameter naming and includes new tools for resetting or debugging the sync state. Implements pull sync and refines data models Adds pull synchronization logic to the backend orchestrator to enable incremental updates for mobile clients. Refines authentication models by explicitly defining auditing fields and standardizes JSON property naming to ensure consistency across the synchronization layer. Enhances mobile UI components using reactive observers to automatically reflect local database changes. Also updates synchronization utilities on the client side to align with backend parameter naming and includes new tools for debugging and resetting the sync state. Refactor data models and introduce service layer Relocate database access logic from model classes to dedicated service layers for better separation of concerns. Transition UI components to fetch data directly via services instead of relying on a monolithic initial data hook. Update model decorators to ensure correct data types for transaction dates and refine the mobile UI to handle empty states more consistently. 

- 10:57:30 | Nguyenhao15
  → vault backup: 2026-08-02 10:57:30 

- 10:37:56 | PersonalTracking
  → Implements pull sync and refines data models Implements the pull synchronization logic in the backend orchestrator to allow mobile clients to fetch incremental updates. Refactors authentication models by explicitly defining auditing fields and updates JSON property naming to ensure consistency across the synchronization layer. Enhances the mobile UI components using reactive observers to automatically update the display when the local database changes. Also refines the sync utility on the client side to match backend parameter naming and includes new tools for resetting or debugging the sync state. 

- 10:08:01 | Nguyenhao15
  → vault backup: 2026-08-02 10:08:01 

---

### 2026-08-01

- 22:14:00 | PersonalTracking
  → Implement local-first sync layer and guardrails Establishes a robust synchronization framework between the Spring Boot backend and WatermelonDB mobile client using a dual-ID strategy and soft-delete patterns. Adds comprehensive AI agent instructions and architectural guardrails to maintain cross-layer consistency for API contracts, DTO shapes, and date handling. Updates the persistence layer with sync-aware entities, repositories, and processors to support offline-first data orchestration. Integrates synchronization triggers and standardized model logic on the mobile client to ensure seamless data round-tripping. 

- 13:42:58 | Nguyenhao15
  → vault backup: 2026-08-01 13:42:58 

- 12:05:55 | PersonalTracking
  → Add sync layer implementation design spec Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 11:28:53 | PersonalTracking
  → Merge branch 'agents/cloud-first-to-local-first-migration' into feat--local-first # Conflicts: #	mobile/package-lock.json #	mobile/package.json #	mobile/src/database/index.native.ts #	mobile/src/database/migrations.ts #	mobile/src/database/schema.ts #	mobile/src/models/Wallet.ts 

- 11:22:54 | cloud-first-to-local-first-migration
  → fix: final code review fixes - remove orphaned fields and fix WatermelonDB associations - Remove orphaned uuid field from CategoryEntity (syncId already serves as sync identity) - Fix Wallet.ts associations: remove invented table names (transfers_as_source/destination) - Add @lazy destinationWallet getter to Transfer.ts (WatermelonDB single belongs_to limitation) - Remove stale RENAME COLUMN from v3 migration (column already created as wallet_name in v2) Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 11:14:06 | cloud-first-to-local-first-migration
  → feat(mobile): register all 8 WatermelonDB models in database instance Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 11:11:10 | cloud-first-to-local-first-migration
  → feat(mobile): add WatermelonDB models for all 8 entities Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 11:07:29 | cloud-first-to-local-first-migration
  → feat(mobile): add WatermelonDB schema v3 and migrations for all 8 tables Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 11:02:49 | cloud-first-to-local-first-migration
  → chore(mobile): install WatermelonDB, enable decorators for local-first Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 10:58:10 | cloud-first-to-local-first-migration
  → feat(sync): add SyncIdBackfillRunner to backfill sync_id on startup Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 10:52:44 | cloud-first-to-local-first-migration
  → feat(sync): add @SQLRestriction to all 8 entities; add color/icon to WalletEntity Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 10:46:38 | cloud-first-to-local-first-migration
  → feat(sync): add syncId and deletedAt to BaseAuditJpaModel with PrePersist guard Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 10:41:04 | PersonalTracking
  → docs: add cloud-to-local-first DB migration implementation plan Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 10:33:27 | PersonalTracking
  → docs: update migration spec - fix nullable strategy and PrePersist guard - syncId declared nullable=true (2-phase strategy for existing data) - Add SyncIdBackfillRunner for backfilling existing rows on startup - @PrePersist guards against overwriting client-supplied syncId - Use @SQLRestriction instead of deprecated @Where Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 10:25:34 | PersonalTracking
  → docs: add cloud-to-local-first DB migration design spec Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 09:37:51 | Nguyenhao15
  → vault backup: 2026-08-01 09:37:51 

- 09:06:18 | PersonalTracking
  → Integrate WatermelonDB for local persistence Adds WatermelonDB and Expo SQLite to enable offline-first data management within the mobile application. This includes the initial database schema, migrations, and model definitions. Updates the backend Category entity with a UUID field to facilitate more reliable data synchronization between the local and remote environments. Configures Babel and TypeScript to support decorators required by the new persistence layer and includes a test component to verify local CRUD operations. 

- 08:54:46 | Nguyenhao15
  → vault backup: 2026-08-01 08:54:46 

- 08:50:12 | Nguyenhao15
  → vault backup: 2026-08-01 08:50:12 

- 08:48:31 | Nguyenhao15
  → vault backup: 2026-08-01 08:48:31 

---

### 2026-07-30

- 22:55:58 | PersonalTracking
  → Re config database connection string 

- 22:26:42 | PersonalTracking
  → Adds habit customization and refactors UI components Introduces icon and color selection for habits to improve visual organization and personalization. Consolidates habit form logic into a reusable component for better maintainability across the creation and editing workflows. Enhances the habit tracking interface with dynamic styling based on user-selected themes. Includes backend support for new habit attributes and optimizes data fetching performance using Hibernate batch processing. 

---

### 2026-07-29

- 19:48:44 | PersonalTracking
  → Re config database connection string 

- 19:14:58 | Nguyenhao15
  → vault backup: 2026-07-29 19:14:58 

- 05:30:16 | PersonalTracking
  → feat(security): add null check for authentication in getCurrentUserDetails method feat(scheduler): specify timezone for daily habit log generation feat(habit): add iconName field to HabitEntity 

---

### 2026-07-28

- 20:58:51 | PersonalTracking
  → Enhances UI for habits, wallets, and balance cards Redesigns the home screen and habit tracking components to improve visual consistency and user interaction. Key improvements include: - Updates the Balance card with a new layout and a quick-action button to add expenses. - Refactors habit cards (Checkbox, Number, and Text) to provide unified styling and better touch interactions. - Converts the wallet list into a horizontal scrollable view featuring type-specific icons for improved clarity. - Adds habit log creation functionality directly within the history screen. - Adjusts the layout of the home screen to optimize the hierarchy of information. 

---

### 2026-07-27

- 22:25:59 | PersonalTracking
  → Formalize API contracts and date query standards Establishes cross-project guardrails to prevent API contract drift and ensure type parity between the backend and mobile layers. These changes mandate synchronized updates to DTO shapes and endpoint documentation. Enforces the use of local "YYYY-MM-DD" strings for all date-based queries to eliminate timezone-related shifting bugs. This standard is applied across API parameters, utility functions, and UI default values. Improves mobile reliability by introducing explicit mutation types and a mapping utility that composes minimal habit logs with full metadata. This ensures that UI components have the necessary attributes to render correctly regardless of nested DTO depth. Updates project instructions and regression checklists to require contract snapshot synchronization for any changes affecting shared endpoints. 

- 21:54:48 | PersonalTracking
  → Improve Add Habit Log modal UI and type safety Enhances the habit logging experience by adding scroll support to the modal, ensuring usability on smaller screens. Refines the layout styling and touch targets for better mobile accessibility. Includes improvements to type safety during log submission by replacing generic types with inferred ones and updates effect dependencies to ensure consistent state management. 

- 21:50:07 | PersonalTracking
  → refactor(habit-ui): improve AddHabitLogModal UI, use DatePickerComponent, accessibility 

- 21:47:38 | PersonalTracking
  → docs(habit): add implementation commit list and API example for POST /habit-logs 

- 21:46:28 | PersonalTracking
  → feat(habit-ui): add AddHabitLogModal and wire 'Thêm log' in Today's Habits 

- 21:42:30 | PersonalTracking
  → feat(habit): add createHabitLogAction and useCreateHabitLog hook Co-authored-by: nguyenhao <lynguyenhao15@gmail.com> 

- 21:38:14 | PersonalTracking
  → feat(api): add createHabitLog to habitApi Co-authored-by: Implementer <implementer@example.com> 

- 21:35:21 | PersonalTracking
  → feat(habit-logs): make createHabitLog idempotent and add tests Co-authored-by: nguyenhao15 <nguyenhao15@example.com> 

- 21:31:57 | PersonalTracking
  → fix(habit): restore primitive isActive and fix callsites; remove debug prints Co-authored-by: nguyenhao15 <nguyenhao15@users.noreply.github.com> 

- 21:17:27 | PersonalTracking
  → docs(sdd): add task-1 report for habit-log POST endpoint Co-authored-by: nguyenhao15 <nguyenhao15@example.com> 

- 21:16:11 | PersonalTracking
  → feat(habit-logs): add POST endpoint for creating habit logs Co-authored-by: nguyenhao15 <nguyenhao15@example.com> 

- 21:10:37 | PersonalTracking
  → chore(plans): add implementation plan for add-habit-log feature 

- 21:05:56 | PersonalTracking
  → docs(habit-tracker): align add-habit-log spec with .github instructions (mobile & demo) 

- 21:03:12 | PersonalTracking
  → docs(habit-tracker): add design spec for header 'Add habit log' and .agent guidance 

- 20:07:33 | PersonalTracking
  → fix: TypeScript fixes for modal, dashboard query mapping, loan logs props, and filter export 

- 20:00:00 | PersonalTracking
  → habits: audit/fix API usage and UI accessibility  FlatList+debounce improvements Changes: - actions: add getHabitByIdAction - hooks: add useGetHabitById - HabitEditModal & Edit screen: use hook instead of direct api call - HabitListSection: FlatList horizontal, EmptyPage, optimistic debounce for number increments - Number/Checkbox/Text habit cards: improved accessibility and larger tap targets - Forms: typed useForm with HabitInput Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

---

### 2026-07-26

- 22:29:15 | PersonalTracking
  → fix(habit-mobile): use mutateAsync for toggle active and surface errors Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 22:25:23 | PersonalTracking
  → feat(habit-mobile): edit via modal instead of navigation; add HabitEditModal Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 22:15:35 | PersonalTracking
  → fix(habit-mobile): accessibility & TSX fixes; hide endDate in Create Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 20:17:47 | PersonalTracking
  → feat: enhance habit tracking API and UI components - Updated habit API to include type definitions for responses and improved error handling. - Refactored habit history screen to utilize updated hooks and improve loading states. - Enhanced habits management screen with error handling and improved user feedback on actions. - Improved date selection component for better user experience on both iOS and Android. - Refactored habit list section to handle loading and error states more gracefully. - Updated habit log edit modal to include validation for numeric inputs. - Enhanced habit and habit log hooks for better data handling and caching. - Added comprehensive validation for habit schema to ensure data integrity. 

- 19:38:46 | PersonalTracking
  → docs: add agent rules, instructions, and habit tracker implementation plan 

- 19:38:25 | PersonalTracking
  → refactor(habit-tracker): use HabitScheduleService in HabitLogServiceImpl 

- 19:36:44 | PersonalTracking
  → feat(habit-tracker): integrate HabitTracker into home tab and add habit management & history screens 

- 19:35:54 | PersonalTracking
  → feat(habit-tracker): create Habit cards, date strip, and log edit modal UI components 

- 19:35:08 | PersonalTracking
  → feat(habit-tracker): add mobile API layer, schemas, and TanStack query hooks 

- 19:34:28 | PersonalTracking
  → feat(habit-tracker): add HabitLogScheduler for daily log auto-generation 

- 19:34:02 | PersonalTracking
  → feat(habit-tracker): update services, mappers, and controllers for habit and habit-log management 

- 19:32:43 | PersonalTracking
  → feat(habit-tracker): implement HabitScheduleService and custom queries in HabitLogRepository 

- 19:32:15 | PersonalTracking
  → feat(habit-tracker): refactor domain entities and DTOs for habit tracker 

- 16:27:53 | Nguyenhao15
  → vault backup: 2026-07-26 16:27:53 

- 16:20:47 | Nguyenhao15
  → vault backup: 2026-07-26 16:20:47 

- 16:18:38 | Nguyenhao15
  → vault backup: 2026-07-26 16:18:38 

- 16:16:54 | Nguyenhao15
  → vault backup: 2026-07-26 16:16:54 

- 16:11:24 | Nguyenhao15
  → vault backup: 2026-07-26 16:11:24 

- 16:07:42 | Nguyenhao15
  → vault backup: 2026-07-26 16:07:42 

- 10:48:06 | mindx
  → Refine loading states and UI layout consistency Improves user experience by replacing full-page loading modals with inline button loading states and disabled actions during processing. Enhances image performance with native lazy loading and centers loaders across the application for better visual consistency. Adjusts the PDF viewer dimensions and fixes navigation logic after item deletion to ensure a smoother workflow. 

---

### 2026-07-25

- 21:59:59 | mindx
  → Enhance security and refactor UI components Tightens rate limiting constraints on authentication endpoints and introduces a scheduled task to purge revoked refresh tokens for improved database hygiene. Refactors the complex Combobox component into specialized single and multi-select versions to increase maintainability and type safety. Refines UI layouts in the asset management module and removes unnecessary debug logs from both backend and frontend codebases. 

- 20:42:11 | mindx
  → refactor(combobox): remove chip rendering from MultiComboboxComponent 

- 20:41:51 | mindx
  → refactor(combobox): remove chip rendering from MultiComboboxComponent 

- 20:36:58 | mindx
  → fix(combobox): resolve excess property error, hook rule violation, and prop types 

- 20:34:34 | mindx
  → refactor(input-elements): update ComboboxComponent to route props to SingleComboboxComponent and MultiComboboxComponent 

- 20:33:23 | mindx
  → feat: create MultiComboboxComponent for multi-select functionality 

- 20:32:08 | mindx
  → feat(input-elements): create SingleComboboxComponent component 

- 17:59:20 | mindx
  → Refactor maintenance home page and pagination Improves the maintenance module's layout by implementing server-side pagination using a shared component. Simplifies navigation by removing the maintenance sub-menu and adding a direct creation button to the main screen. Adjusts container styling and overflow behavior to ensure a more consistent user experience across different screen sizes. 

- 16:42:54 | mindx
  → Enhances security and improves maintenance filtering Implements rate limiting on authentication endpoints to mitigate brute-force and DOS attacks. Refactors maintenance search functionality to use POST requests, enabling more complex multi-select filtering across statuses, categories, and locations. Updates core UI components to support better state management for multiple selections and customizable styling. Cleans up the security utility by removing legacy hashing implementations and unnecessary debug statements. 

- 13:49:51 | Nguyenhao15
  → vault backup: 2026-07-25 13:49:51 

- 13:41:41 | mindx
  → Implement Redis rate limiting and enhance security Introduces a custom rate-limiting mechanism using Redis to protect API endpoints from abuse and improve overall service stability. Strengthens authentication security by upgrading refresh token hashing to HMAC-SHA256 and enforcing audience validation for JWTs. Improves error handling by providing specific responses for rate limit violations and unauthorized access, while standardizing token expiration logic and cleaning up internal session management. 

- 09:45:35 | mindx
  → Enhances auth security, APIs, and refresh token handling Updates authentication endpoints to `/api/v1/auth` for improved API versioning. Enhances refresh token security by hashing tokens stored in the database while using raw tokens in HTTP-only cookies. Introduces standard JWT claims (issuer, audience, ID) for access tokens and refines JWT validation. Allows multiple concurrent sessions per user by removing the unique constraint on `staffId` in the `Session` model. Aligns frontend API calls and device ID header with backend changes, and refines the logout process. 

---

### 2026-07-24

- 23:17:58 | mindx
  → Implements secure refresh token rotation and client tracking Enhances refresh token security by introducing token rotation, where the old token is revoked and a new one is issued upon successful refresh. This helps mitigate token reuse attacks. Stores refresh tokens as SHA-256 hashes in the database rather than plain values, protecting against token exposure in the event of a data breach. Captures and stores client information including IP address, user agent, derived device name, and a unique device ID (provided by the frontend) with each session. This improves session logging and management capabilities. Integrates `uap-java` for robust user agent parsing and centralizes refresh token cookie management within the dedicated service. 

- 20:24:56 | mindx
  → Strengthens application security with new guides and features Adds a detailed security analysis and an implementation guide with actionable TODOs, outlining a structured approach to address identified vulnerabilities. This initial commit lays the groundwork for critical security improvements. Introduces configurable CSRF protection, including a new filter to expose the XSRF-TOKEN cookie and updates to Swagger and CORS configurations for proper client-side integration. Improves authentication filter's exception handling to prevent sensitive information leaks and ensure consistent error responses. A custom access denied handler is also added for better error messages. Prepares for enhanced refresh token management by updating the Session model to support device IDs, revocation status, IP, and user-agent. The frontend is updated to fetch the CSRF token. 

---

### 2026-07-23

- 20:59:52 | Nguyenhao15
  → vault backup: 2026-07-23 20:59:52 

- 20:38:28 | Nguyenhao15
  → vault backup: 2026-07-23 20:38:28 

- 20:03:45 | Nguyenhao15
  → vault backup: 2026-07-23 20:03:44 

- 19:38:01 | Nguyenhao15
  → vault backup: 2026-07-23 19:38:00 

---

### 2026-07-22

- 22:49:34 | Nguyenhao15
  → vault backup: 2026-07-22 22:49:34 

- 22:34:01 | mindx
  → Adds maintenance summary statistics to dashboard Refactors the `StatCard` component to enforce a standardized visual style, removing the need for external `className` props. Updates the maintenance API to include a new endpoint for fetching dashboard summary status and refines the filter input types for improved clarity and type safety. Introduces a new React Query hook (`useGetStatCard`) to efficiently fetch these statistics. Integrates the fetched summary data into the Maintenance `HomePage`, displaying key metrics using the standardized `StatCard` components. 

- 22:23:48 | mindx
  → Refactor maintenance UI and update global theme Updates the global color palette and theme variables to support a more robust design system and improved dark mode. Refactors the maintenance dashboard by replacing the legacy home component with a new main screen that better handles loading and error states. Adds a new API method for fetching maintenance statistics and removes unused imports in shared components. 

- 06:10:40 | mindx
  → feat(maintenance): add maintenance summary status endpoint and related DTOs 

---

### 2026-07-20

- 21:33:04 | Nguyenhao15
  → vault backup: 2026-07-20 21:33:04 

- 21:32:14 | mindx
  → feat(maintenance): enhance UI components and layout for better user experience 

- 21:24:26 | Nguyenhao15
  → vault backup: 2026-07-20 21:24:26 

- 19:52:37 | mindx
  → Delete tiptap library 

---

### 2026-07-19

- 15:49:48 | mindx
  → feat(maintenance): enhance maintenance API and UI components - Implement global exception handling in MyGlobalExceptionHandler. - Update MaintenanceController to use @Valid for request validation. - Modify MaintenanceServiceImpl to log content during response preparation. - Add maintenance data schema in maintenancesSchema.json. - Update package.json and package-lock.json to include 'qs' library. - Refactor maintenanceApi to use query string serialization for GET requests. - Improve MaintenanceCard and MaintenanceList components for better readability. - Revamp HomePage to utilize useGetMaintenances hook for data fetching. - Adjust MaintanceRoutes to correctly import HomePage. - Clean up unused code in sale-const and filterWithPagination. 

- 15:35:36 | mindx
  → fix(maintenance): remove typo file MaintanceList.tsx

Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 15:24:50 | mindx
  → feat(maintenance): add maintenance list components Adds HomePage, MaintenanceList, MaintenanceCard, types, and index Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 14:00:22 | Nguyenhao15
  → vault backup: 2026-07-19 14:00:22 

- 13:59:10 | Nguyenhao15
  → vault backup: 2026-07-19 13:59:10 

- 10:03:22 | mindx
  → feat: Implement TanStack Query conventions and restructure business module - Added SKILL.md to enforce TanStack Query conventions including strict data flow architecture, query key namespaces, and cache invalidation rules. - Updated App.tsx to reflect new route structure for SaleRoute. - Refactored SideMenu and NavMenu components for better organization and styling. - Created new constants and pages for the business module including BusinessHomePage and CreateNewContractPage. - Developed ContractForm and ContractLedger components for contract management. - Introduced validation schema for contract creation using Zod. - Removed deprecated sale-space components and routes to streamline the codebase. 

---

### 2026-07-18

- 21:21:27 | mindx
  → fix(sale-space): resolve zod coercion bug and rename component directory to components 

- 21:17:56 | mindx
  → refactor(sale-space): simplify onSubmit contract creation to keep line count under 160 lines 

- 21:16:37 | mindx
  → refactor: extract ContractLedger component from ContractForm to satisfy line length constraint 

- 21:14:26 | mindx
  → refactor(sale-space): rewrite ContractForm using reusable input elements with spacious design and navigation 

- 21:12:40 | mindx
  → feat: refactor currency, paymentCycle, and bu fields to use SingleComboboxComponent 

- 21:11:19 | mindx
  → refactor(sale-space): replace raw date inputs with DatePickerComponent in ContractForm 

- 21:09:02 | mindx
  → refactor: replace raw inputs in ContractForm with TextInputField 

- 20:55:12 | mindx
  → fix(contract-form): flatten nested grids, align validation messages, and use text-destructive color 

- 20:51:52 | mindx
  → fix(sale-space): address task 3 review findings for ContractForm layout and styling 

- 20:49:51 | mindx
  → feat(sale-space): implement ContractForm UI with local mock ledger and styling compliance 

- 20:47:31 | mindx
  → feat(sale-space): add zod validation schema for contract creation 

- 20:46:02 | mindx
  → feat(sale-space): define contract types and initial dummy data 

- 19:35:25 | Nguyenhao15
  → vault backup: 2026-07-18 19:35:25 

- 18:24:38 | Nguyenhao15
  → vault backup: 2026-07-18 18:24:38 

- 16:15:46 | Nguyenhao15
  → vault backup: 2026-07-18 16:15:46 

- 16:04:30 | Nguyenhao15
  → vault backup: 2026-07-18 16:04:30 

- 15:08:30 | mindx
  → feat: add StitchGen components and mock data for admin module management - Implemented StitchGenActivityTimelineCard for displaying recent activities. - Created StitchGenHealthMetrics for visualizing health metrics. - Developed StitchGenRecordEditorCard for editing records with form handling. - Added StitchGenRecordsTableCard for displaying records in a table format with search functionality. - Introduced StitchGenSidebar for module navigation. - Built StitchGenTopBar for displaying the application title and status indicators. - Added mock data for admin modules, including tags, users, and workflows. - Established theme tokens for light and dark modes. - Created a custom hook useTheme for managing theme state. - Defined types for admin modules, records, fields, and metrics. 

- 15:04:06 | mindx
  → Adds Microsoft Graph integration with OAuth2 support and refactors asset management components 

- 14:51:01 | Nguyenhao15
  → vault backup: 2026-07-18 14:51:01 

- 14:47:56 | Nguyenhao15
  → vault backup: 2026-07-18 14:47:56 

- 12:04:09 | Nguyenhao15
  → vault backup: 2026-07-18 12:04:09 

- 12:01:47 | Nguyenhao15
  → vault backup: 2026-07-18 12:01:47 

- 11:42:37 | Nguyenhao15
  → vault backup: 2026-07-18 11:42:37 

- 11:36:27 | Nguyenhao15
  → vault backup: 2026-07-18 11:36:27 

- 11:34:16 | Nguyenhao15
  → vault backup: 2026-07-18 11:34:16 

---

### 2026-07-17

- 22:47:40 | Nguyenhao15
  → vault backup: 2026-07-17 22:47:40 

- 22:34:07 | Nguyenhao15
  → vault backup: 2026-07-17 22:34:07 

---

### 2026-07-16

- 19:28:12 | Nguyenhao15
  → vault backup: 2026-07-16 19:28:12 

---

### 2026-07-15

- 22:05:11 | Nguyenhao15
  → vault backup: 2026-07-15 22:05:11 

- 22:02:41 | Nguyenhao15
  → vault backup: 2026-07-15 22:02:41 

---

### 2026-07-14

- 23:15:07 | Nguyenhao15
  → vault backup: 2026-07-14 23:15:07 

- 23:05:07 | Nguyenhao15
  → vault backup: 2026-07-14 23:05:07 

---

### 2026-07-12

- 15:51:44 | Nguyenhao15
  → vault backup: 2026-07-12 15:51:44 

- 15:46:44 | Nguyenhao15
  → vault backup: 2026-07-12 15:46:44 

- 15:41:44 | Nguyenhao15
  → vault backup: 2026-07-12 15:41:44 

- 15:36:43 | Nguyenhao15
  → vault backup: 2026-07-12 15:36:43 

- 15:31:42 | Nguyenhao15
  → vault backup: 2026-07-12 15:31:42 

- 15:26:42 | Nguyenhao15
  → vault backup: 2026-07-12 15:26:42 

- 15:21:42 | Nguyenhao15
  → vault backup: 2026-07-12 15:21:42 

- 09:55:54 | Nguyenhao15
  → vault backup: 2026-07-12 09:55:54 

- 09:50:52 | Nguyenhao15
  → vault backup: 2026-07-12 09:50:52 

- 09:45:51 | Nguyenhao15
  → vault backup: 2026-07-12 09:45:51 

- 09:40:50 | Nguyenhao15
  → vault backup: 2026-07-12 09:40:50 

- 08:51:18 | Nguyenhao15
  → vault backup: 2026-07-12 08:51:18 

- 08:46:18 | Nguyenhao15
  → vault backup: 2026-07-12 08:46:18 

- 08:41:17 | Nguyenhao15
  → vault backup: 2026-07-12 08:41:17 

- 08:36:17 | Nguyenhao15
  → vault backup: 2026-07-12 08:36:17 

- 08:11:16 | Nguyenhao15
  → vault backup: 2026-07-12 08:11:16 

- 08:06:16 | Nguyenhao15
  → vault backup: 2026-07-12 08:06:16 

- 07:56:16 | Nguyenhao15
  → vault backup: 2026-07-12 07:56:16 

---

### 2026-07-11

- 22:25:30 | Nguyenhao15
  → vault backup: 2026-07-11 22:25:30 

- 22:02:48 | Nguyenhao15
  → vault backup: 2026-07-11 22:02:48 

- 19:45:34 | Nguyenhao15
  → vault backup: 2026-07-11 19:45:33 

- 13:06:09 | Nguyenhao15
  → vault backup: 2026-07-11 13:06:08 

- 12:00:28 | Nguyenhao15
  → vault backup: 2026-07-11 12:00:27 

- 08:23:58 | Nguyenhao15
  → vault backup: 2026-07-11 08:23:58 

- 08:14:57 | Nguyenhao15
  → vault backup: 2026-07-11 08:14:57 

---

### 2026-07-10

- 20:08:41 | Nguyenhao15
  → vault backup: 2026-07-10 20:08:41 

---

### 2026-07-09

- 21:29:00 | Nguyenhao15
  → vault backup: 2026-07-09 21:29:00 

- 05:43:41 | Nguyenhao15
  → vault backup: 2026-07-09 05:43:41 

---

### 2026-07-08

- 20:35:13 | Nguyenhao15
  → vault backup: 2026-07-08 20:35:13 

- 20:26:33 | PersonalTracking
  → Fix bug update transactions 

---

### 2026-07-07

- 20:15:20 | Nguyenhao15
  → vault backup: 2026-07-07 20:15:19 

---

### 2026-07-06

- 06:21:25 | PersonalTracking
  → Fix bud update transactions 

- 05:14:36 | PersonalTracking
  → feat: update expense projection logic; refine isActive condition to ensure accurate category status 

---

### 2026-07-05

- 22:41:21 | PersonalTracking
  → feat: implement analytics feature; add analytics API, hooks, and components for pending planned expenses 

- 21:16:51 | PersonalTracking
  → feat: implement analytics feature; add AnalyticController, ExpenseProjectionService, and related DTOs for current month projections 

- 14:33:24 | PersonalTracking
  → feat: remove console logs and clean up unused components; enhance code readability and maintainability 

- 14:10:27 | PersonalTracking
  → feat: implement category breakdown enhancements; add getAllMyCategories method, new API endpoint for all category details, and refactor dashboard components for improved data handling 

- 13:06:37 | PersonalTracking
  → feat: enhance category breakdown and reporting; add parentId to CategoryMinimalField, isInCome to CategoryBreakdownDto, and implement new CategoryBreakdownCard and CombinedBarLineChart components 

- 10:46:24 | PersonalTracking
  → feat: add category breakdown functionality; implement new API endpoint, service methods, and UI components for category expense analysis 

- 09:19:21 | PersonalTracking
  → feat: refactor transaction report handling; integrate TransactionFilterDto for improved filtering and update related components 

- 00:31:08 | PersonalTracking
  → feat: update transaction and category handling; add excludeFromReport field, enhance filtering options, and improve UI components 

---

### 2026-07-04

- 23:12:31 | PersonalTracking
  → feat: add excludeFromReport field to category DTOs and entity; update related service logic 

- 22:17:15 | PersonalTracking
  → feat: add functionality to retrieve debt transaction records by debt ID; update related components and services 

- 21:37:17 | PersonalTracking
  → feat: enhance UI components and improve transaction handling; add keyboard persistence and update validation schema 

---

### 2026-07-03

- 21:30:55 | PersonalTracking
  → feat: update DebtServiceImpl to set debt completion status; add original amount to DebtTransactionRequest; clean up TransferServiceImpl by removing debug prints 

- 20:53:10 | PersonalTracking
  → fix: handle null rows in Excel import for debts and transfers; update tag value in form elements; add console logs for debugging 

---

### 2026-07-02

- 22:18:42 | PersonalTracking
  → feat: add Excel import functionality for debts, debt transactions, and transfers; enhance category selection with transaction type 

---

### 2026-07-01

- 22:08:44 | PersonalTracking
  → Refactor code structure for improved readability and maintainability 

---

### 2026-06-30

- 22:28:25 | PersonalTracking
  → feat: enhance category and wallet components with search functionality, optional props, and improved UI elements 

- 21:59:07 | PersonalTracking
  → feat: update wallet sorting order, enhance transaction components with date formatting, and add modal for transaction updates 

- 21:42:45 | Nguyenhao15
  → vault backup: 2026-06-30 21:42:45 

- 21:18:11 | PersonalTracking
  → feat: update app configuration, add logo, and enhance wallet schema validation 

---

### 2026-06-29

- 05:43:32 | PersonalTracking
  → Fix return data after import 

- 05:43:00 | PersonalTracking
  → Fix return data after import 

- 05:25:28 | Nguyenhao15
  → vault backup: 2026-06-29 05:25:28 

---

### 2026-06-28

- 23:41:54 | PersonalTracking
  → feat: update bundle identifier, add EAS configuration, and enhance input components with currency support 

- 22:16:08 | PersonalTracking
  → feat: add Excel import functionality for categories and transactions, refactor related services and DTOs 

- 19:15:46 | PersonalTracking
  → feat: implement AppUtils for cell value extraction and refactor TransactionServiceImpl and WalletServiceImpl to use AppUtils 

- 18:54:30 | PersonalTracking
  → chore: add .superpowers to .gitignore 

- 18:44:12 | PersonalTracking
  → fix(debt-transaction): fix wallet balance inconsistency and add transactional boundaries 

- 18:42:01 | PersonalTracking
  → fix(debt): fix incorrect null fallback for amount and wallet ID in updateDebtTransaction 

- 18:39:20 | PersonalTracking
  → fix(debt): fix amount calculation and null safety in debt transaction service 

- 18:37:36 | PersonalTracking
  → feat: migrate debt transaction entity, dtos, and service to BigDecimal 

- 18:34:59 | PersonalTracking
  → feat: migrate debt entity, dtos, and service to BigDecimal 

- 18:32:10 | PersonalTracking
  → fix(transfer): implement BigDecimal null-safety in TransferServiceImpl 

- 18:30:29 | PersonalTracking
  → feat: migrate transfer entity, dtos, and service to BigDecimal 

- 18:28:23 | PersonalTracking
  → docs: update Task 2 report with review feedback fixes 

- 18:28:05 | PersonalTracking
  → fix(transaction): prevent NPE in updateWalletByTransaction when parameters are null 

- 18:26:31 | PersonalTracking
  → fix(transaction): prevent NPE in deleteTransactionById when inCome is null 

- 18:24:17 | PersonalTracking
  → fix(transaction): prevent NPE on nullable Boolean inCome field in stream filters 

- 18:22:10 | PersonalTracking
  → fix: resolve NPE issues in TransactionServiceImpl and TransactionReportServiceImpl stream reduction and update task-2 report 

- 18:19:25 | PersonalTracking
  → fix(transaction): prevent Excel import resource leaks and implement null-safe cell checks 

- 18:17:04 | PersonalTracking
  → fix: adapt debt and transfer wallet balance updates to BigDecimal 

- 18:16:51 | PersonalTracking
  → feat: migrate transaction entity, dtos, and service to BigDecimal 

- 18:13:27 | PersonalTracking
  → fix: skip empty wallet names on import and prevent NPE in updateWalletBalance 

- 18:11:15 | PersonalTracking
  → fix: set ownerId to current user ID during Excel wallet import 

- 18:08:54 | PersonalTracking
  → fix: resolve wallet controller and service compilation, resource leak, and null safety issues 

- 18:04:39 | PersonalTracking
  → feat: migrate wallet service and implementation balance fields to BigDecimal 

- 18:02:23 | PersonalTracking
  → docs: add implementation plan for Long to BigDecimal migration 

- 18:01:05 | PersonalTracking
  → docs: add design spec for Long to BigDecimal migration 

---

### 2026-06-27

- 23:18:07 | PersonalTracking
  → refactor: update BaseModal and related components for improved layout and functionality; adjust labels in CategoryFormElements and WalletFormElements 

- 21:47:32 | PersonalTracking
  → feat: update category retrieval methods to include type parameter and refactor related components 

- 21:41:04 | PersonalTracking
  → refactor: add fullscreen/showHeader options to BaseModal, restore gestures for card mode, and update usages 

- 21:37:01 | PersonalTracking
  → refactor: update BaseModal to occupy full screen and add header back button 

- 18:31:08 | PersonalTracking
  → feat: enhance CategoryList and DataRowCard components to support nested sub-items and improve tab switching logic 

- 17:35:08 | Nguyenhao15
  → vault backup: 2026-06-27 17:35:08 

- 17:30:24 | 
  → 

- 17:09:33 | Nguyenhao15
  → vault backup: 2026-06-27 17:09:33 

- 17:06:21 | PersonalTracking
  → Add Health check controller 

- 17:04:41 | PersonalTracking
  → Add Health check controller 

- 17:04:33 | Nguyenhao15
  → vault backup: 2026-06-27 17:04:33 

- 15:42:40 | Nguyenhao15
  → vault backup: 2026-06-27 15:42:40 

- 15:31:28 | PersonalTracking
  → add check out to prod 

- 15:31:22 | Nguyenhao15
  → vault backup: 2026-06-27 15:31:22 

- 15:29:00 | PersonalTracking
  → feat: add GitHub Actions workflow for deploying Spring Boot backend to production; include steps for syncing code and managing Docker containers 

- 15:26:20 | Nguyenhao15
  → vault backup: 2026-06-27 15:26:20 

- 15:21:18 | Nguyenhao15
  → vault backup: 2026-06-27 15:21:18 

- 15:16:17 | Nguyenhao15
  → vault backup: 2026-06-27 15:16:17 

- 15:11:17 | Nguyenhao15
  → vault backup: 2026-06-27 15:11:17 

- 15:06:15 | Nguyenhao15
  → vault backup: 2026-06-27 15:06:15 

- 14:56:13 | Nguyenhao15
  → vault backup: 2026-06-27 14:56:13 

- 14:51:11 | Nguyenhao15
  → vault backup: 2026-06-27 14:51:11 

- 14:46:09 | Nguyenhao15
  → vault backup: 2026-06-27 14:46:09 

- 14:41:07 | Nguyenhao15
  → vault backup: 2026-06-27 14:41:07 

- 14:36:07 | Nguyenhao15
  → vault backup: 2026-06-27 14:36:07 

- 14:28:59 | Nguyenhao15
  → vault backup: 2026-06-27 14:28:59 

- 14:13:53 | Nguyenhao15
  → vault backup: 2026-06-27 14:13:52 

- 14:08:50 | Nguyenhao15
  → vault backup: 2026-06-27 14:08:50 

- 14:03:48 | Nguyenhao15
  → vault backup: 2026-06-27 14:03:48 

- 13:58:47 | Nguyenhao15
  → vault backup: 2026-06-27 13:58:46 

- 13:53:45 | Nguyenhao15
  → vault backup: 2026-06-27 13:53:44 

- 13:48:43 | Nguyenhao15
  → vault backup: 2026-06-27 13:48:43 

- 13:43:42 | Nguyenhao15
  → vault backup: 2026-06-27 13:43:42 

- 13:38:41 | Nguyenhao15
  → vault backup: 2026-06-27 13:38:40 

- 13:33:39 | Nguyenhao15
  → vault backup: 2026-06-27 13:33:38 

- 13:28:37 | Nguyenhao15
  → vault backup: 2026-06-27 13:28:36 

- 13:23:35 | Nguyenhao15
  → vault backup: 2026-06-27 13:23:35 

- 13:18:35 | Nguyenhao15
  → vault backup: 2026-06-27 13:18:35 

- 13:13:35 | Nguyenhao15
  → vault backup: 2026-06-27 13:13:34 

- 13:08:33 | Nguyenhao15
  → vault backup: 2026-06-27 13:08:33 

- 13:03:33 | Nguyenhao15
  → vault backup: 2026-06-27 13:03:32 

- 12:58:31 | Nguyenhao15
  → vault backup: 2026-06-27 12:58:31 

- 12:48:29 | Nguyenhao15
  → vault backup: 2026-06-27 12:48:28 

- 12:31:31 | Nguyenhao15
  → vault backup: 2026-06-27 12:31:30 

- 12:26:29 | Nguyenhao15
  → vault backup: 2026-06-27 12:26:29 

- 12:21:29 | Nguyenhao15
  → vault backup: 2026-06-27 12:21:28 

- 12:16:27 | Nguyenhao15
  → vault backup: 2026-06-27 12:16:27 

- 12:11:27 | Nguyenhao15
  → vault backup: 2026-06-27 12:11:26 

- 12:06:25 | Nguyenhao15
  → vault backup: 2026-06-27 12:06:24 

- 12:01:23 | Nguyenhao15
  → vault backup: 2026-06-27 12:01:22 

- 11:56:21 | Nguyenhao15
  → vault backup: 2026-06-27 11:56:21 

- 11:51:21 | Nguyenhao15
  → vault backup: 2026-06-27 11:51:20 

- 11:46:19 | Nguyenhao15
  → vault backup: 2026-06-27 11:46:18 

- 11:41:17 | Nguyenhao15
  → vault backup: 2026-06-27 11:41:16 

- 11:36:15 | Nguyenhao15
  → vault backup: 2026-06-27 11:36:15 

- 11:31:13 | Nguyenhao15
  → vault backup: 2026-06-27 11:31:13 

- 11:26:11 | Nguyenhao15
  → vault backup: 2026-06-27 11:26:11 

- 11:21:09 | Nguyenhao15
  → vault backup: 2026-06-27 11:21:09 

- 11:16:07 | Nguyenhao15
  → vault backup: 2026-06-27 11:16:07 

- 11:11:07 | Nguyenhao15
  → vault backup: 2026-06-27 11:11:07 

- 11:06:07 | Nguyenhao15
  → vault backup: 2026-06-27 11:06:07 

- 11:01:05 | Nguyenhao15
  → vault backup: 2026-06-27 11:01:05 

- 10:56:05 | Nguyenhao15
  → vault backup: 2026-06-27 10:56:05 

- 10:51:03 | Nguyenhao15
  → vault backup: 2026-06-27 10:51:03 

- 10:46:01 | Nguyenhao15
  → vault backup: 2026-06-27 10:46:01 

- 10:41:01 | Nguyenhao15
  → vault backup: 2026-06-27 10:41:01 

- 10:36:00 | Nguyenhao15
  → vault backup: 2026-06-27 10:36:00 

- 10:31:00 | Nguyenhao15
  → vault backup: 2026-06-27 10:31:00 

- 10:26:00 | Nguyenhao15
  → vault backup: 2026-06-27 10:26:00 

- 10:20:58 | Nguyenhao15
  → vault backup: 2026-06-27 10:20:58 

- 10:15:56 | Nguyenhao15
  → vault backup: 2026-06-27 10:15:56 

- 10:10:56 | Nguyenhao15
  → vault backup: 2026-06-27 10:10:56 

- 10:05:54 | Nguyenhao15
  → vault backup: 2026-06-27 10:05:54 

- 10:00:54 | Nguyenhao15
  → vault backup: 2026-06-27 10:00:54 

- 09:55:52 | Nguyenhao15
  → vault backup: 2026-06-27 09:55:52 

- 09:50:50 | Nguyenhao15
  → vault backup: 2026-06-27 09:50:50 

- 09:45:48 | Nguyenhao15
  → vault backup: 2026-06-27 09:45:47 

- 09:40:46 | Nguyenhao15
  → vault backup: 2026-06-27 09:40:45 

- 09:35:44 | Nguyenhao15
  → vault backup: 2026-06-27 09:35:44 

- 09:30:44 | Nguyenhao15
  → vault backup: 2026-06-27 09:30:43 

- 09:25:42 | Nguyenhao15
  → vault backup: 2026-06-27 09:25:41 

- 09:20:40 | Nguyenhao15
  → vault backup: 2026-06-27 09:20:40 

- 09:15:40 | Nguyenhao15
  → vault backup: 2026-06-27 09:15:39 

- 09:10:38 | Nguyenhao15
  → vault backup: 2026-06-27 09:10:38 

- 09:05:38 | Nguyenhao15
  → vault backup: 2026-06-27 09:05:37 

- 09:00:36 | Nguyenhao15
  → vault backup: 2026-06-27 09:00:35 

- 08:55:34 | Nguyenhao15
  → vault backup: 2026-06-27 08:55:34 

- 08:50:34 | Nguyenhao15
  → vault backup: 2026-06-27 08:50:33 

- 08:45:32 | Nguyenhao15
  → vault backup: 2026-06-27 08:45:32 

- 08:40:32 | Nguyenhao15
  → vault backup: 2026-06-27 08:40:31 

- 08:35:30 | Nguyenhao15
  → vault backup: 2026-06-27 08:35:30 

- 08:30:30 | Nguyenhao15
  → vault backup: 2026-06-27 08:30:29 

- 08:25:56 | PersonalTracking
  → Add Dockerfile 

- 08:25:28 | Nguyenhao15
  → vault backup: 2026-06-27 08:25:27 

- 08:20:26 | Nguyenhao15
  → vault backup: 2026-06-27 08:20:25 

- 08:15:24 | Nguyenhao15
  → vault backup: 2026-06-27 08:15:23 

- 08:10:22 | Nguyenhao15
  → vault backup: 2026-06-27 08:10:22 

- 08:05:21 | Nguyenhao15
  → vault backup: 2026-06-27 08:05:21 

- 08:00:19 | Nguyenhao15
  → vault backup: 2026-06-27 08:00:19 

- 07:55:18 | Nguyenhao15
  → vault backup: 2026-06-27 07:55:18 

- 07:50:18 | Nguyenhao15
  → vault backup: 2026-06-27 07:50:18 

- 07:39:04 | Nguyenhao15
  → vault backup: 2026-06-27 07:39:04 

- 05:51:07 | Nguyenhao15
  → vault backup: 2026-06-27 05:51:07 

- 03:00:51 | Nguyenhao15
  → vault backup: 2026-06-27 03:00:51 

- 00:49:54 | Nguyenhao15
  → vault backup: 2026-06-27 00:49:54 

---

### 2026-06-26

- 23:05:15 | Nguyenhao15
  → vault backup: 2026-06-26 23:05:15 

- 23:00:15 | Nguyenhao15
  → vault backup: 2026-06-26 23:00:15 

- 22:55:14 | Nguyenhao15
  → vault backup: 2026-06-26 22:55:14 

- 22:50:14 | Nguyenhao15
  → vault backup: 2026-06-26 22:50:14 

- 22:45:13 | Nguyenhao15
  → vault backup: 2026-06-26 22:45:13 

- 21:03:04 | Nguyenhao15
  → vault backup: 2026-06-26 21:03:04 

- 19:37:42 | Nguyenhao15
  → vault backup: 2026-06-26 19:37:41 

- 05:31:43 | Nguyenhao15
  → vault backup: 2026-06-26 05:31:42 

---

### 2026-06-24

- 21:29:13 | PersonalTracking
  → feat: implement HabitLog module with controller, service, repository, DTOs, and mapper; add CRUD operations for habit logs 

- 20:09:45 | PersonalTracking
  → feat: add deleteHabit endpoint to HabitController; update HabitInfoRecord frequencyConfig field; enhance getHabit and updateHabit methods in HabitServiceImpl with security checks 

- 19:56:37 | PersonalTracking
  → feat: implement HabitController, HabitService, and HabitMapper for Habit Tracker module; add HabitRequest and HabitInfoRecord DTOs with isActive field 

- 05:35:54 | PersonalTracking
  → feat: add HabitLogEntity, HabitInfoRecord, HabitRequest, HabitEntity, HabitMapper, HabitService, HabitLogRepository, and HabitRepository classes for Habit Tracker module 

---

### 2026-06-23

- 00:40:38 | PersonalTracking
  → feat: refactor CategoryList and WalletList components to use DataRowCard and FlatList for improved UI and performance; add EmptyPage for empty states 

---

### 2026-06-22

- 05:32:16 | PersonalTracking
  → feat: add ServicesLayout, CategoriesScreen, DebtsScreen, and WalletsScreen components with navigation and UI enhancements 

- 05:10:26 | PersonalTracking
  → fix: resolve final code reviewer findings on cache sync, name validation, and text wrapping 

- 05:07:16 | PersonalTracking
  → feat: integrate Wallet and Category lists/forms into Profile ServiceComponents 

- 05:06:31 | PersonalTracking
  → fix(category): fix isParent assignment order in createCategory 

- 05:04:43 | PersonalTracking
  → fix(category): resolve review findings on Category Management UI and backend parent calculation 

- 05:00:33 | PersonalTracking
  → feat: implement CategoryList and edit features for CategoryForm 

- 04:58:22 | PersonalTracking
  → fix(wallet): resolve review findings on Wallet Management UI 

---

### 2026-06-21

- 22:17:19 | PersonalTracking
  → feat: implement WalletList and edit mode for WalletForm 

- 22:15:13 | PersonalTracking
  → docs: update task-2-report.md for session 4 timezone fix 

- 22:15:07 | PersonalTracking
  → Fix timezone shift bug in formatDate helper by using parseLocalDate 

- 22:13:54 | PersonalTracking
  → docs: update task 2 report with cache update fix details 

- 22:13:46 | PersonalTracking
  → fix(mobile): use server response to update cache in useCreateWallet 

- 22:11:20 | PersonalTracking
  → docs: update task-2-report with fixer subagent resolutions 

- 22:11:11 | PersonalTracking
  → fix: resolve timezone and type quality findings in transaction filtering and hooks 

- 22:07:55 | PersonalTracking
  → docs: update task 2 report with fixer findings resolutions 

- 22:07:47 | PersonalTracking
  → fix: resolve date state type inconsistencies, preset selector failures, and replace any types 

- 22:04:39 | PersonalTracking
  → feat: add update API endpoints and React Query mutation hooks 

- 22:04:37 | PersonalTracking
  → fix: resolve TypeScript compiler errors in filter components 

- 22:02:46 | PersonalTracking
  → backend: add isActive field to WalletSummaryInfo record 

- 22:01:42 | PersonalTracking
  → docs: add implementation plan for profile wallet and category management 

- 22:00:26 | PersonalTracking
  → docs: add design spec for profile wallet and category management 

- 21:50:36 | PersonalTracking
  → docs: add design spec for profile navigation 

- 21:38:13 | PersonalTracking
  → feat: implement date range filtering and enhance filter modals with improved UI and functionality refactor: streamline filter transaction components and improve state management fix: resolve issues with modal visibility and apply date range logic 

- 20:57:17 | PersonalTracking
  → feat: enhance dashboard and profile components with new summary cards and service features 

- 19:52:58 | PersonalTracking
  → refactor: remove unused ReportScreen component and related imports 

- 19:49:29 | PersonalTracking
  → fix: resolve code review findings and TypeScript compile errors 

- 19:44:22 | PersonalTracking
  → fix: resolve timezone shift bug in getStartOfWeek helper 

- 19:43:21 | PersonalTracking
  → feat(frontend): implement summary statistics dashboard screen 

- 19:41:40 | PersonalTracking
  → fix(backend): prevent division by zero in report service 

- 19:40:20 | PersonalTracking
  → docs: add implementation plan for personal finance dashboard 

- 19:34:14 | PersonalTracking
  → docs: add design spec for personal finance dashboard 

- 18:12:34 | PersonalTracking
  → feat: Implement transaction report feature with backend and frontend integration 

- 11:58:57 | PersonalTracking
  → feat: Add CategoryFilterModal and integrate category filtering into transaction component 

- 10:36:47 | PersonalTracking
  → feat: Refactor transaction retrieval to use TransactionFilterDto for enhanced filtering options 

---

### 2026-06-20

- 21:24:42 | PersonalTracking
  → feat: Update transaction filtering to use string dates and enhance date handling in components 

- 16:26:36 | PersonalTracking
  → Refactor user model constructors, enhance debt info record, and improve debt transaction handling - Updated Users model constructors to correctly assign username from parameters. - Added remainAmount and isDone fields to DebtInfoRecord for better debt tracking. - Enhanced DebtServiceImpl to mark debts as done when remainAmount is zero. - Modified DebtTransactionServiceImpl to associate wallet and debt entities during transaction creation. - Introduced DebtFormFields component to streamline debt transaction form handling. - Updated DebtSelectComponent to filter active debts based on isDone status. - Refactored DebtTransactionForm to utilize new DebtFormFields and improve form management. - Created useDebtTransactionForm hook for better form state management and validation. - Enhanced DatePickerRow and DateRangeFilterModal for improved UI/UX with shadows and styling. - Updated FilterChip and FilterChipBar components for better filter management and UI consistency. - Refactored TagFilterModal and WalletFilterModal to support multiple tag selections and improved styling. - Adjusted types to support multiple transaction types in filters. 

---

### 2026-06-19

- 22:19:09 | Nguyenhao15
  → vault backup: 2026-06-19 22:19:09 

- 22:01:27 | PersonalTracking
  → feat: Add FilterChip component for transaction filtering UI refactor: Update FilterChipBar to utilize FilterChip for better code organization and maintainability fix: Enhance TagFilterModal and WalletFilterModal with haptic feedback on selection feat: Implement LoanContainer for managing loan creation and repayment with animated tab transitions refactor: Streamline LoanForm and LoanList components for improved readability and structure chore: Add new API endpoint for debt transactions and create corresponding hook for data handling docs: Create design documentation for Personal Tracking app outlining visual design and core modules docs: Add detailed instructions for AI agents on React Native development best practices feat: Introduce debtTransactionSchema for validating debt transaction inputs 

---

### 2026-06-18

- 22:55:26 | PersonalTracking
  → feat: implement filter transaction component with date, wallet, and tag filtering; add corresponding modals and types 

- 22:20:49 | agents-improve-ui-filter-transaction-component
  → feat: enhance UI consistency and add comprehensive debt accounting interface - refactor: Improve FilterTransactionComponent with design system consistency   * Changed button color from blue-600 to slate theme (white bg with slate border)   * Matches WalletChipFilter and other chip filter components   * Improved touch targets: py-3 (12px padding) = 44px+ total height   * Better spacing: gap-3 (12px) between filter elements   * Added onFilterChange callback prop for parent communication   * Removed redundant appliedFilter state - feat: Create DebtFilterComponent for specialized debt filtering   * Filter by debt type: 'borrow' (Khoản nợ) vs 'lend' (Khoản cho vay)   * Filter by status: 'pending', 'paid', 'cancelled' (Vietnamese labels)   * Consistent styling with existing chip filters   * Clear/reset functionality for each filter   * Modal-based filter selection with CardSelectList - feat: Create DebtAccountingScreen for debt management   * Display paginated list of all debts with status badges   * Summary statistics: total borrowed (red) vs total lent (green)   * Color-coded status badges: yellow (pending), green (paid), gray (cancelled)   * Action buttons for pending debts: mark as paid, cancel   * Integrated DebtFilterComponent for combined filtering   * Add debt button for creating new records   * Empty state UI when no debts exist   * Full Vietnamese localization - feat: Create DebtFormComponent for debt CRUD operations   * Type selection: segmented buttons (Nợ vs Cho vay)   * Form validation with Zod schema   * Fields: description, amount, wallet, transaction date   * Responsive layout with KeyboardAvoidingView   * Loading states and error handling   * Vietnamese field labels and placeholders - feat: Implement useDebts hook for API integration   * Query hooks: useGetDebts(), useGetDebt(id)   * Mutation hooks: useCreateDebt(), useUpdateDebt(), useMarkDebtAsPaid(),     useCancelDebt(), useDeleteDebt()   * Automatic React Query cache invalidation   * Type-safe API responses matching backend DTO   * Error handling and loading states - style: Apply design system throughout debt interface   * Primary color: Muted slate (#334155 and variations)   * Status colors: Red for borrow, Green for lend, Yellow/Green/Gray for status   * Typography: semibold headers, regular body text   * Spacing: consistent px-4 py-4 (16px), gap-3 (12px)   * Touch targets: minimum 44px height (py-3)   * Icons from Expo Vector Icons (Ionicons) - docs: Create implementation guides   * IMPLEMENTATION_SUMMARY.md: Detailed feature documentation   * QUICK_START.md: Integration and usage guide Compliant with: - react-native.instructions.md (Senior React Native Developer standards) - DESIGN.md (Personal Tracking design system) - Backend debt API structure (NestJS DTO/Controller) - Project tech stack (React Query, Zod, TailwindCSS/NativeWind) Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com> 

- 21:57:52 | PersonalTracking
  → Merge branch 'agents/improve-ui-filter-transaction-component' # Conflicts: #	mobile/app/(tabs)/report.tsx #	mobile/components/BaseModal.tsx 

- 21:57:25 | PersonalTracking
  → refactor: improve FilterTransactionComponent UI with NativeWind styling - Replace StyleSheet with Tailwind CSS classes for better maintainability - Add accessibility attributes (accessibilityRole, accessibilityLabel) - Enhance touch targets with improved padding (py-3) - Add active state styling for better user feedback - Implement responsive flex layout with gap and wrap - Update modal container styling for consistency - Integrate filter component into ReportScreen - Fix BaseModal onClose handler safety check 

- 21:57:03 | agents-improve-ui-filter-transaction-component
  → refactor: improve FilterTransactionComponent UI with NativeWind styling - Replace StyleSheet with Tailwind CSS classes for better maintainability - Add accessibility attributes (accessibilityRole, accessibilityLabel) - Enhance touch targets with improved padding (py-3) - Add active state styling for better user feedback - Implement responsive flex layout with gap and wrap - Update modal container styling for consistency - Integrate filter component into ReportScreen - Fix BaseModal onClose handler safety check 

---

### 2026-06-17

- 22:11:18 | Nguyenhao15
  → vault backup: 2026-06-17 22:11:18 

---

### 2026-06-16

- 21:25:59 | PersonalTracking
  → feat: add TransactionNonGroup and TransactionComponent for displaying non-grouped transactions; update useInitialData to fetch all transactions 

- 05:12:08 | Nguyenhao15
  → vault backup: 2026-06-16 05:12:08 

---

### 2026-06-15

- 05:22:50 | PersonalTracking
  → feat: add functionality to retrieve recent transactions; implement corresponding service and API methods 

---

### 2026-06-14

- 22:53:04 | PersonalTracking
  → feat: implement transaction grouping by date with income and expense totals; update related components and hooks 

- 17:11:52 | PersonalTracking
  → feat: implement custom navigation bar and enhance tab layout; refactor currency selection handling 

---

### 2026-06-13

- 23:30:18 | PersonalTracking
  → feat: add income handling in TransactionForm and update TransactionCard styling 

- 23:23:11 | PersonalTracking
  → feat: add update and delete transaction functionalities with corresponding hooks and UI components 

- 22:05:26 | PersonalTracking
  → feat: enhance transaction management with new components and improved form handling 

- 20:26:08 | PersonalTracking
  → refactor: update input components for improved accessibility and user experience 

- 20:03:35 | Nguyenhao15
  → vault backup: 2026-06-13 20:03:34 

- 14:55:09 | PersonalTracking
  → feat: implement swipe-to-close functionality in BaseModal and refactor CurrencySelectorComponent for improved currency selection 

- 14:00:49 | PersonalTracking
  → refactor: update forms and components for improved structure and functionality 

- 11:50:24 | PersonalTracking
  → feat: add LoanSelectComponen and integrate loan type selection in LoanForm refactor: remove unused transactionNote field and clean up console logs refactor: update InputWithModalComponent to handle text changes more effectively style: enhance UI consistency by updating component imports and styles 

---

### 2026-06-12

- 22:18:40 | Nguyenhao15
  → vault backup: 2026-06-12 22:18:40 

- 20:23:00 | PersonalTracking
  → refactor: streamline transaction creation and enhance category selection handling 

- 05:50:05 | PersonalTracking
  → refactor: remove unused fields and update transaction handling for improved clarity and functionality 

---

### 2026-06-11

- 21:59:34 | PersonalTracking
  → style: update BalanceCard and LoanForm components for improved UI consistency and styling 

---

### 2026-06-10

- 21:09:37 | PersonalTracking
  → style: update background colors and text colors for improved UI consistency across components feat: add ToggleInputComponent for better user interaction in forms refactor: enhance TagSelectComponent with modal for tag selection 

- 19:33:13 | PersonalTracking
  → style: update UI components for consistency and improve styling across the application 

---

### 2026-06-09

- 21:11:19 | PersonalTracking
  → fix: update API endpoint for transfers and refactor related components for consistency 

- 05:30:08 | PersonalTracking
  → feat: refactor CardSelectList to use ItemCard component and update styles 

- 05:11:09 | PersonalTracking
  → fix: correct variable names for exchange rate and improve related logic in transfer components 

---

### 2026-06-08

- 22:30:29 | PersonalTracking
  → feat: enhance transfer functionality with logging and validation updates 

- 21:50:18 | PersonalTracking
  → feat: implement transfer feature with form, validation, and API integration 

---

### 2026-06-07

- 21:20:33 | PersonalTracking
  → feat: implement transfer module with schema validation, API service, and UI form components 

- 13:55:29 | PersonalTracking
  → feat: Enhance CategorySelectComponent with clear value functionality and update LabelContainer layout 

- 13:33:59 | PersonalTracking
  → feat: Add functionality to retrieve parent categories and update related components 

- 12:59:17 | PersonalTracking
  → feat: Refactor user service methods, update wallet type enum, and enhance category form validation 

---

### 2026-06-06

- 11:14:36 | PersonalTracking
  → feat: Enhance authentication flow with refresh token support and update related API endpoints 

---

### 2026-06-05

- 21:50:16 | PersonalTracking
  → feat: Refactor category and debt management endpoints, update request DTOs, and enhance authentication flow 

- 20:27:53 | PersonalTracking
  → feat: Implement debt and debt transaction management with controllers, services, mappers, and repository interfaces 

---

### 2026-06-04

- 21:04:07 | PersonalTracking
  → feat: Add debt and debt transaction management with entities, DTOs, mappers, and repository interfaces 

---

### 2026-06-03

- 05:27:37 | PersonalTracking
  → feat: Implement transfer management with CRUD operations, DTOs, and service integration 

---

### 2026-06-02

- 05:39:08 | Nguyenhao15
  → vault backup: 2026-06-02 05:39:08 

- 05:38:49 | PersonalTracking
  → feat: Implement transaction management with CRUD operations, DTOs, and service integration 

---

### 2026-06-01

- 21:53:33 | PersonalTracking
  → feat: Implement category management with CRUD operations and transaction handling 

---

### 2026-05-31

- 20:57:12 | PersonalTracking
  → feat: Update wallet management and exception handling with new endpoints and response structure 

- 15:17:26 | PersonalTracking
  → feat: Add wallet management functionality with API endpoints, DTOs, and service implementation 

---

### 2026-05-30

- 19:42:01 | PersonalTracking
  → feat: Implement wallet management features with entity, DTOs, and repository 

- 14:09:18 | PersonalTracking
  → Refactor authentication and user management services - Changed Users entity ID type from String to Long for better database compatibility. - Introduced AdminService and its implementation for user management functionalities. - Added SessionService and its implementation for handling refresh tokens. - Created UserDetailsServiceImpl to load user details for authentication. - Implemented UserService for user-related operations including registration, login, and profile management. - Added custom exception classes for better error handling. - Implemented global exception handling with MyGlobalExceptionHandler. - Updated security configuration and JWT utilities for improved token management. - Created repositories for User and Session entities. - Refactored security utility methods to streamline user role retrieval. - Cleaned up unused code and commented sections for better maintainability. - Updated application properties for MongoDB configuration. 

---

### 2026-05-29

- 21:51:47 | PersonalTracking
  → feat: add Security config to project and user model 

- 20:38:25 | PersonalTracking
  → feat: Enhance application with JWT authentication and pagination support - Added JWT authentication with security configurations and token filters. - Introduced pagination constants and utility classes for handling pagination. - Implemented dynamic specification builder for flexible query filtering. - Updated application properties for mail and database configurations. - Added new utility classes for handling filter requests and responses. - Configured PostgreSQL data source and JPA auditing support. - Enhanced security with role-based access control and user details management. 

---

### 2026-05-28

- 21:41:09 | PersonalTracking
  → Add Maven wrapper and initial project setup with Spring Boot; include basic application structure and configuration 

- 21:36:25 | PersonalTracking
  → Enhance report dashboard with summary card, loading state, and error handling; improve chart data formatting and UI components 

- 20:02:49 | Nguyenhao15
  → vault backup: 2026-05-28 20:02:49 

- 20:01:55 | Nguyenhao15
  → vault backup: 2026-05-28 20:01:55 

- 20:01:51 | Nguyenhao15
  → vault backup: 2026-05-28 20:01:51 

---

### 2026-05-27

- 20:50:31 | PersonalTracking
  → Adds loan management and interactive reporting dashboards Introduces comprehensive loan management features, including debt tracking, filtering, and payment history, to better organize borrowing/lending activities. Implements interactive dashboard reporting with bar and pie charts for visual daily flow and category breakdown, improving financial insights. Refactors form handling for improved disabled/loading states and error handling, and enhances data normalization for consistent UI. Upgrades dependencies to support advanced charting and UI components. 

---

### 2026-05-26

- 21:48:50 | PersonalTracking
  → Adds debt and loan tracking with full CRUD support Implements backend and mobile app features for managing debts and loans, including creation, update, and removal of debt transactions, wallet balance adjustments, and status recalculation. Introduces validation, entity modeling, and user-facing forms for debt/loan entry and management. Enables real debt/loan tracking instead of placeholder UI, improving financial tracking capabilities. 

- 20:59:20 | PersonalTracking
  → Adds debt management with status tracking and wallet sync Introduces full-featured debt tracking, including entity definition, status management (pending, paid, cancelled), and wallet balance synchronization for borrow/lend actions. Expands controller and service logic for debt creation, update, cancellation, marking as paid, and deletion. Lays groundwork for mobile UI and validation. Enables more accurate and auditable finance management by reflecting loan status changes in wallet balances. 

---

### 2026-05-25

- 21:14:41 | PersonalTracking
  → Adds original amount calculation and improves cache Calculates and stores the original transaction amount using exchange rate. Ensures transaction creation also refreshes wallet and balance data for accuracy. Removes unused loading modal and simplifies label container icon logic. Sets query cache to never become stale for better performance. 

---

### 2026-05-24

- 16:36:53 | PersonalTracking
  → Improve transaction form UX and feedback Centralizes toast notification logic and implements loading states throughout the transaction form. By disabling input elements and displaying activity indicators during submission, these changes prevent duplicate actions and provide clear visual feedback while data is being processed. 

- 16:03:00 | PersonalTracking
  → Implements category creation functionality Adds the backend integration and UI logic required to create new categories. Includes a new mutation hook for handling submissions, toast notifications for user feedback, and automatic cache updates to ensure the category list stays synchronized. Also refines input behavior and form handling to improve the user experience. 

---

### 2026-05-23

- 21:59:08 | PersonalTracking
  → Implement category creation and refine form components Add a new category creation form within a modal to the selection list, allowing users to define new categories directly. Update backend DTOs and mobile validation schemas to include category types and summary preferences. Refactor shared UI components, such as inline inputs and switches, to improve consistency and simplify form integration by removing internal controller dependencies. 

- 19:45:07 | PersonalTracking
  → Refactor form state management and UI components Optimizes form performance by replacing the watch method with useWatch for currency tracking. Simplifies the modal input component by decoupling it from internal form controller logic, moving state management to the parent component for better consistency. Ensures proper validation behavior by adding validation flags to manual value updates and cleans up unused code across the transaction form modules. 

- 18:36:59 | PersonalTracking
  → Refactors transaction forms and improves UI Integrates react-native-currency-input to simplify amount and exchange rate handling across the application. Modularizes the transaction form by extracting elements and adopting a form provider pattern for better maintainability. Updates UI styling for several components to ensure a more consistent visual experience and improves type safety in currency data processing. 

---

### 2026-05-22

- 23:33:26 | PersonalTracking
  → Refines transaction UI and updates brand colors Updates the application theme to a muted green palette and enhances the transaction creation screens with a cleaner, more modern layout. Introduces a placeholder for debt and loan tracking while improving the visual consistency of buttons, input fields, and navigation tabs through better typography and rounded styling. Also cleans up unused console logging in the backend authentication controller. 

- 22:51:52 | mindx
  → Refactors attribute creation to support dynamic form elements Introduces a comprehensive, dynamic form for creating asset attributes, replacing the previous placeholder. Adds support for various input types, format presets, and configurable options, improving user experience and flexibility. Updates schema validation and wiring to align with the new form structure. 

---

### 2026-05-21

- 20:47:45 | mindx
  → Adds attribute form and schema validation for asset model Introduces a reusable attribute form component to the asset model page and defines robust schema validation using Zod for attribute headers. Enhances data integrity and prepares the UI for extensible attribute management. 

---

### 2026-05-19

- 21:55:22 | Nguyenhao15
  → vault backup: 2026-05-19 21:55:22 

- 21:33:02 | Nguyenhao15
  → vault backup: 2026-05-19 21:33:02 

---

### 2026-05-18

- 22:29:01 | mindx
  → Add asset attribute and model creation APIs to backend and frontend Introduces backend endpoints and service logic to support creation of asset attributes and models, including entity relationship updates for many-to-many mapping. Extends the frontend with API hooks, query actions, and form placeholders to interact with the new backend endpoints. Enables more dynamic asset management workflows by allowing runtime definition of asset models and their attributes. 

- 22:04:53 | Nguyenhao15
  → vault backup: 2026-05-18 22:04:53 

- 05:44:27 | Nguyenhao15
  → vault backup: 2026-05-18 05:44:27 

---

### 2026-05-17

- 16:59:26 | Nguyenhao15
  → vault backup: 2026-05-17 16:59:26 

- 09:48:42 | mindx
  → Adds asset model management backend and UI scaffolding Introduces entity relationships for asset models and their attributes in the backend, adding format fields and many-to-many mappings. Implements a new service method for fetching model info. On the frontend, scaffolds pages and components for asset model management, updates routes and menus to support model navigation, and refines supplier form integration in asset creation. Prepares the system for richer asset modeling and management capabilities. 

---

### 2026-05-16

- 22:18:21 | mindx
  → Adds asset creation form with attribute support Introduces a UI and validation schema for creating new assets, including dynamic technical attributes. Updates the asset inventory menu and routes to support asset creation. Enhances asset update API to handle file attachments, and simplifies side menu logic for better UX. 

---

### 2026-05-15

- 22:04:55 | mindx
  → Adds dynamic side menu with submenu support Introduces a reusable side menu component to enable dynamic navigation with submenu support, improving scalability and maintainability of navigation items. Refactors the asset management navigation to use this component and updates route setup for better modularity. 

---

### 2026-05-14

- 21:06:40 | Nguyenhao15
  → vault backup: 2026-05-14 21:06:40 

- 21:05:18 | mindx
  → Restricts home access to authenticated users and expands asset API Enhances routing logic to require authentication for the home page, improving security and user experience. Extends the asset API with batch creation, summary retrieval, update, and deletion methods, supporting more comprehensive asset management operations. 

---

### 2026-05-13

- 21:30:20 | Nguyenhao15
  → vault backup: 2026-05-13 21:30:20 

- 21:01:47 | Nguyenhao15
  → vault backup: 2026-05-13 21:01:47 

- 20:58:00 | Nguyenhao15
  → vault backup: 2026-05-13 20:58:00 

- 20:53:01 | ObsidianVault
  → vault backup: 2026-05-13 20:52:59 

- 20:31:04 | Nguyenhao15
  → vault backup: 2026-05-13 20:31:04 

- 20:29:36 | Nguyenhao15
  → vault backup: 2026-05-13 20:29:36 

- 20:27:58 | ObsidianVault
  → vault backup: 2026-05-13 20:27:52 

---

### 2026-05-12

- 20:25:29 | Nguyenhao15
  → vault backup: 2026-05-12 20:25:29 

- 19:19:18 | Nguyenhao15
  → vault backup: 2026-05-12 19:19:18 

- 19:19:17 | Nguyenhao15
  → vault backup: 2026-05-12 19:19:16 

---

### 2026-05-11

- 21:05:34 | mindx
  → Enables asset creation with file upload support Adds handling for multipart form data in asset creation endpoint, allowing files to be uploaded alongside asset details. Integrates file attachment logic to associate uploaded files with new assets, improving asset record management and extensibility. 

---

### 2026-05-10

- 14:43:56 | mindx
  → Unifies asset API naming, adds asset info module design docs Aligns backend and frontend asset and maintenance endpoint paths for consistency. Introduces initial API integration for asset creation. Adds detailed UI/UX design and prompt documentation to guide development of the Asset Information module, supporting a standardized, maintainable frontend experience. 

---

### 2026-05-09

- 13:45:00 | mindx
  → Adds batch asset creation and attribute title scaffolding Introduces batch creation support for assets to improve efficiency when registering multiple assets simultaneously. Adds initial scaffolding for attribute title management, including DTOs, mapper, repository, and controller. Refactors asset creation logic to support new DTO changes and configures JPA batch properties for optimized insert operations. Enhances model management endpoints and updates procurement entity mapping. 

---

### 2026-05-08

- 21:48:42 | mindx
  → Adds asset management CRUD endpoints and improves asset DTOs Introduces controller endpoints for asset creation, retrieval, update, and deletion, enhancing asset management capabilities. Refactors asset-related DTOs and entities for consistency, including proper handling of model references and in-use status. Implements service methods for asset updates and deletion, and ensures assets are filtered based on active usage. Improves maintainability and aligns asset lifecycle operations with business requirements. 

- 17:22:17 | mindx
  → Enables advanced asset querying and summary enrichment Introduces support for dynamic filtering and pagination of assets, adds owner and department owner fields to asset data structures, and enriches summary responses with location names via lookup. Improves modularity by extracting asset query specification logic and enhances repository with specification executor support. 

- 10:29:59 | mindx
  → Adds attribute support and CRUD for asset models Introduces flexible attribute handling for assets and model items using JSON fields, updates data transfer objects to include attributes, and implements CRUD operations with pagination for model items. Enables dynamic and extensible asset management by supporting custom attributes and improving service-layer functionality. 

---

### 2026-05-07

- 21:57:34 | Nguyenhao15
  → vault backup: 2026-05-07 21:57:34 

- 21:49:25 | mindx
  → Introduce basic DTOs, mappers, and service interfaces for asset management Lays groundwork for asset and model item management by adding empty DTOs, mappers, and service interfaces. Facilitates future feature development by establishing structural components and improving code organization. 

- 14:12:55 | mindx
  → Adds asset and model entities with JPA repositories Introduces asset management entities to enable structured asset and model tracking, including support for attributes as JSON. Lays groundwork for future asset inventory and associated operations by providing repository interfaces for persistence. 

---

### 2026-05-06

- 18:41:24 | Nguyenhao15
  → vault backup: 2026-05-06 18:41:23 

---

### 2026-05-05

- 16:58:29 | mindx
  → Handles maintenance rework rejection and improves UX Updates backend logic to set maintenance as completed and reset relevant flags when a rework is rejected or reclaimed while waiting. Improves frontend user experience by clarifying completion confirmation prompt. Removes unused imports for cleaner code. 

- 11:51:40 | Nguyenhao15
  → vault backup: 2026-05-05 11:51:40 

- 11:46:38 | Nguyenhao15
  → vault backup: 2026-05-05 11:46:38 

- 11:41:36 | Nguyenhao15
  → vault backup: 2026-05-05 11:41:36 

- 11:36:34 | Nguyenhao15
  → vault backup: 2026-05-05 11:36:34 

- 11:31:32 | Nguyenhao15
  → vault backup: 2026-05-05 11:31:32 

- 11:26:30 | Nguyenhao15
  → vault backup: 2026-05-05 11:26:30 

- 11:21:28 | Nguyenhao15
  → vault backup: 2026-05-05 11:21:28 

- 11:16:26 | Nguyenhao15
  → vault backup: 2026-05-05 11:16:26 

- 11:11:24 | Nguyenhao15
  → vault backup: 2026-05-05 11:11:24 

- 11:06:22 | Nguyenhao15
  → vault backup: 2026-05-05 11:06:22 

- 11:01:20 | Nguyenhao15
  → vault backup: 2026-05-05 11:01:20 

- 10:56:18 | Nguyenhao15
  → vault backup: 2026-05-05 10:56:18 

- 10:51:16 | Nguyenhao15
  → vault backup: 2026-05-05 10:51:16 

- 10:46:14 | Nguyenhao15
  → vault backup: 2026-05-05 10:46:14 

- 10:41:12 | Nguyenhao15
  → vault backup: 2026-05-05 10:41:12 

- 10:36:10 | Nguyenhao15
  → vault backup: 2026-05-05 10:36:10 

- 10:31:08 | Nguyenhao15
  → vault backup: 2026-05-05 10:31:08 

- 10:26:06 | Nguyenhao15
  → vault backup: 2026-05-05 10:26:06 

- 10:21:04 | Nguyenhao15
  → vault backup: 2026-05-05 10:21:04 

- 10:16:02 | Nguyenhao15
  → vault backup: 2026-05-05 10:16:02 

- 10:11:00 | Nguyenhao15
  → vault backup: 2026-05-05 10:11:00 

- 10:05:58 | Nguyenhao15
  → vault backup: 2026-05-05 10:05:58 

- 10:00:56 | Nguyenhao15
  → vault backup: 2026-05-05 10:00:56 

- 09:55:54 | Nguyenhao15
  → vault backup: 2026-05-05 09:55:54 

- 09:50:52 | Nguyenhao15
  → vault backup: 2026-05-05 09:50:52 

- 09:45:50 | Nguyenhao15
  → vault backup: 2026-05-05 09:45:50 

- 09:40:48 | Nguyenhao15
  → vault backup: 2026-05-05 09:40:48 

- 09:35:46 | Nguyenhao15
  → vault backup: 2026-05-05 09:35:46 

- 09:30:44 | Nguyenhao15
  → vault backup: 2026-05-05 09:30:44 

- 09:25:42 | Nguyenhao15
  → vault backup: 2026-05-05 09:25:42 

- 09:20:40 | Nguyenhao15
  → vault backup: 2026-05-05 09:20:40 

- 09:15:38 | Nguyenhao15
  → vault backup: 2026-05-05 09:15:38 

- 09:10:36 | Nguyenhao15
  → vault backup: 2026-05-05 09:10:36 

- 09:05:34 | Nguyenhao15
  → vault backup: 2026-05-05 09:05:34 

- 09:00:32 | Nguyenhao15
  → vault backup: 2026-05-05 09:00:32 

- 07:48:10 | Nguyenhao15
  → vault backup: 2026-05-05 07:48:10 

---

### 2026-05-04

- 23:44:59 | Nguyenhao15
  → vault backup: 2026-05-04 23:44:59 

- 22:50:00 | Nguyenhao15
  → vault backup: 2026-05-04 22:50:00 

- 22:44:58 | Nguyenhao15
  → vault backup: 2026-05-04 22:44:58 

- 19:34:09 | Nguyenhao15
  → vault backup: 2026-05-04 19:34:09 

- 19:32:53 | mindx
  → Improves proposal approval workflow and UI handling Updates the backend to archive other proposals when one is approved and refactors method signatures for clarity. Adjusts frontend logic to restrict editing/deletion based on proposal status, enhances user feedback after submissions, and allows solution addition during processing. Improves consistency in status handling and UI labeling. 

- 19:29:07 | Nguyenhao15
  → vault backup: 2026-05-04 19:29:07 

- 19:24:05 | Nguyenhao15
  → vault backup: 2026-05-04 19:24:05 

- 19:19:03 | Nguyenhao15
  → vault backup: 2026-05-04 19:19:03 

- 19:14:01 | Nguyenhao15
  → vault backup: 2026-05-04 19:14:01 

- 19:08:59 | Nguyenhao15
  → vault backup: 2026-05-04 19:08:59 

- 19:03:57 | Nguyenhao15
  → vault backup: 2026-05-04 19:03:57 

- 18:58:55 | Nguyenhao15
  → vault backup: 2026-05-04 18:58:55 

- 18:54:07 | mindx
  → Improves maintenance scheduling and UI feedback handling Enhances backend scheduling with detailed execution tracking, including duration, status, and error messages for maintenance tasks. Refines frontend UI elements for maintenance forms, feedback, and proposal workflows for better usability and consistency. Adds loading indicators and improves feedback/confirmation dialogs for a smoother user experience. Co-authored-by: Copilot <copilot@github.com> 

- 18:53:53 | Nguyenhao15
  → vault backup: 2026-05-04 18:53:53 

- 18:48:51 | Nguyenhao15
  → vault backup: 2026-05-04 18:48:51 

- 18:43:49 | Nguyenhao15
  → vault backup: 2026-05-04 18:43:49 

- 18:38:47 | Nguyenhao15
  → vault backup: 2026-05-04 18:38:47 

- 18:33:45 | Nguyenhao15
  → vault backup: 2026-05-04 18:33:45 

- 18:28:43 | Nguyenhao15
  → vault backup: 2026-05-04 18:28:43 

- 18:23:41 | Nguyenhao15
  → vault backup: 2026-05-04 18:23:41 

- 18:10:39 | Nguyenhao15
  → vault backup: 2026-05-04 18:10:39 

- 06:27:32 | mindx
  → Adds scheduled cleanup for deleted maintenance records Introduces a scheduled task to permanently remove maintenance items soft-deleted after a retention period, controlled via unified cron parameters. Refactors scheduler parameter handling with a dedicated DTO for improved type safety and extensibility. Enhances maintenance record tracking with deletion timestamp support. 

---

### 2026-05-03

- 18:09:08 | mindx
  → Adds permanent delete for maintenance with audit and attachment cleanup Implements a permanent delete endpoint for maintenance records, ensuring related attachments and audit logs are properly removed for full data cleanup. Refactors audit log deletion to use module and ID-based identifiers for correctness. Improves frontend UI to support permanent deletion, including confirmation dialog and user feedback. Fixes frontend inconsistencies and improves attachment and PDF viewer scrolling. Relates to improved data hygiene and user experience for maintenance management. 

- 11:42:29 | mindx
  → Adds rework status handling and improves proposal input UX Introduces explicit "REWORK" status for maintenance items, updating backend logic and UI to correctly display and process rework scenarios. Refactors proposal input to support batching multiple proposals before submission, enhancing user experience and UI consistency. Updates modal, gallery, and detail views for better feedback and error handling. 

- 10:04:07 | mindx
  → Refactors maintenance update flow for unified status handling Unifies and simplifies the logic for updating maintenance item statuses, consolidating different update actions into a single, reusable update handler. Removes redundant hooks and streamlines payload structure for status updates, ensuring consistent audit and feedback handling across components. Improves maintainability and sets up the UI for more flexible status transitions. 

---

### 2026-05-02

- 17:07:41 | mindx
  → Refactors approval policy logic and improves proposal UI Refactors approval policy checks to support multiple rules and moves allow-type logic into a reusable method, enhancing flexibility for permissions. Updates frontend proposal components for better usability, including improved error display, more responsive layouts, and clearer controls for adding or editing proposals and technical solutions. Cleans up unused imports and simplifies modal rendering for maintainability. 

---

### 2026-05-01

- 10:32:36 | mindx
  → Adds feedback support for maintenance rejection Enables users to provide feedback when rejecting maintenance requests by introducing a feedback component and related hooks. Moves action buttons to a more logical UI position, exposes assigned user and inspection date in detail headers, and ensures updated queries reflect changes. Enhances workflow transparency and improves user experience. 

---

### 2026-04-30

- 20:55:55 | Nguyenhao15
  → chore(obsidian): update vault - 2026-04-30 20:55:52 

---

### 2026-04-29

- 14:03:53 | mindx
  → Adds reclaim maintenance action with confirmation dialog Introduces a reclaim feature for maintenance requests, including backend support for a new status and frontend confirmation modal. Ensures reclaimed items are marked as not processing and improves user feedback with toast notifications. Streamlines the update flow and enhances status management for asset maintenance operations. Co-authored-by: Copilot <copilot@github.com> 

---

### 2026-04-28

- 09:32:07 | mindx
  → Enforces inspect date for approved maintenance updates Adds stricter validation requiring an inspection date when approving maintenance updates, improving data integrity and user guidance. Refactors form data handling to use a unified object, streamlines props, and improves UI feedback for required fields. 

- 07:07:42 | mindx
  → Adds maintenance type support and improves workflow handling Introduces a maintenance type field across backend and frontend to distinguish between internal, outsourced, and warranty maintenance. Updates form handling, validation schemas, and DTOs to support the new property. Refines workflow transition filtering for more precise status management. Adjusts UI logic for more flexible update and action handling. Aims to enhance maintainability and clarity in maintenance processing. Co-authored-by: Copilot <copilot@github.com> 

---

### 2026-04-27

- 20:56:40 | mindx
  → Adds 'EVERYONE' approval type and improves UI feedback Introduces an 'EVERYONE' option for approval policies to allow universal access, updating both backend logic and frontend forms to support and handle this new type. Enhances user experience by auto-filling values for the new type, improving status color coding, and adding loader feedback during updates. Facilitates broader workflow configuration and clearer UI feedback for users. Co-authored-by: Copilot <copilot@github.com> 

- 20:23:03 | mindx
  → Enables file attachments in maintenance updates Supports uploading attachments when updating maintenance records by switching update endpoints to multipart form data, extending backend and frontend logic, and adding a UI workflow for marking maintenance as finished with supporting evidence. Improves traceability and documentation of completed maintenance actions. Co-authored-by: Copilot <copilot@github.com> 

- 17:32:27 | mindx
  → Enables editing of approval policies in admin workflow Introduces an update form and logic to allow editing existing approval policies from the admin workflow UI. Refactors approval policy DTO to use a record for consistency. Adds new status styles and adjusts proposal card UI to prevent editing accepted items. Also corrects API controller to accept request bodies and improves workflow query enabling logic. Enhances usability and maintains data integrity in approval policy management. Co-authored-by: Copilot <copilot@github.com> 

- 10:46:35 | mindx
  → Adds proposal update API with audit and frontend integration Introduces backend support for updating maintenance proposals, including audit logging for changes. Connects the new API endpoint to the frontend, enabling proposal status changes and immediate UI updates. Refactors frontend proposal logic for stricter validation and improved type safety to ensure consistent state after updates. Co-authored-by: Copilot <copilot@github.com> 

---

### 2026-04-26

- 22:15:18 | mindx
  → Adds workflow operator support and enhances UI/UX Introduces an operator field to workflow transitions, enabling flexible status comparisons (e.g., equals, not equals) for workflow rules. Updates both backend and frontend models, validation, and UI forms to accommodate this. Improves audit history sorting, enhances activity timeline UX with item limiting, and refines technical solution and proposal management for better maintainability and usability. Co-authored-by: Copilot <copilot@github.com> 

- 08:59:20 | mindx
  → Refactors proposal form to support multiple entries and fixes naming Enables creation of multiple maintenance proposals via a toggle in the UI, streamlining batch entry and submission. Unifies inconsistent naming for the "proposed by" field across frontend and backend for clarity and data consistency. Cleans up unnecessary imports, adjusts handler logic, and improves proposal list rendering for better user experience. Co-authored-by: Copilot <copilot@github.com> 

---

### 2026-04-25

- 23:34:22 | mindx
  → Adds technical proposal creation workflow to maintenance Enables users to add multiple technical proposals to a maintenance record, including new frontend forms and backend endpoints to process and validate proposals. Updates audit logging for maintenance changes and refines API contracts to return detailed maintenance information upon proposal creation. Improves the user interface for proposal management, introduces strong schema validation, and ensures state consistency by updating relevant queries post-creation. Co-authored-by: Copilot <copilot@github.com> 

- 14:02:49 | mindx
  → Refactors maintenance details UI and updates schema Improves the user interface for maintenance details by restructuring layout, extracting repeated info into reusable components, and simplifying the header. Updates schema naming for clarity, aligns types across pages, and fixes sorting/filtering parameter names. Enhances data table usability and attachment gallery styling. Focuses on maintainability, consistency, and better user experience. 

---

### 2026-04-24

- 20:21:06 | mindx
  → Fixes profile user naming, improves UI and approval policy fields Corrects a profile user component naming typo and ensures consistent usage. Refines navigation UI for asset management with an updated home link. Removes unnecessary React imports and debug output. Enhances approval policy display by adjusting field mappings and adding allow type/value columns for clarity. Co-authored-by: Copilot <copilot@github.com> 

- 11:51:55 | mindx
  → Refactors user profile handling and UI for clarity Improves user experience by refactoring user profile management, introducing distinct components for profile display and module navigation, and aligning backend responses to use a unified DTO. Streamlines profile selection logic and removes redundant code from both frontend and backend. Also enhances authorization logic, providing clearer access control and more robust profile defaults. Co-authored-by: Copilot <copilot@github.com> 

---

### 2026-04-23

- 22:32:53 | mindx
  → Refactors security utilities and enhances scope handling Moves and refactors security utility classes for improved structure and clearer separation of responsibilities. Introduces more flexible scope and permission evaluation by enriching department and position DTOs and models with scope properties. Unifies and extends static specification logic for JPA queries, adding dynamic scope-based filtering to support more granular permission checks. Adds support for cache invalidation on staff profile updates to ensure data consistency. Improves alignment of security utility usage across services, reducing coupling and promoting code reuse. Enables Spring Security debug logging for easier troubleshooting. 

- 19:02:02 | mindx
  → Adds exception policy rules and refactors user profile handling Introduces exception policy rule entities, services, and controller to manage user-specific module access scopes. Refactors user authentication to support multiple staff profiles, with improved active profile selection and scope resolution logic. Updates front-end maintenance update flow with better error handling and validation, and ensures assigned staff is required. Facilitates flexible permission overrides, improves maintainability, and enhances the user experience for maintenance updates. Co-authored-by: Copilot <copilot@github.com> 

- 11:11:54 | mindx
  → Adds paginated staff profile management and refactors workflow UI Introduces paginated staff profile retrieval and browsing to the admin panel, enhancing human resource management with filtering and improved scalability. Unifies workflow and approval policy UI components under a shared layout for better consistency and code reuse. Removes redundant components and updates menu navigation to reflect these changes. Refactors user creation and form behavior for better UX, including modal handling and loading state propagation. Improves backend pagination support for staff profiles and updates API integration on the frontend. Overall, increases maintainability, performance, and user experience for administrative modules. Co-authored-by: Copilot <copilot@github.com> 

- 09:31:13 | mindx
  → Refactors admin dashboard and enhances HR department user management Replaces the old admin page with a modular admin dashboard layout and navigation. Introduces new reusable admin UI components including stat cards, table views, and a welcome card. Implements user management using the new layout and improves routing structure for admin features. Adds backend and frontend support to fetch staff profiles by department, including new API methods, hooks, and UI controls to select users by department in asset maintenance forms. Removes redundant logging and improves fallback logic for approval policy fetching. Updates .gitignore and minor code formatting. Improves maintainability and enables easier extensibility for future admin modules. 

---

### 2026-04-22

- 17:48:08 | mindx
  → Refactors maintenance status to use String over enum Replaces enum-based maintenance status with String across DTOs, entities, and service logic to improve flexibility and simplify workflow transitions. Centralizes allowed status transitions within the approval engine utility, removing hardcoded mappings. Updates frontend forms with better defaults and query enabling for improved UX. 

- 16:55:01 | mindx
  → Adds approval policy management UI and workflow enhancements Introduces UI components and forms for managing approval policies alongside workflow transitions, improving admin user experience. Updates backend and frontend logic to support filtering, updating, and validating workflow transitions and approval policies, including module-based queries and enhanced field controls. Refactors validation schemas and data handling for consistency and extensibility. Improves error handling and feedback for workflow updates. Enables future extensibility for workflow and approval policy management. 

- 11:04:11 | mindx
  → Adds workflow-policy relation and enhances filter usability Introduces a direct association between workflow transitions and approval policies in the backend, ensuring policies are linked to specific workflow actions. Refactors DTOs to use records and updates mappers accordingly. Removes unused enum value and cleans up validation logic. On the frontend, standardizes filter options, adds support for numeric filters, improves form modularity, and ensures filter controls handle null values correctly for better UX. 

---

### 2026-04-21

- 21:10:16 | mindx
  → Adds reusable dynamic filter component for workflow admin Introduces a configurable filter UI supporting text, select, and date controls, enabling dynamic filter creation for workflow management. Refactors workflow filtering logic to accept arrays of filter definitions, improving scalability and maintainability. Enhances type safety and reduces boilerplate across admin modules. 

- 19:39:53 | mindx
  → Adds advanced filtering and loading states to workflow UI Enhances workflow management interface by introducing multi-select and status combobox filters, improving user control over data views. Implements proper handling of empty or null filter values on both frontend and backend to prevent unnecessary queries. Updates gallery component to show a loader during data fetch for better UX. Adopts pagination field naming consistency to align with backend changes. 

- 17:36:59 | mindx
  → Adds paginated workflow gallery with improved API usage Introduces a paginated workflow gallery UI and connects it to updated API endpoints for consistent data retrieval. Refactors hooks and validation schema for better type safety and accurate pagination. Applies stricter backend authorization and removes unused specifications for cleaner logic. Enhances user experience and maintainability by unifying workflow data flow and display. 

- 17:02:29 | mindx
  → Adds approval policy and workflow management to admin panel Introduces API, hooks, and queries for managing approval policies and workflows in the admin interface. Updates backend and frontend routing for consistency, and integrates a new workflow admin tab. Lays groundwork for future workflow and approval feature expansion. 

- 14:19:20 | mindx
  → Adds location name to maintenance DTOs and mapping logic Enhances maintenance summary and detail DTOs to include human-readable location names, updating backend mapping and frontend display logic. Improves clarity for users by showing location names instead of IDs throughout maintenance-related views and APIs. 

- 10:51:19 | mindx
  → Improves work profile form UX and enhances mutation handling Adds success toast and heading to the work profile update form, refines button placement, and simplifies default values handling for improved user experience. Updates mutation callbacks to ensure cache invalidation uses the correct staff ID and makes related type generalizations for compatibility. Enhances consistency in value passing for selection controls. 

- 10:23:47 | mindx
  → Enables editing and improves work profile assignment UX Introduces the ability to edit existing work profiles, refactors work profile selection to support both creation and update flows, and enhances UI feedback by handling loading and disabled states during async actions. Refactors backend logic for staff profile management to ensure only one default profile per staff and exposes additional methods for active profile handling. Improves consistency in frontend option components and removes unused code and debug statements for clarity. 

- 08:55:53 | mindx
  → Adds admin-managed staff profile creation and management Moves staff profile creation from the authentication flow to the admin interface, enabling admins to add and manage staff work profiles with main/secondary status and activation toggles. Introduces new frontend components and backend adjustments for profile creation, editing, and listing, supporting more granular HR management workflows. 

---

### 2026-04-20

- 22:32:36 | mindx
  → Refactors user and form management for improved UX and consistency Refactors user creation and update flows by separating form components and leveraging React Hook Form's Controller for better handling of controlled inputs. Cleans up unused or redundant code, including removal of legacy job assignment management components. Improves form integration and state synchronization, especially for radio inputs, switches, and comboboxes across the app. Enhances validation consistency and error handling. Simplifies user table modal logic to clearly distinguish between create and update actions. Aims to standardize form state management, reduce duplication, and make UI behavior more predictable for end users. 

- 20:07:51 | mindx
  → Refactors user job assignment inputs and form handling Streamlines job assignment input in user management by moving to modular department and position selectors and updating form schema usage. Removes redundant input fields, simplifies work profile entry for user creation, and ensures proper handling of multiple business units. Enhances maintainability and user experience by decoupling concerns and improving validation logic. 

- 17:50:20 | mindx
  → Refactors user creation to use dedicated DTO and schema Aligns user creation logic with a new, stricter DTO and schema for clarity and correctness, separating creation-specific fields from management/update flows. Enhances type safety and validation for user onboarding, reducing confusion and potential errors when adding new users. 

- 17:03:38 | mindx
  → Enforces staff profile selection and centralizes profile state Introduces a dedicated staff profile selection component and ensures users select an active work profile before accessing the main app. Refactors profile data structures for clarity and consistency, updates local storage and request headers to track active profile, and cleans up work profile handling in user management. Improves security and user experience by preventing access without a selected profile and aligns frontend and backend profile models. 

- 15:43:34 | mindx
  → Refactors staff profile management and user DTOs Unifies staff profile handling by introducing a dedicated controller and updating service interfaces to use staff IDs for profile queries. Transitions user DTOs to reference staff profile info instead of work profiles, introduces a user summary DTO for lightweight listings, and restricts admin controller access. Improves separation of concerns and prepares for better HR integration. 

- 14:35:06 | mindx
  → Refactors user work profile structure and logic Migrates work profile handling to a new staff profile domain model, replacing legacy work profile references throughout backend and frontend. Decouples and simplifies user details by introducing new data transfer objects and services for staff profiles. Updates authentication flow and authorization checks to use the unified profile structure. Redesigns frontend work profile management UI, improving clarity and maintainability. Removes editing logic from job assignment sections and introduces dedicated work profile components for display and future management. Aims to improve maintainability, reduce coupling, and provide a more scalable structure for user job assignments and permissions. 

---

### 2026-04-19

- 19:59:50 | mindx
  → Adds 'assignedTo' to maintenance and refactors security queries Introduces the 'assignedTo' field to maintenance entities and related DTOs to support assignment tracking. Refactors security utility methods to accept a business unit field name, enabling more flexible and context-aware query security. Adjusts repository and query logic to use the updated security utility, improving security filtering. Also includes minor UI improvements for input forms. These changes enhance data model expressiveness and strengthen query-level data access controls. 

- 15:53:12 | mindx
  → Refactors maintenance query logic for role-based filtering Introduces a utility to centralize and clarify maintenance query construction, factoring in main work profile and user roles for location and assignment-based filtering. Lowers the admin role threshold and adds support for distinguishing main work profiles, improving permission accuracy and maintainability. 

- 12:40:04 | mindx
  → Improves access control with enhanced location filtering Refactors location-based filtering to respect global admin privileges and ensure only authorized locations are included in queries. Adds utility for reusable base specifications and streamlines code for clarity and flexibility. Removes redundant logging. 

- 09:00:17 | mindx
  → Refactors maintenance action retrieval to use entity ID Updates backend and frontend logic to fetch available maintenance actions by entity ID instead of status. Adds author-based permission checks for approval policies and extends enumeration for access control. Improves security and accuracy of maintenance workflow. 

---

### 2026-04-18

- 20:28:44 | mindx
  → Renames status fields and enhances action handling Refactors status-related field names for clarity and updates frontend and backend logic to handle structured action responses with improved button variants. Enables more flexible and descriptive approval workflows and UI interactions. 

- 18:49:50 | mindx
  → Adds approval workflow controllers and improves action retrieval Introduces REST controllers for approval policies and workflow transitions, enabling creation, update, deletion, and paginated retrieval via API. Refactors maintenance action retrieval to use a new approval engine utility, returning richer action data for frontend integration. Adds description fields to approval entities and DTOs, and expands workflow transition data model to support labels and action types for improved process flexibility. 

- 14:56:58 | mindx
  → Refactors approval workflow to support flexible approver types Replaces static approver position lists with a dynamic allow type and value system, enabling approvals to be assigned by department, position, or user ID. Updates entity design, DTOs, and repositories accordingly, and introduces paginated, spec-based queries for greater flexibility. Adds enabled flag and related methods for workflow transitions to improve manageability. 

- 09:46:49 | mindx
  → Adds approval policy and workflow transition models Introduces new entity, DTO, mapper, repository, and service layers for managing approval policies and workflow transitions. Enables structured handling of approval workflows, positions, and transitions between workflow statuses, enhancing modularity and maintainability of approval-related business logic. 

---

### 2026-04-17

- 23:02:07 | mindx
  → Refactors maintenance update flow and standardizes field names Improves maintenance update process by removing the separate status update endpoint and consolidating logic into a unified update handler. Standardizes inspection date field from "inspection_at" to "inspectAt" across backend and frontend for consistency. Updates various frontend components to use new DTOs and field names, and enhances activity timeline display. Simplifies routing and module path usage for better maintainability and consistency. 

- 17:05:41 | mindx
  → Refactors maintenance update API and improves audit handling Removes unnecessary API path segments for update and delete operations, streamlining endpoints for consistency between backend and frontend. Adjusts maintenance update form to send a structured payload including audit data, and disables the update button during pending requests to enhance UX. Makes audit update value optional to allow more flexible payloads. Temporarily disables audit annotation on backend for further review. 

- 16:18:43 | mindx
  → Adds dynamic maintenance status transitions and modal update UI Introduces server-driven available action fetching for maintenance status updates, enabling buttons to reflect valid transitions based on current state. Refactors modal and form logic to improve update experience, supporting date fields and cleaner state management. Enhances maintainability and consistency by syncing backend and frontend on allowed actions. 

- 10:59:55 | mindx
  → Adds maintenance update flow with audit tracking Introduces a modular maintenance update form and modal, supporting audit fields and enforcing status changes via schema validation. Refactors attachment gallery logic for better media handling. Enables future audit trails and improves maintainability by centralizing constants and validation. 

- 08:28:44 | mindx
  → Refactors maintenance detail view and improves pagination Modularizes maintenance detail info into a standalone component for cleaner structure and reusability. Enhances pagination by exposing total pages from backend and wiring page change events across UI. Improves date formatting and description display for better user clarity. Cleans up homepage and adjusts attachment fetching to use a config object for flexibility. 

---

### 2026-04-16

- 20:48:15 | mindx
  → Refactors maintenance detail handling and attachment previews Refactors maintenance detail page to load dynamic data, improve status management, and display richer incident information. Splits attachment handling into media and document sections, enhances preview for images, videos, and PDFs, and centralizes file utility logic for maintainability. Improves type safety and navigation for editing, and updates API to use numeric IDs for consistency. 

- 15:20:42 | mindx
  → Integrates attachment retrieval with pre-signed URLs in maintenance details Enhances maintenance detail responses by providing file attachments with pre-signed URLs, improving file access and download experience. Updates attachment handling to use a unified identifier format and switches data transfer objects for better consistency. 

- 14:34:30 | mindx
  → Adds detailed maintenance info with audit history support Introduces a response DTO for detailed maintenance information, including update history and attached files. Extends service and mapper layers to fetch and return audit updates tied to maintenance records. Refines audit service to query by module type and entity ID for better traceability. Improves attachment file endpoint to use HTTP 302 redirects for file access. 

- 11:41:04 | mindx
  → Adds audit logging to maintenance updates Integrates audit tracking into maintenance update operations by introducing a new DTO, updating service interfaces and implementations, and refactoring status update logic. Enhances traceability and maintains a clearer history of changes for maintenance records. 

- 11:20:33 | mindx
  → Introduce audit update service and mapping interfaces Adds interfaces and initial service implementation to support audit update operations, enabling mapping between DTOs, request objects, and entities. Lays groundwork for handling audit-related updates in the system. 

- 11:03:06 | mindx
  → Adds audit update tracking and integrates JaVers auditing Introduces new audit update DTO, entity, and repository to support recording and querying updates for better traceability. Integrates JaVers for entity change auditing, configuring it for PostgreSQL and applying auditing to maintenance update operations. Removes DOCX from supported file types in file upload UI to restrict file formats. 

---

### 2026-04-15

- 21:20:53 | mindx
  → Add module tracking and asset maintenance detail UI Introduces module type support for attachments in the backend to enable better organization and context-aware file handling. Updates service interfaces and implementations to handle module information. Enhances the asset maintenance frontend with a new, detailed maintenance ticket page, including header, timeline, progress stepper, before/after media, and technical solution components. Improves layout and input card usability for a richer user experience. Facilitates future expansion and easier maintenance tracking across modules. 

- 11:56:57 | Nguyenhao15
  → chore(obsidian): update vault - 2026-04-15 11:56:57 

- 09:58:00 | mindx
  → Improves form input reactivity and fixes default value handling Refactors combobox, date picker, and attachment components to better sync with external value changes and form states. Ensures default values are correctly normalized and updates internal state accordingly, especially when options or values change. Cleans up unused state and improves loading and disabling logic for greater reliability in dynamic forms. 

- 08:54:21 | mindx
  → Adds loading and disabled states to form components Improves user experience by introducing isLoading and disabled props to input elements and form controls, preventing user interaction during async operations. Refactors routing for maintainability by moving maintenance module routes to a dedicated file. 

---

### 2026-04-14

- 21:07:14 | mindx
  → Refactors maintenance menu and splits request list page Updates the maintenance menu to add a dashboard overview and separates the maintenance request list into its own page for improved navigation and clarity. Moves request list logic from the previous home page to a new component, streamlines form handling, and fixes various import paths for consistency. Improves the not found page layout for better display within the app. 

- 20:49:24 | mindx
  → Refactors maintenance schema and improves data validation Aligns maintenance category and item schemas with consistent naming and structure, adds stricter Zod validation for API responses, and standardizes type usage. Replaces card-based maintenance gallery with a paginated data table for better readability and scalability. Improves status styling and handles API data mismatch warnings for more robust frontend error handling. 

- 19:50:26 | mindx
  → Refactors maintenances list UI and schema handling Introduces reusable gallery and card components to display maintenance requests, improving separation of concerns and code readability. Refines data fetching and schema validation logic for better type safety and API compatibility, and updates status handling to match backend conventions. 

- 16:58:48 | mindx
  → Adds maintenance item schemas and paginated maintenance fetching Introduces schema and type definitions for maintenance items and updates maintenance category typing for improved data consistency. Implements filterable, paginated fetching of maintenance requests with validation, enhancing scalability and UI responsiveness. Refines existing UI to better indicate loading states and aligns with updated design guidance. 

- 14:08:08 | mindx
  → Refactors asset management UI and improves module structure Introduces a redesigned asset management dashboard with new overview widgets, asset health visualization, and a recent activity feed for better system insight. Refactors navigation into a unified sidebar layout and modularizes functionalities for maintainability and scalability. Updates maintenance request pages for improved UX and prepares for scalable routing and feature extension. 

- 11:56:34 | mindx
  → Enhances UI consistency and adds maintenance info panel Unifies input backgrounds across form components for a more consistent interface. Introduces an information panel with maintenance submission tips to guide users. Refactors layout to display both the form and info side-by-side, improving usability and clarity. 

- 10:05:20 | mindx
  → Enables file attachments in maintenance request creation Supports uploading multiple files with maintenance requests by updating backend endpoints to accept multipart form data and integrating file handling in the service layer. Updates frontend form handling and API interactions to send attachments, improving user workflow for submitting relevant documents with requests. 

- 09:20:11 | mindx
  → Adds attachment support and enhances combobox UI Introduces file attachment functionality to the maintenance form with validation, requiring at least one file and supporting multiple file types. Improves combobox components by adding icon support for better usability. Updates validation and visual feedback for file inputs to provide clearer user guidance. 

- 07:38:40 | mindx
  → Refactors maintenance form and adds UI/UX design samples Refactors the maintenance request form to support category-dependent item selection and facility options, improving usability and extensibility. Introduces new modular components for category, item, and facility dropdowns. Sets default dates, updates button variants, and enhances form layout for clarity. Adds detailed UI/UX design documentation and React+Tailwind sample screens for dashboard, request creation, and ticket detail, aligning implementation with minimalist design standards and future development guidelines. 

---

### 2026-04-13

- 17:14:12 | mindx
  → Adds date picker and improves form validation UX Introduces a reusable date picker component and integrates it into the maintenance form for selecting issue dates. Enhances input component flexibility by supporting variable label sizes and propagating error states for better accessibility. Refines form validation rules and data schema to use appropriate types (e.g., Date, number), improving data integrity and user feedback. 

- 16:04:43 | mindx
  → Replace manual combobox with reusable component Introduces a new reusable and customizable combobox component for both single and multiple selection, replacing the previous manual implementation. Simplifies form integration and improves maintainability by standardizing UI logic. Enhances flexibility for future input needs and ensures consistent styling and validation across the app. 

- 10:29:12 | mindx
  → Refactors maintenance category provider API integration Standardizes the maintenance category provider endpoint path and cleans up unused debug output. Updates frontend to use the new endpoint and integrates a dedicated maintenance category component for improved maintainability and reusability in the maintenance form UI. 

- 08:20:37 | mindx
  → Adds active/deleted fields and API for maintenance categories Introduces isDeleted and active properties to maintenance category data structures and entities for better status tracking. Implements an endpoint to fetch active maintenance categories, updates mapping and service logic accordingly, and enhances the maintenance form UI with a dynamic combobox for selecting maintenance categories. These changes improve maintainability and set the stage for advanced filtering and validation in asset management workflows. 

- 07:48:07 | mindx
  → Refactors maintenance request creation form and schema Improves the maintenance request creation page by updating form validation, default values, and UI text for clarity and correctness. Refines schema validation rules and types to better reflect required fields and user input, enhancing reliability and user experience. 

- 07:17:51 | mindx
  → test hook final 03
  - **Time**: 07:08:02
  - **Project**: mindx
  - **Message**: test hook final 02

  - **Time**: 07:07:11
  - **Project**: mindx
  - **Message**: test hook final

---

### Date: 2026-04-13

- **Time**: 06:14:21
- **Project**: Nguyenhao15
- **Message**: chore(obsidian): update vault - 2026-04-13 06:14:21

# Daily Work Log## 2026-04-10

- []
- []
- [PersonalTracking] test auto daily log
- []
- [PersonalTracking] test hook again

---

### Date: 2026-04-11 00:06:46

- **Project**: mindx
- **Message**: test hook again

---

### Date: 2026-04-11 00:12:25

- **Project**: mindx
- **Message**: test hook again

---

### Date: 2026-04-11 08:29:20

- **Project**: PersonalTracking
- **Message**: test with sha

---

### Date: 2026-04-11 08:32:07

- **Project**: mindx
- **Message**: feat: Add endpoint to update maintenance status in MaintenanceController

---

### Date: 2026-04-11 09:29:07

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 09:33:55

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 09:45:31

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 09:45:32

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 09:46:39

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 09:52:27

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 09:52:30

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 09:52:32

- **Project**: Mobile
- **Message**: chore: initial obsidian vault as a dev-log repo

---

### Date: 2026-04-11 10:16:48

- **Project**: mindx
- **Message**: test hook again

---

### Date: 2026-04-11 10:18:53

- **Project**: mindx
- **Message**: feat: Add endpoint to update maintenance details in MaintenanceController

---

### Date: 2026-04-11 10:33:07

- **Project**: Mobile
- **Message**: first commit

---

### Date: 2026-04-11 10:33:40

- **Project**: Mobile
- **Message**: chore: initialize obsidian vault as a repo

---

### Date: 2026-04-11 10:44:13

- **Project**: Mobile
- **Message**: chore(obsidian): update vault - 2026-04-11 10:44:13

---

### Date: 2026-04-11 10:45:35

- **Project**: Mobile
- **Message**: chore(obsidian): update vault - 2026-04-11 10:45:35

---

### Date: 2026-04-11 10:49:57

- **Project**: Mobile
- **Message**: chore(obsidian): update vault - 2026-04-11 10:49:57

---

### Date: 2026-04-11 11:42:54

- **Project**: mindx
- **Message**: feat: Implement maintenance workflow for proposal management and soft delete functionality

---

### Date: 2026-04-11

- **Time**: 15:04:30
- **Project**: mindx
- **Message**: Rebase modules

- **Time**: 16:46:42
- **Project**: mindx
- **Message**: feat: Implement maintenance workflow for proposal management and soft delete functionality Add maintenance proposal workflow and soft delete support Introduces a workflow controller for managing maintenance proposals, enabling batch proposal creation and soft deletion of proposals. Enhances proposal update logic and aligns service interfaces for clearer separation of workflow and proposal management concerns. Facilitates better maintainability and data integrity by allowing proposals to be soft deleted instead of permanently removed.

- **Time**: 16:57:22
- **Project**: mindx
- **Message**: Revert "Rebase modules" This reverts commit 4c2eb12b8c8d7f1373937d97bfb73ce83d45b8f3.

---

### Date: 2026-04-12

- **Time**: 08:33:20
- **Project**: mindx
- **Message**: Refactors auth logic into core module and updates imports Modularizes authentication by moving related logic, schemas, and API calls under a core auth directory, improving project structure and maintainability. Updates all affected imports and adds new path aliases for cleaner code referencing. Also removes an unused session component and cleans up minor formatting.

- **Time**: 08:58:30
- **Project**: mindx
- **Message**: Modularizes auth and department features Refactors authentication and department-related code into dedicated module directories to improve project structure and maintainability. Updates imports across the codebase to match new paths and enhances type safety in forms. No functional changes to business logic.

- **Time**: 09:13:06
- **Project**: mindx
- **Message**: Refactors department schema import structure Moves department schema and related types to a more appropriate module directory to improve code organization and modularity. Updates all relevant imports to reflect the new path, reducing coupling between validation and feature modules.

- **Time**: 09:25:00
- **Project**: mindx
- **Message**: Refactors department module structure and typing Moves department-related pages and components into a dedicated module for better organization and maintainability. Updates department data types to use booleans instead of strings for certain fields, improving type safety and logic clarity. Introduces a central export and constants file for module-related paths.

- **Time**: 09:44:40
- **Project**: mindx
- **Message**: Refactors position and working field modules for better structure Moves position and working field related logic, components, and hooks into dedicated module directories under a core structure, improving maintainability and code organization. Updates imports throughout to match the new structure. Refactors working field form logic to use strongly typed boolean values for the active field, aligning with updated schema validation and improving type safety.

- **Time**: 16:30:55
- **Project**: mindx
- **Message**: Moves profile components under auth module structure Improves project organization by relocating profile-related components into the authentication module and updating import paths for consistency. Enhances maintainability and clarifies module boundaries.

- **Time**: 17:07:10
- **Project**: mindx
- **Message**: Refactors admin and basement modules into feature folders Improves codebase structure by moving admin and basement logic, hooks, APIs, and schemas into dedicated feature-based directories. Updates imports across the codebase to reflect the new locations, enhancing maintainability and modularity. Removes a redundant auth index file and introduces dedicated route definitions for authentication pages to clarify routing.

- **Time**: 17:22:23
- **Project**: mindx
- **Message**: Refactors attachment feature into modular structure Moves attachment-related components, hooks, and actions into a dedicated module to improve project organization and maintainability. Updates imports throughout the codebase to reflect the new structure, enabling better separation of concerns and easier future development.

- **Time**: 18:15:11
- **Project**: mindx
- **Message**: Refactors document-related code into modular structure Organizes all document and process flow logic, components, hooks, and queries under a dedicated feature module to improve maintainability and clarity. Updates imports throughout the codebase to reflect the new locations. Enhances project structure for scalability and future development.

- **Time**: 18:51:06
- **Project**: mindx
- **Message**: Refactors tag management and restructures routing Modularizes tag-related logic and components by relocating them under a unified documentation module, improving maintainability and separation of concerns. Introduces dedicated route components for admin and documentation flows, streamlining navigation and access control. Cleans up imports, removes unused components, and updates menu paths for consistency with the new structure. Enhances scalability and clarity of project architecture by grouping related functionalities, making future development and onboarding easier.

- **Time**: 18:55:26
- **Project**: mindx
- **Message**: Moves user form components to admin module and cleans up Relocates user form and related components to a more appropriate admin directory for improved project structure and maintainability. Removes an unused internal working system component to reduce clutter.

- **Time**: 19:46:55
- **Project**: mindx
- **Message**: Refactors constants structure and adds Home page Moves shared constants to a module-specific location to improve organization and maintainability. Introduces a new Home page listing available modules and updates imports to reflect the new constants paths. Enhances onboarding experience by providing a central landing page for navigation.

- **Time**: 22:01:19
- **Project**: mindx
- **Message**: Unifies API endpoint constants and enhances homepage UI Centralizes and refactors API endpoint constants for consistency and easier maintenance across modules. Updates backend and frontend routes to introduce an asset namespace for maintenance-related APIs. Redesigns the homepage UI for better user experience with personalized info and module descriptions. Improves code organization and loading states with React Suspense and lazy loading.

---

### Date: 2026-04-13

- **Time**: 05:54:57
- **Project**: mindx
- **Message**: Adds asset maintenance management module and routes Introduces a new asset maintenance feature with initial page, schema, API layer, hooks, and routing structure. Enables future expansion for asset maintenance operations. Also refactors utility hooks to a more logical directory for improved code organization.
