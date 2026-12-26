# Microsoft Sentinel — Azure Security Operations & Threat Detection

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft-Sentinel-6B4FBB?logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloud-Azure-0078D4?logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Query-KQL-0078D4" />
  <img src="https://img.shields.io/badge/Focus-SOC%20Monitoring-2E8B57" />
</p>

## Executive Summary

This project demonstrates the design, implementation and validation of a Microsoft Sentinel detection solution for monitoring successful management-plane changes to a designated Azure Storage Account.

Using Azure Activity Logs and Kusto Query Language (KQL), the solution identifies successful storage-account-level write operations affecting a monitored storage account. Microsoft Sentinel processes these events through a scheduled analytics rule and generates incidents for SOC investigation.

Project Case Reference: FR-SENT-04

##  Business Scenario

FinRetail Global stores sensitive customer information in Azure Storage. The organisation requires its Security Operations Centre (SOC) to monitor administrative changes that could affect the security configuration of its designated storage account.

The objective is to identify successful account-level write operations, distinguish the monitored account from an unrelated comparison account, and provide security analysts with incidents to investigate and reconcile against approved changes.

##  Project Objectives

- Monitor Azure Storage Account management activity.
- Detect successful account-level write operations.
- Identify changes affecting the designated sensitive storage account.
- Exclude failed operations, child-resource changes and unrelated accounts.
- Generate Microsoft Sentinel incidents for investigation.
- Validate detection through controlled administrative activity.
- Distinguish management-plane configuration changes from Blob data-plane access activity.


##  Project Architecture – Microsoft Sentinel Storage Change Detection

The architecture below illustrates the end-to-end monitoring workflow, from controlled Azure Storage Account changes through log collection and Sentinel detection to SOC incident investigation.

```mermaid
flowchart TD
    A["Azure Administrator"]
    B["Monitored Storage Account<br/>stfrcustp04pooja01"]
    C["Comparison Storage Account<br/>stfrcontrolp04pooja01"]
    D["Azure Activity Logs"]
    E["Log Analytics Workspace<br/>law-fr-soc-p04"]
    F["Microsoft Sentinel"]
    G["KQL Detection<br/>Successful account-level writes"]
    H["Scheduled Analytics Rule<br/>Every 5 minutes"]
    I["Security Incidents<br/>2 incidents generated"]
    J["SOC Analyst Investigation"]
    K{"Authorised test activity?"}
    L["Benign Positive<br/>Security Testing"]
    M["Further Investigation<br/>Verify change approval"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
    K -->|Yes| L
    K -->|No / Unknown| M
```


##  Project Roadmap

| Phase | Project Activity                       | Status           |
| ----- | -------------------------------------- | ---------------- |
| 01    | Business requirements and scope        | 🔄 Documentation |
| 02    | Azure resource and storage setup       | ✅ Complete       |
| 03    | Log Analytics and Sentinel integration | ✅ Complete       |
| 04    | Azure Activity log ingestion           | ✅ Complete       |
| 05    | KQL detection development              | ✅ Complete       |
| 06    | Scheduled analytics rule deployment    | ✅ Complete       |
| 07    | Incident generation and investigation  | ✅ Complete       | 
|  08   | Detection validation and evidence documentation | ✅ Complete    | 

##  Practical Implementation & Evidence

| Implementation Area    | Work Performed                                                             |
| ---------------------- | -------------------------------------------------------------------------- |
| Azure Environment      | Created resource group and Log Analytics workspace                         |
| Azure Storage          | Configured monitored and comparison storage accounts                       |
| Microsoft Sentinel     | Enabled Sentinel in the Log Analytics workspace                            |
| Data Collection        | Connected Azure Activity data connector and verified activity log ingestion|
| Detection Engineering  | Developed KQL to identify successful storage-account-level writes          |
| Analytics Rule         | Created and enabled a scheduled analytics rule in Microsoft Sentinel       |
| Incident Investigation | Generated and reviewed Sentinel incidents from controlled write operations  |
| Validation             | Tested detection scope, comparison-account exclusion and Blob data access separately |

Detailed implementation steps, detection logic, validation records and sanitised screenshots are maintained in the project folders.

##  Detection & Validation Results

| Validation Activity | Result |
|---|---|
| Controlled storage write tests | ✅ 2 completed |
| Sentinel incidents generated | ✅ 2 incidents |
| Incident classification | Benign Positive |
| Investigation determination | Security testing |
| Comparison account | Excluded from detection scope |
| Blob upload and download validation | Completed successfully|
| Blob access verification | Checked using storage diagnostic logs |
Both controlled account-level write operations generated separate Microsoft Sentinel incidents. The incidents were reviewed and classified as Benign Positive, with the determination recorded as Security testing.

The comparison account was tested separately to verify that activity outside the targeted detection scope was excluded.

Blob upload and download testing was also completed using a validation file. This was a separate data-plane validation activity and was not treated as proof of the account-level management-plane detection.

Important: A successful storage-account write operation is a security investigation signal. It does not, by itself, establish malicious activity, data exposure or compromise. Analysts must investigate the caller, resource scope, operation and relevant change approval.

Technologies Used

##  Technologies Used

| Technology                    | Purpose                                       |
| ----------------------------- | --------------------------------------------- |
| Microsoft Azure               | Cloud infrastructure and resource hosting     |
| Azure Storage Account         | cloud Storage resources under monitoring      |
| Azure Monitor / Activity Logs | Collection of Azure management-plane activity |
| Log Analytics Workspace       | Centralised log storage and querying          |
| Microsoft Sentinel            | SIEM,, analytics rules and incident management|
| Kusto Query Language (KQL)    | Detection query development and log analysis  |

##  Security Considerations

Testing was performed using controlled administrative activity.

The monitored storage account was distinguished from the comparison account.

Management-plane activity and Blob data-plane activity were validated separately.

Detection alerts were reviewed against the available activity and approval evidence.

Test incidents were classified according to their authorised security-testing context.


## Project Documentation

The repository contains the project requirements, Azure environment assessment, implementation records, detection specification, KQL query, validation results, incident triage notes and supporting screenshots.

## Project Information

Project: Microsoft Sentinel – Azure Storage Change Detection

Project Case Reference: FR-SENT-04

Focus Areas: Cloud Security | SIEM | KQL | Detection Engineering | Security Monitoring | Incident Investigation

Environment: Microsoft Azure

Primary Detection Source: Azure Activity Logs

Detection Platform: Microsoft Sentinel


