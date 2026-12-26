# Azure Environment Assessment

## 1. Business Objective

Before implementing Microsoft Sentinel, I reviewed the Azure environment and identified the resources required for monitoring sensitive Azure Storage account changes.

The purpose of this assessment was to understand the available infrastructure and prepare the environment for log collection, detection development and security investigation.

## 2. Azure Subscription Assessment

I initially worked with the temporary lab environment. Due to its time and access limitations, I decided to continue the practical implementation using my own Azure subscription.

This gave me better continuity and control over the resources used throughout the project.

## 3. Azure Infrastructure Assessment

I prepared the following Azure resources for the project:

| Resource | Name | Purpose |
|---|---|---|
| Resource Group | `rg-fr-soc-p04` | Holds the project resources |
| Log Analytics Workspace | `law-fr-soc-p04` | Collects and stores monitoring data |
| Azure Region | Australia East | Hosts the project resources |
| Microsoft Sentinel | Enabled on the workspace | Security monitoring and investigation |

## 4. Storage Environment Assessment

Two storage accounts were used to establish the monitoring scope.

| Storage Account | Purpose |
|---|---|
| `stfrcustp04pooja01` | Main storage account monitored for configuration changes |
| `stfrcontrolp04pooja01` | Comparison account used to test detection scope |

The comparison account was important because I wanted to check that the detection logic identified changes to the intended account rather than matching unrelated storage resources.

## 5. Monitoring Readiness

The environment was prepared to support the following monitoring activities:

- Collect Azure management activity through the Azure Activity data connector.
- Send the activity records to the Log Analytics workspace.
- Review incoming records in the `AzureActivity` table.
- Use KQL to identify successful storage account-level write operations.
- Configure Microsoft Sentinel analytics rules.
- Investigate alerts and incidents generated during controlled testing.

## 6. Assessment Outcome

The Azure environment was successfully prepared for the Sentinel storage monitoring project.

The resource group, Log Analytics workspace, storage accounts and Microsoft Sentinel provided the foundation for the implementation and detection stages.

## 7. Supporting Evidence

Screenshots showing the Azure subscription, resource group, Log Analytics workspace and Microsoft Sentinel configuration will be added in the evidence documentation stage.


