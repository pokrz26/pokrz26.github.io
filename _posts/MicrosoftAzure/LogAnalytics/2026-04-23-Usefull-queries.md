---
title: Useful Log Analytics Queries
date: 2026-12-01 09:11:04 +0100
categories: [Microsoft Azure, Log Analytics]
tags: [log analytics, azure, kusto, queries]
description: A collection of useful Log Analytics queries for managing and analyzing Azure diagnostics.
---

## AzureDiagnostics

### Get diagnostic grouped by rules and hosts

```sql
AzureDiagnostics
| summarize count() by host_s, ruleName_s
```

### Get diagnostic grouped by rules for specific host

```sql
AzureDiagnostics
| where host_s == '<host-name>'
| summarize count() by ruleName_s
```

### Get diagnostics fer specific host and rule

```sql
AzureDiagnostics
| where host_s == '<host-name>'
| where ruleName_s == '<rule-name>'
```

### Get rule hits grouped by request details

```sql
AzureDiagnostics
| where host_s == '<host-name>'
| where ruleName_s == '<rule-name>'
| summarize count() by requestUri_s, details_msg_s, details_data_s, details_matches_s
```

### Compare rule hits with the final blocking decision

Join rule hits with the blocking evaluation for the same tracking reference to see the final action alongside the rule action. A `-` means no matching blocking evaluation was found. The end time below is inclusive and represents midnight at the start of November 30.

```sql
let startTime = datetime(2026-11-01);
let endTime = datetime(2026-11-30);
let hostFilter = '<host-name>';
let ruleNameFilter = 'Microsoft_DefaultRuleSet-2.2-SQLI-942160';
AzureDiagnostics
| where TimeGenerated between (startTime .. endTime)
| where host_s == hostFilter
| where ruleName_s == ruleNameFilter
| join kind=leftouter (
  AzureDiagnostics
  | where TimeGenerated between (startTime .. endTime)
  | where host_s == hostFilter
  | where ruleName_s == "Microsoft_DefaultRuleSet-2.2-BLOCKING-EVALUATION-949110"
  | project trackingReference_s, BlockingAction=action_s
) on trackingReference_s
| extend FinalDecision = coalesce(BlockingAction, "-")
| summarize Count=count()
  by requestUri_s,
    details_msg_s,
    details_data_s,
    details_matches_s,
    action_s,
    FinalDecision
| order by Count desc
```

### Get diagnostics for a specific date range

```sql
AzureDiagnostics
| where TimeGenerated between (datetime(2026-09-01) .. datetime(2026-09-30))
| where host_s == '<host-name>'
| where ruleName_s == '<rule-name>'
| summarize count() by requestUri_s, details_msg_s, details_data_s, details_matches_s, action_s
```

### Get diagnostics for hosts a specific date range

```sql
AzureDiagnostics
| where TimeGenerated between (datetime(2026-09-01) .. datetime(2026-09-30))
| where host_s in ('<host-name-1>', '<host-name-2>', '<host-name-3>', '<host-name-4>')
| where ruleName_s == '<rule-name>'
| summarize count() by requestUri_s, details_msg_s, details_data_s, details_matches_s, action_s
```
