# Biblio 3.1223

This release consolidates the changes made since version 3.1206.

## 🚀 Improvements
- Added an MCP (Model Context Protocol) server at `/mcp` (Streamable HTTP) to manage documents, schemas, metadata, tags, saved views and other archive entities, with tools for search, statistics and OCR jobs.
- Added a chat assistant sidebar based on a local Ollama-compatible model, with document counts, lists, distributions, metadata calculations and date filters. Every write requires explicit confirmation.
- Added an experimental document anonymization tool: replacement rules per schema field (names, IBANs, fiscal codes, addresses, phone numbers, images and more), selectable replacement fonts and a mandatory review before download.
- Added metadata validation rules to the schema extraction rule assistant, with editable regex templates for numbers, amounts, dates and times.
- Improved schema creation from multiple similar PDFs: positional fields are compared in sequence and varying fields are highlighted as metadata candidates.
- Added Redis and RabbitMQ telemetry to the About dialog.
- Added an anonymous usage report sent at startup (can be disabled, see Notes).
- Optimized the SPA build stage and reduced the image size.

## 🐞 Fixes
- Fixed tenant isolation when reading schema fields, schema bounds, tag metadata and metadata date hints.
- Fixed month/year extraction from text fields, including supplementary salary periods (13th and 14th month) with an explicit date.
- Fixed extraction rules so that all matching label rules are evaluated as alternatives, and refreshed the cached rule count after changes.
- Improved schema field matching across files with small differences in text position, and updated the schema thumbnail from the last processed PDF.
- A valid extraction rule result now takes precedence over the positional schema value, and recognition-only rules add their tags even when the schema already provides tags.
- Fixed processing notifications for bank statements and credit card statements.
- Improved parsing of currency amounts and dates, and handling of a missing or invalid tenant currency or unknown metadata type.

## 🐳 Docker Images

| Image | Tag | Images |
|-------|------|------|
| domlan/biblio | 3.1223 | [Docker Hub](https://hub.docker.com/r/domlan/biblio/tags?name=3.1223) |
| domlan/biblio-ocr | 3.1223 | [Docker Hub](https://hub.docker.com/r/domlan/biblio-ocr/tags?name=3.1223) |
| domlan/biblio-deeplearning | 3.1223 | [Docker Hub](https://hub.docker.com/r/domlan/biblio-deeplearning/tags?name=3.1223) |
| postgres | 14.5-alpine | [Docker Hub](https://hub.docker.com/layers/library/postgres/14.5-alpine) |
| redis | 8.6.1-alpine | [Docker Hub](https://hub.docker.com/layers/library/redis/8.6.1-alpine) |
| redis/redisinsight | 3.2.0 | [Docker Hub](https://hub.docker.com/r/redis/redisinsight/tags?name=3.2.0) |
| rabbitmq | 3.13-management-alpine | [Docker Hub](https://hub.docker.com/layers/library/rabbitmq/3.13-management-alpine) |
| mongo | 8.0.3-noble | [Docker Hub](https://hub.docker.com/layers/library/mongo/8.0.3-noble) |

## ⚠️ Notes

- Back up your data before upgrading. The `AddSchemaFieldAnonymizationRule` and `AddInstallation` PostgreSQL migrations run on application startup; check the startup logs.
- Upgrade all images together: older OCR consumers cannot handle anonymization jobs.
- **Security:** the `/mcp` endpoint is unauthenticated and the application does not authenticate users. Do not expose them to untrusted networks.
- **Telemetry** is enabled by default. It sends an installation ID, the Biblio version, the number of tenants, the current tenant identifier, the total document count and the MongoDB database size; the server also records the sender's IP address for 365 days. No document content or names are sent. Set `BIBLIO_TELEMETRY_ENABLED=false` to disable it.
- **Anonymization** is experimental and does not guarantee that all personal data is removed: review every page. Set `BIBLIO_ANONYMIZATION_ENABLED=false` to disable it. It requires a single UI instance, and replacement data is requested from external services (randomapi.dev, geocoded.me).
- The OCR worker does not log original and replacement values by default in the supplied Compose files. These values may be personal data: enable `BIBLIO_ANONYMIZATION_LOG_VALUES=true` only if needed.
- The chat assistant uses Ollama and ollama-mcp-bridge, now included in `docker-compose.yml` and `stack-compose.yml` with `mcp-config.json`. The first startup downloads the model. Docker Swarm requires additional steps: see the README.
