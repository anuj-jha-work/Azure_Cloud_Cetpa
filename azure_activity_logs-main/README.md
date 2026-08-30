### Azure Logging, Auditing & Diagnostic Diagnostics

This repository provides clear screenshot documentation and functional validations for Azure Virtual Machine infrastructure auditing, security tracking, and event log ingestion. 

### ⚙️ 1. Host Diagnostic Settings Configuration

* **Log Collection Policy**: Configuration of Azure VM Guest Diagnostic settings capturing application, security, and system layers.
* **Audit Enforcement**: Selection criteria verifying that Audit failure, Application error, and System critical diagnostics are properly checked for pipeline routing.

### 🛡️ 2. Windows Event Viewer & Authentication Failures

* **Failed Login Tracking**: In-depth captures from the Windows Security Log identifying **Event ID 4625** (An account failed to log on).
* **Sign-in Analysis**: Granular task timelines tracking systematic connection failures, logon statuses, and unauthorized host interaction timestamps.

### 🧪 3. Synthetic Event Generation

* **Command Line Injection**: Execution logs utilizing the Windows administrative eventcreate syntax to generate custom telemetry events.
* **Telemetry Verification**: Creation of artificial INFORMATION events under Event ID 100 and Source: LabTest to trigger monitoring rule engines.

### 🔍 4. Azure Log Analytics & KQL Queries

* **Log Workspace Integration**: Live querying environment on the analyticstest Azure Log Analytics Workspace workspace.
* **Kusto Query Language (KQL)**: Validation of active data ingestion streams filtering custom events through dedicated syntax loops: 

kusto

Event
| where Source == "LabTest"
| where EventID == 100
| order by TimeGenerated desc

Use code with caution.