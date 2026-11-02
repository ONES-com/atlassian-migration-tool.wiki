# After Migration

Complete these steps after the primary data migration finishes.

## Copy Attachments

Attachments are copied after the main migration task. Follow the current configuration and copy procedure in the [Migration Tool Guide](https://docs.ones.com/import-data-into-ones/migration-tool-guide/#6-copy-attachments).

## Rebuild Indexes

Rebuild the ONES search indexes so migrated data becomes fully searchable. Follow [Rebuilding Indexes After Migration](https://docs.ones.com/import-data-into-ones/rebuild-indexes-after-migration/).

## Verify the Result

- Review the migration status and report.
- Verify representative projects or spaces.
- Check users, fields, statuses, comments, attachments, and relationships that are important to your workflow.
- Record any mismatch with the source system.
- Use [GitHub Issues](https://github.com/ONES-com/atlassian-migration-tool/issues) for reproducible problems without sensitive data.
- [Contact ONES](https://ones.com/contact_us/migration) for customer-specific investigation.

## Verify Jira Forms and Workflows

For Jira migrations using [Migration Tool v7.46.1](https://github.com/ONES-com/atlassian-migration-tool/releases/tag/v7.46.1), compare representative projects, issue types, and workflow transitions with the source Jira configuration:

- [ ] Detail forms retain the expected fields, including Reporter, Environment, and Due Date, with the correct hidden and required settings. Fields hidden in Jira remain hidden.
- [ ] The Create form includes Reporter only when Jira's create screen includes it.
- [ ] Custom fields appear only for the projects and issue types defined by their Jira field contexts.
- [ ] Epic Name is mapped to the actual Epic issue type. Other issue types retain it only when their Jira screen configuration includes it.
- [ ] Each transition form has its own field visibility and required rules, including Resolution where required, without settings from unrelated projects, issue types, or transitions.
- [ ] Fields used only on transition screens remain available as hidden detail fields, and their transition requirements are preserved.
- [ ] Layouts contain no duplicate fields, including version fields, and explicit Hidden or Required settings remain intact.

Record any differences using the feedback and support channels above.
