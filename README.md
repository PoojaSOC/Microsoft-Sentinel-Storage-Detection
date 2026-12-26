# Microsoft Sentinel — Azure Security Operations & Threat Detection

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft-Sentinel-6B4FBB?logo=microsoft&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloud-Azure-0078D4?logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Query-KQL-0078D4" />
  <img src="https://img.shields.io/badge/Focus-SOC%20Monitoring-2E8B57" />
</p>

##  Executive Summary

This project focuses on building and validating a Microsoft Sentinel detection to monitor successful management-plane changes to a sensitive Azure Storage Account.

Using Azure Activity logs and Kusto Query Language (KQL), the solution identifies successful storage-account-level write operations against a designated customer-data storage account and generates security incidents for SOC investigation.

**Project Case Reference:** `FR-SENT-04`

##  Business Scenario

FinRetail Global stores sensitive customer information in Azure Storage. The organisation requires its Security Operations Centre (SOC) to identify successful administrative changes to the designated storage account.

The project implements monitoring that distinguishes the sensitive storage account from a comparison account and helps analysts investigate whether detected changes are authorised.

##  Project Objectives

- Monitor Azure Storage Account management activity.
- Detect successful account-level write operations.
- Identify changes affecting the designated sensitive storage account.
- Exclude failed operations, child-resource changes and unrelated accounts.
- Generate Microsoft Sentinel incidents for investigation.
- Validate detection through controlled administrative activity.



##  Project Architecture – Microsoft Sentinel Storage Change Detection

The architecture below illustrates the end-to-end monitoring workflow, from controlled Azure Storage Account changes through log collection and Sentinel detection to SOC incident investigation.

```mermaid
flowchart TD
    A["👨‍💻 Azure Administrator<br/>Controlled Administrative Changes"]

    A --> B["🗄️ Monitored Storage Account<br/>stfrcustp04pooja01"]
    A --> C["🗄️ Comparison Storage Account<br/>stfrcontrolp04pooja01"]

    B --> D["📋 Azure Activity Logs"]
    C --> D

    D --> E["📊 Log Analytics Workspace<br/>law-fr-soc-p04"]

    E --> F["🛡️ Microsoft Sentinel"]
    F --> G["🔎 KQL Detection Query<br/>Successful Account-Level Writes"]

    G --> H["⏱️ Scheduled Analytics Rule<br/>5-Minute Frequency"]

    H --> I["🚨 Security Incidents<br/>2 Incidents Generated"]

    I --> J["👩‍💻 SOC Analyst Investigation"]

    J --> K{"Authorised Test Activity?"}

    K -->|Yes| L["✅ Benign Positive<br/>Security Testing"]

    K -->|No / Unknown| M["🔍 Further Investigation<br/>Verify Change Approval"]

    C -.-> N["Excluded from Monitored<br/>Account Detection Scope"]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B fill:#d1fae5,stroke:#059669,color:#065f46
    style C fill:#fef3c7,stroke:#d97706,color:#92400e
    style D fill:#e0e7ff,stroke:#4f46e5,color:#312e81
    style E fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    style F fill:#ddd6fe,stroke:#6d28d9,color:#4c1d95
    style G fill:#cffafe,stroke:#0891b2,color:#164e63
    style H fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style I fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style J fill:#f3e8ff,stroke:#9333ea,color:#581c87
    style K fill:#fef3c7,stroke:#d97706,color:#92400e
    style L fill:#d1fae5,stroke:#059669,color:#065f46
    style M fill:#ffedd5,stroke:#ea580c,color:#9a3412
    style N fill:#fef3c7,stroke:#d97706,color:#92400e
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


##  Practical Implementation & Evidence

| Implementation Area    | Work Performed                                                             |
| ---------------------- | -------------------------------------------------------------------------- |
| Azure Environment      | Created resource group and Log Analytics workspace                         |
| Azure Storage          | Configured monitored and comparison storage accounts                       |
| Microsoft Sentinel     | Enabled Sentinel in the Log Analytics workspace                            |
| Data Collection        | Connected Azure Activity data connector                                    |
| Detection Engineering  | Developed KQL to identify successful storage-account-level writes          |
| Analytics Rule         | Created and enabled a scheduled detection rule                             |
| Incident Investigation | Generated and reviewed two Sentinel incidents                              |
| Validation             | Classified authorised test incidents as Benign Positive – Security testing |

Detailed implementation records, KQL and sanitised screenshots will be linked from the project documentation folders.

##  Detection & Validation Results

| Validation Activity | Result |
|---|---|
| Controlled storage write tests | ✅ 2 completed |
| Sentinel incidents generated | ✅ 2 incidents |
| Incident classification | Benign Positive |
| Investigation determination | Security testing |
| Comparison account | Excluded from detection scope |
| Blob access verification | Checked using storage diagnostic logs |

Both incidents were generated through authorised testing and reviewed in Microsoft Sentinel. The results demonstrate that the detection successfully responded to the controlled management-plane write operations.

> **Note:** A successful storage-account write is an investigation signal, not proof of malicious activity or compromise.


##  Technologies Used

| Technology                    | Purpose                                       |
| ----------------------------- | --------------------------------------------- |
| Microsoft Azure               | Cloud infrastructure                          |
| Azure Storage Account         | Storage resources under monitoring            |
| Azure Monitor / Activity Logs | Management activity collection                |
| Log Analytics Workspace       | Centralised log storage and querying          |
| Microsoft Sentinel            | SIEM and incident management                  |
| Kusto Query Language (KQL)    | Detection query development                   |
| GitHub                        | Project documentation and evidence management |


##  Security Considerations

- Testing was performed using authorised administrative activity.
- Storage configuration and access checks are documented separately.
- Public evidence must be sanitised to remove sensitive identifiers.
- Synthetic test data is distinguished from live Azure activity.
- A successful storage-account write is an investigation signal, not proof of data exposure.


##  Project Information

**Project:** Microsoft Sentinel Storage Change Detection

**Focus Areas:** Cloud Security | SIEM | KQL | Detection Engineering | Incident Investigation

**Environment:** Microsoft Azure




