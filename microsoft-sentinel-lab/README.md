# Microsoft Sentinel Lab

Hands-on SIEM lab: building a Microsoft Sentinel workspace, controlling ingestion cost, and connecting a first data source.

## Workspace build

- Resource group dedicated to the lab, Central US.
- Log Analytics workspace on pay-as-you-go (per GB) pricing.
- Microsoft Sentinel enabled on the workspace with the free trial.
- **Daily ingestion cap set to 1 GB/day** before connecting any data — cost control first, so a noisy connector cannot run up the bill.

Key learning: Sentinel is cloud-native SIEM/SOAR on top of Log Analytics. There is no on-premises server to install; data connectors bring logs in, analytics rules detect threats, hunting queries search with KQL, and Workbooks visualize the data.

## Concepts practiced

- **Data connectors** bring data in from Azure services, Microsoft 365, and third-party sources.
- **Data Collection Rules (DCRs)** decide what data is collected, how it is filtered/transformed at ingestion, and where it lands — protecting both cost and query quality.
- **Custom detection (analytics) rules** tailor monitoring to an organization's specific environment and threats, beyond the built-in rule templates.
- **ITSM integration** (for example ServiceNow) streams Sentinel incidents into the ticketing workflow so security and IT teams work one queue.
- **Workbooks** visualize Sentinel data for dashboards and investigations.

## Cost and lifecycle notes

- Free trial covers a daily ingestion allowance; the 1 GB/day cap stays on regardless.
- Sentinel is moving to the Microsoft Defender portal; the workspace must be connected there to keep using it after the Azure portal experience retires.
- Lab cleanup is scheduled before the trial window ends so nothing bills unexpectedly.

## Retail scenario mapping

For an online retailer handling sensitive customer and payment data: Sentinel centralizes security logs, custom detection rules watch for environment-specific threats (unusual sign-ins, privilege changes, policy changes), and Workbooks give leadership a live security picture — with ingestion caps keeping cost predictable.

## Azure Activity connector (Jan 2, 2027)

- Installed the **Azure Activity** solution from the Sentinel Content hub in the Microsoft Defender portal (the Azure portal Content hub now redirects there). The solution brings 1 data connector, 2 Workbooks, 14 analytic rule templates, and hunting queries.
- Connected the subscription through the diagnostic-settings pipeline: an Azure Policy assignment, **"Configure Azure Activity logs to stream to specified Log Analytics workspace"**, scoped to the subscription, pointing at the Sentinel workspace, with a remediation task and a system-assigned managed identity (Monitoring Contributor + Log Analytics Contributor).
- Key learning: the policy both creates the diagnostic setting now (remediation) and keeps it in place — if the log pipeline is removed, policy puts it back. An audit trail nobody can quietly switch off.
- Generated a harmless test event (a resource-group tag change) to verify ingestion.
- Opened the **Azure Activity Workbook** template: top active resource groups, activities over time, caller activities, failures and warnings. Charts populate once Activity logs land in the `AzureActivity` table.
- Verified ingestion with KQL against the `AzureActivity` table: rows returned for the diagnostic-settings creation and the policy's DeployIfNotExists action, all Success. Connector proven end to end — policy created the pipeline, remediation completed, logs landed in Sentinel.

## Proof

![Policy remediation Complete, 1 of 1](01-policy-remediation-complete.png)

*Policy remediation Complete, 1 of 1*

![KQL rows in AzureActivity table](02-azureactivity-kql-rows.png)

*KQL rows in AzureActivity table*

![Azure Activity Workbook saved](03-workbook-saved.png)

*Azure Activity Workbook saved*

![Workbook charting live activity](04-workbook-live.png)

*Workbook charting live activity*
