# Azure Environment Assessment

## 1. Business Objective

Before implementing Microsoft Sentinel, I assessed the Azure environment to identify the infrastructure and resources required to monitor sensitive Azure Storage account configuration changes.

The assessment focused on understanding the available Azure resources, preparing the environment for log collection, and establishing the foundation for security monitoring and investigation.

## 2. Azure Subscription Assessment

The initial practical work was started in a temporary lab environment. Due to time and access limitations, implementation continued using my own Azure subscription.

This provided a consistent environment for deploying resources, configuring Microsoft Sentinel, and carrying out the practical monitoring and validation activities.

## 3. Azure Infrastructure Assessment

The following Azure infrastructure was identified and prepared for Project 04.

| Resource | Configuration |
|---|---|
| Resource Group | `rg-fr-soc-p04` |
| Log Analytics Workspace | `law-fr-soc-p04` |
| Azure Region | Australia East |
| SIEM Platform | Microsoft Sentinel |

The Log Analytics Workspace provides the central location for collecting and querying Azure activity data. Microsoft Sentinel was connected to the workspace to support security monitoring and detection.

![Log Analytics workspace deployment completed successfully](../Screenshots-Sanitized/01-log-analytics-workspace-deployment-success.png)

 Successful deployment of the Log Analytics Workspace.*

![Log Analytics workspace overview](../Screenshots-Sanitized/02-workspace-overview.png)

 Overview of the Project 04 Log Analytics Workspace.*

## 4. Storage Environment Assessment

Two Azure Storage accounts were identified for the monitoring and validation activities.

| Storage Account | Purpose |
|---|---|
| `stfrcustp04pooja01` | Primary monitored storage account |
| `stfrcontrolp04pooja01` | Comparison storage account used for detection exclusion validation |

The primary storage account was selected as the monitoring target. The comparison account was used to test whether the detection logic correctly excluded activity outside the monitored resource scope.

## 5. Monitoring Readiness Assessment

The environment was prepared to support the following monitoring activities:

- Collect Azure Activity Logs through the Azure Activity data connector.
- Store and query activity records in the Log Analytics Workspace using the `AzureActivity` table.
- Identify successful storage account-level write operations.
- Develop Microsoft Sentinel analytics rules to detect relevant configuration changes.
- Generate alerts and incidents for investigation.
- Validate detection scope using the primary and comparison storage accounts.

Detailed connector configuration, detection logic, and validation results are documented in their respective implementation and validation files.

![Microsoft Sentinel connected to the Log Analytics Workspace](../Screenshots-Sanitized/03-Sentinel-Workspace-Connected.png)

## 6. Assessment Outcome

The Azure environment was prepared for Project 04 implementation.

The assessment established the required resource group, Log Analytics Workspace, storage accounts, and Microsoft Sentinel workspace connection. These resources provided the foundation for Azure Activity Log collection, storage account change detection, and security investigation.

## 7. Supporting Evidence

The screenshots included in this document demonstrate the workspace deployment, workspace configuration, and Microsoft Sentinel connection.

Additional evidence relating to Azure Activity ingestion, analytics rules, detection results, incidents, and storage access validation is maintained in the project evidence folder and referenced in the relevant implementation and validation documentation.
