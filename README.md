# Service Health & Estimated Monthly Availability Workbook

Azure Monitor workbook for reviewing Azure Service Health events, current Resource Health, and an incident-derived estimate of monthly platform availability by region.

> **Important:** The availability matrix is not an official Microsoft contractual SLA calculation and does not measure end-to-end application availability. It estimates platform incident time from published Service Health events.

## Repository contents

- `ServiceHealth_SLA_Enhanced.workbook`: editable workbook source for manual import.
- `deploy-ServiceHealth_SLA_Enhanced.json`: ARM template containing the same workbook as compact `serializedData`.
- `LICENSE`: MIT license governing reuse of this example.

When the workbook source changes, regenerate the ARM template payload and verify that the two JSON objects remain structurally equal.

## What is included

- Subscription selector that scopes every Azure Resource Graph query.
- Current-month preview plus the previous two months, aggregated separately by report month and region.
- Estimated availability for Compute, SQL Database, Storage, and Web Apps.
- Month-aware incident details; incidents spanning month boundaries appear in each affected month with minutes clipped to that month.
- Event-history time picker for the Service Health overview only. It does not change the monthly estimate or its incident-detail table.
- Service Health summary tiles and detailed event table.
- Current Resource Health table.
- Calculation, interpretation, and data-retention guidance in the workbook.
- Excel export on all tabular views.

## Prerequisites and permissions

- An Azure subscription and a resource group in which to store the shared workbook.
- Azure CLI for ARM deployment, or permission to import and save a workbook in the Azure portal.
- Permission to create a resource-group deployment, plus **Workbook Contributor** on the target resource group to edit and save the workbook.
- **Reader** access on every subscription selected in the workbook so its Azure resources and health events can be queried.
- **Service Health Security Reader** when sensitive Service Health security-event details must be visible.
- The `Microsoft.Insights` resource provider registered in the deployment subscription.

For read-only use after deployment, grant access to both the workbook and the resources queried by it. Workbook access alone does not grant access to underlying subscription data.

## Recommended deployment

Validate the template first:

```bash
az deployment group validate \
  --resource-group <monitoring-resource-group> \
  --template-file deploy-ServiceHealth_SLA_Enhanced.json
```

Deploy it:

```bash
az deployment group create \
  --resource-group <monitoring-resource-group> \
  --template-file deploy-ServiceHealth_SLA_Enhanced.json
```

The workbook is created in **Azure Monitor > Workbooks** as **Service Health & Estimated Monthly Availability**.

## Manual import

1. Open **Azure Monitor > Workbooks**.
2. Select **New**, then **Edit**.
3. Open **Advanced Editor (`</>`)** and select **Gallery Template**.
4. Replace the existing JSON with the contents of `ServiceHealth_SLA_Enhanced.workbook`.
5. Select **Apply**, then **Save**.

## Parameters and data sources

The workbook currently uses Azure Resource Graph only:

- `Resources` determines which supported resource categories exist in each region.
- `ServiceHealthResources` supplies published Service Health incidents.
- `HealthResources` supplies the latest Resource Health availability status.

The **Subscriptions** parameter scopes all queries. The **Event history (overview only)** parameter affects only the Service Health tiles and general event table. The monthly estimate always calculates the current month and two previous calendar months.

## Recommended monitoring approach

Use this workbook to correlate workload behavior with published Azure platform incidents. It is not a substitute for workload-level availability monitoring, service-level objectives (SLOs), or evidence used to report against an SLA.

If you need to monitor workload availability or report against SLAs, configure Azure Monitor observability for each workload. Define workload health indicators, KPIs, and SLOs; collect end-to-end metrics, logs, traces, dependency telemetry, and synthetic availability results; and alert on workload health. Follow the [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/), [Architecture strategies for designing a monitoring system](https://learn.microsoft.com/en-us/azure/well-architected/operational-excellence/observability), and [Best practices for monitoring and diagnostics](https://learn.microsoft.com/en-us/azure/architecture/best-practices/monitoring).

Use those workload signals as the primary measure of user-facing availability, and use this workbook as supporting context when investigating whether a published Azure incident contributed to an observed impact. Workload owners, platform teams, and Microsoft support contacts can collaborate on the monitoring design when needed.

## Data retention and historical reporting

### Default direct-query window

The workbook does not provision a historical data store.

- Treat the availability matrix as reliable within a **rolling 90-day Service Health history window**. Ninety days is not the same as three complete calendar months, so the oldest month can become partial as events age out. Validate it against the source-incidents table before external reporting.
- The **Current Resource Health** grid is a latest-state snapshot from `HealthResources`. It is not historical input to the availability estimate. The Resource Health portal provides up to 30 days of health history separately.
- Azure Activity Log entries are retained for 90 days by default, but this workbook does not query Activity Log or Log Analytics.

### Move historical reporting to Log Analytics

Exporting Activity Log data does not automatically extend this workbook. It creates a second data source, and the availability and incident queries must be rebuilt for that source.

- **Choose the workspace and retention policy.** Send every subscription that can be selected in the workbook to a common Log Analytics workspace. `AzureActivity` has at least 90 days of default retention; configure longer interactive or total retention according to reporting and compliance requirements.
- **Configure subscription-level diagnostic settings.** In each subscription, open **Azure Monitor > Activity log > Export Activity Logs**, select `ServiceHealth` and `ResourceHealth`, and send them to the workspace. Use policy or infrastructure as code when many subscriptions are in scope.
- **Allow for ingestion delay and verify collection.** Activity Log entries are typically available within 3 to 20 minutes, and a new export can take longer to begin. Collection is not retroactive. Verify collection with:

```kusto
AzureActivity
| where CategoryValue in~ ("ServiceHealth", "ResourceHealth")
| summarize
    Records = count(),
    FirstRecord = min(TimeGenerated),
    LastRecord = max(TimeGenerated)
  by CategoryValue, SubscriptionId
| order by CategoryValue asc, SubscriptionId asc
```

- **Inspect the actual category schema.** The `AzureActivity` structure and populated fields vary by category. Prefer the dynamic `Properties_d` column over the legacy string `Properties` column, and inspect representative records before writing parsers:

```kusto
AzureActivity
| where CategoryValue in~ ("ServiceHealth", "ResourceHealth")
| project TimeGenerated, CategoryValue, SubscriptionId, Properties_d
| take 20
```

- **Create Logs-backed workbook queries.** Add a Log Analytics workspace parameter or bind query items to the chosen workspace. Recreate the current incident filters, service and region normalization, tracking-ID deduplication, unresolved-incident handling, month-boundary clipping, and monthly aggregation against `AzureActivity`.
- **Decide how to handle resource-presence gating.** The current matrix suppresses categories that have no matching resource in a region by querying `Resources`. A Logs query cannot simply reuse that Azure Resource Graph subquery. Either report historical incidents independently of current inventory, supply inventory through a separate data source, or combine results at the workbook layer.
- **Run both versions in parallel.** During the overlap with direct Service Health history, compare tracking IDs, incident start and end times, impacted service and region, clipped monthly minutes, and matrix percentages. Cut over only after expected differences and ingestion latency are understood.
- **Update permissions and cost controls.** Viewers need query access to the workspace in addition to workbook access. Activity Log ingestion is free, but retention beyond the included period and other workspace features can incur charges.

If export was not configured in time, the Service Health REST API can query Service Health events up to one year back. The current workbook does not call that API, so treat it as a separate recovery or backfill path.

Official references:

- [Azure Service Health event retention](https://learn.microsoft.com/azure/service-health/service-health-portal-update#the-retention-of-service-health-events)
- [Azure Resource Health history](https://learn.microsoft.com/azure/service-health/resource-health-overview#history-information)
- [Azure Workbooks access control](https://learn.microsoft.com/azure/azure-monitor/visualize/workbooks-overview#access-control)
- [Export Azure Activity Log](https://learn.microsoft.com/azure/azure-monitor/platform/activity-log#export-activity-log)
- [AzureActivity table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/azureactivity)
- [Manage Log Analytics retention](https://learn.microsoft.com/azure/azure-monitor/logs/data-retention-configure)

## Known limitations

- The estimate covers only the service mappings implemented in the queries and should be validated against service names returned in the target tenant.
- Published platform incidents do not capture application failures, workload configuration issues, all regional dependencies, or contractual SLA exclusions.
- Overlapping independent incidents are summed rather than merged, so the estimate can be conservative.
- Resource-presence gating reflects the currently selected subscriptions, not a historical inventory.
- Tenant-side Azure Resource Graph execution and visual layout should be tested before each release; static JSON validation cannot prove runtime query behavior.
