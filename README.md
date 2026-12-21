# Eon Codex Plugin

Connect Codex to Eon via this plugin. Bundles the Eon MCP server and guided cloud onboarding skills into a single installable package.

## Capabilities

- **Eon MCP server** — 27 tools for multi-cloud backup, recovery, inventory, source account management, backup policies, snapshot browsing, restore jobs, GCP organization/folder onboarding, and resource discovery.
- **AWS onboarding skill** — step-by-step guided workflow to connect AWS source accounts via the Eon CloudFormation template.
- **GCP onboarding skill** — step-by-step guided workflow to connect GCP organizations, folders, and individual projects to Eon.
- **Backup policy creation skill** — guided wizard for creating backup policies (resource selectors, schedules, retention).
- **Cost explorer query skill** — answer customer questions about cloud-resource consumption (GB/month, USD, credits) across accounts, resource types, and time ranges.
- **Ransomware remediation skill** — investigate ransomware, malware, and data-anomaly findings on Eon-protected resources and restore affected resources to their last verified-clean recovery point.

## Installation

Add the Eon marketplace, install the plugin, then sign in to Eon:

```bash
codex plugin marketplace add eon-io/codex-eon-plugin
codex plugin add eon@eon-io
codex mcp login eon
```

`codex mcp login eon` opens your browser for the Eon sign-in. To pick up a new plugin version later, run `codex plugin marketplace upgrade`.

## Skills

| Skill | Description |
|-------|-------------|
| AWS Onboarding | Guide users through connecting AWS source accounts to the Eon platform via the public CloudFormation template. |
| GCP Onboarding | Guide users through connecting GCP cloud accounts (orgs, folders, or individual projects) to the Eon platform. |
| Backup Policy Creation | Guide users through creating a backup policy: type, resource selector, schedules, vaults, and retention. |
| Cost Explorer Query | Answer customer questions about cloud-resource consumption and spend — usage in GB/month or cost in USD/credits, broken down by cloud, resource type, account, or department tag. |
| Ransomware Remediation | Investigate ransomware, malware, and data-anomaly detections, build a per-resource incident report, and run a confirmed bulk restore from the latest clean snapshots. |

## MCP Server

The plugin connects to `https://mcp.eon.io/mcp` via HTTP. Authentication is handled by the Eon platform.

## Links

- [Eon Platform](https://eon.io)
- [Documentation](https://docs.eon.io)

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for attribution and a note on access to the Eon service.
