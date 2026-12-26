# Microsoft Sentinel Workspace Configuration

## 1. Overview

After preparing the Azure storage infrastructure, I configured the Log Analytics workspace and Microsoft Sentinel for Project 04.

The workspace provides a central location for collecting and analysing Azure administrative activity. This data is required for the storage account change detection rule.

## 2. Log Analytics Workspace

I used a dedicated Log Analytics workspace for the project.

| Setting | Value |
|---|---|
| Workspace name | `law-fr-soc-p04` |
| Resource group | `rg-fr-soc-p04` |
| Region | Australia East |
| Purpose | Collect and analyse Azure activity logs |

## 3. Microsoft Sentinel Configuration

I enabled Microsoft Sentinel on the Log Analytics workspace.

This provided the security monitoring environment needed to create KQL detection queries, configure analytics rules and investigate generated incidents.
* Microsoft Sentinel successfully connected to the project workspace.*

![Microsoft Sentinel connected to the Log Analytics Workspace](../Screenshots-Sanitized/03-Sentinel-Workspace-Connected.png)

* Workspace connection details in Microsoft Sentinel.*

![Microsoft Sentinel workspace connection details](../Screenshots-Sanitized/08-sentinel-workspace-connection-details.png)

## 4. Azure Activity Data Connector

I installed and configured the Azure Activity data connector in Microsoft Sentinel to collect administrative activity from the Azure environment.

The connector provides visibility into operations performed on Azure resources, including resource creation and configuration changes.

After configuring the connector, I checked the `AzureActivity` table in the Log Analytics workspace.

Initially, the query returned no results. I allowed time for data ingestion and checked again. Azure Activity records subsequently became available.

* Azure Activity records successfully appearing in the Log Analytics workspace.*
![Live Azure Activity records ingested into the workspace](../Screenshots-Sanitized/03-live-azure-activity-ingestion.png)



## 5. KQL Ingestion Validation

I used Kusto Query Language (KQL) to confirm that Azure Activity records were reaching the workspace.

The following query displays the latest available records:

```kql
AzureActivity
| sort by TimeGenerated desc
| take 20
```

After records appeared, I reviewed the available fields to understand how Azure administrative operations were represented.

| Field | Purpose |
|---|---|
| `TimeGenerated` | Shows when the activity record was generated |
| `OperationNameValue` | Identifies the Azure operation |
| `ActivityStatusValue` | Shows the operation status |
| `Caller` | Identifies the account or identity performing the activity |
| `ResourceId` | Identifies the affected Azure resource |
| `CorrelationId` | Helps relate activity records to an operation |

These fields were important for developing the storage account write detection query.

## 6. Reviewing Azure Administrative Activity

I used the collected records to understand the administrative activity associated with the Azure environment.

The review helped me identify the information required to investigate a storage account change:

- What operation was performed?
- Was the operation successful or unsuccessful?
- Which identity performed the operation?
- Which Azure resource was affected?
- When did the activity occur?

I used this information when developing the detection logic for successful storage account-level write operations.

## 7. Data Collection Verification

The appearance of records in the `AzureActivity` table confirmed that Azure Activity data was reaching the workspace.

The initial absence of results was an important troubleshooting observation. It highlighted the need to allow for ingestion time and verify the data before assuming that the connector was not working.

## 8. Outcome

The Log Analytics workspace and Microsoft Sentinel were configured for Project 04.

The Azure Activity data connector was configured, and records were successfully received in the `AzureActivity` table. I also reviewed the key fields needed for monitoring and investigating Azure administrative operations.

This completed the workspace and data collection preparation. The next stage was to develop and validate the KQL detection for successful account-level write operations affecting the monitored storage account.
