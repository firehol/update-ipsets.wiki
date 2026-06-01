# update-ipsets Operator Manual

Welcome to the operator manual for **update-ipsets** — a tool that downloads, normalizes, compares, and publishes public IP-based threat and blocking feeds.

## What you'll find here

This manual covers everything you need to deploy, configure, monitor, and maintain update-ipsets:

- **Getting started** — install and run your first instance in minutes
- **Configuration** — the YAML catalog, runtime settings, feed families, and all options
- **Running** — daemon flags, systemd, TLS, authentication, listeners
- **Pipeline** — how feeds flow from download to published output
- **Admin UI** — runtime status, feed inventory, operator actions
- **API reference** — all public endpoints, rate limits, and response formats
- **Monitoring** — OpenTelemetry, Netdata integration, log structure
- **CLI tools** — iprange, query, enable, and cache-merge migration helper
- **Troubleshooting** — common issues and how to fix them
- **Catalog maintenance** — how operators add and validate local catalog feeds

## Reading order

New to update-ipsets? Start here:

1. [About update-ipsets](https://github.com/firehol/update-ipsets/wiki/about-update-ipsets) — what it does and why
2. [Quick Start](https://github.com/firehol/update-ipsets/wiki/quick-start) — get running in 5 minutes
3. [Installation](https://github.com/firehol/update-ipsets/wiki/installation) — production deployment
4. [Configuration Concepts](https://github.com/firehol/update-ipsets/wiki/configuration-concepts) — how the catalog works
5. [Feed Families](https://github.com/firehol/update-ipsets/wiki/feed-families) — the six feed families
6. [Pipeline Overview](https://github.com/firehol/update-ipsets/wiki/pipeline-overview) — how data flows

Then branch to the sections you need.

## For catalog operators

If you maintain a local feed catalog:

1. Read [Feed Families](https://github.com/firehol/update-ipsets/wiki/feed-families) to pick the right type
2. Use [Processor Reference](https://github.com/firehol/update-ipsets/wiki/processors) when a source needs normalization
3. Follow [Step by Step: Add a Feed](https://github.com/firehol/update-ipsets/wiki/step-by-step-add-feed)
4. Check [License Requirements](https://github.com/firehol/update-ipsets/wiki/license-requirements) before publishing redistributed data

## Need help?

- Check [Troubleshooting](https://github.com/firehol/update-ipsets/wiki/common-issues) for common problems
- Browse the [Glossary](https://github.com/firehol/update-ipsets/wiki/glossary) for term definitions
- Read the [API Reference](https://github.com/firehol/update-ipsets/wiki/api-overview) for endpoint details
