# Live Positive Validation – Successful Storage Account Write

## 1. Validation Objective

The objective of this test was to confirm that Microsoft Sentinel could detect a successful storage-account-level write operation against the designated monitored Azure Storage account.

A controlled administrative write operation was performed as part of Project 04 detection validation.

## 2. Detection Details

| Field | Observed Result |
|---|---|
| Target Resource | `stfrcustp04` |
| Operation | `MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE` |
| Activity Status | Success |
| Detection Rule | FR-P04 Sensitive Storage Account Write |
| Data Source | Azure Activity Logs |
| SIEM Platform | Microsoft Sentinel |

## 3. Observed Result

The Azure Activity event recorded a successful storage-account-level write operation against the monitored resource.

Microsoft Sentinel evaluated the activity using the scheduled analytics rule.

The detection generated an alert and an associated incident.

## 4. Validation Outcome

**Result: Successful detection**

The live validation confirmed that the scheduled analytics rule detected a successful storage-account-level write operation against the designated monitored resource.

This demonstrates that the detection logic was functioning as intended during the controlled validation test.

## 5. Security Assessment

This test validates the detection capability only.

A successful configuration-change event does not establish that customer data was accessed, modified or exposed.

Further investigation and approval reconciliation are required to determine whether an observed change was authorised.

## 6. Conclusion

The live positive validation demonstrated that Microsoft Sentinel successfully identified a controlled storage-account write operation and generated an alert with an associated incident.

The detection rule should remain enabled to monitor successful write operations against the designated Azure Storage account.

## 7. Supporting Evidence

The following evidence should be retained:

- Azure Activity event showing the successful storage-account write.
- Microsoft Sentinel analytics rule configuration.
- Microsoft Sentinel alert showing the detected activity.
- Associated Sentinel incident.

Evidence files should be stored in the project's sanitised screenshots directory.
