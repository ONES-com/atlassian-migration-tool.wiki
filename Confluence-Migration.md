# Confluence Migration

## Confluence Server or Data Center

1. Download the current Linux AMD64 package from [GitHub Releases](https://github.com/ONES-com/atlassian-migration-tool/releases/latest).
2. Confirm the [version, infrastructure, and network requirements](Infrastructure-and-Network-Requirements).
3. Prepare the database type, JDBC URL, username, password, Confluence version, and attachment path.
4. Start the migration tool and choose the Confluence product type.
5. Create a migration task, select the target team and spaces, map users, and start the migration.
6. Complete the [post-migration steps](After-Migration).

Follow the [Migration Tool Guide](https://docs.ones.com/import-data-into-ones/migration-tool-guide/) for the current detailed procedure.

## Confluence Cloud

The tool must run on a server that can access both Confluence Cloud and the ONES server. Follow the [Atlassian Cloud Migration Guide](https://docs.ones.com/import-data-into-ones/atlassian-cloud-migration-guide/) to link Confluence, select spaces, configure user mapping, and start the migration.

Never post API tokens, cookies, administrator credentials, private URLs, or customer data in GitHub Issues or Discussions.
