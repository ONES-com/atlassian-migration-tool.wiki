# Troubleshooting

## Connectivity

Verify both directions before starting:

- Jira or Confluence host to ONES
- ONES host to the migration tool port
- Migration tool `/health` endpoint

Use the current commands in the [Migration Tool Guide](https://docs.ones.com/import-data-into-ones/migration-tool-guide/#3-test-connectivity-between-ones-and-the-migration-tool).

## Logs

Follow [How to Provide Logs When a Migration Fails](https://docs.ones.com/import-data-into-ones/how-to-provide-logs-when-a-migration-fails/) to collect the required logs.

Before sharing any log, remove passwords, tokens, cookies, private URLs, customer data, and other sensitive information.

## High-Risk Maintenance

Database resets and destructive cleanup actions are not ordinary troubleshooting steps. Follow the official [Troubleshooting & Maintenance](https://docs.ones.com/import-data-into-ones/troubleshooting-maintenance/) guidance and contact ONES before performing an action that could remove or overwrite data.
