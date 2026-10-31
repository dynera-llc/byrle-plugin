# Security

This plugin contains no server code, no credentials, and no customer data — it is Markdown and a
JSON pointer to Cellaronomy's production MCP endpoint (`https://app.cellaronomy.com/mcp`). All
authentication happens over OAuth directly between your AI app and Cellaronomy; the plugin never
sees or stores a credential.

## Reporting a vulnerability

If you find a security issue in this plugin (for example, something in `.mcp.json` or the skill
that could mislead a user or an AI app into an unsafe action), email **appsupport@dynera.com**
with a description and, if possible, steps to reproduce. For a vulnerability in the Cellaronomy
service itself (not this plugin), report it the same way.

Please do not open a public GitHub issue for a security report.
