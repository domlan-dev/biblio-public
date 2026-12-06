# Biblio 3.1206

This release consolidates version 3.1205.

## 🚀 Improvements
- Added a schema extraction rule assistant to suggest and simulate rules using PDF samples.
- Added a multi-page PDF preview for schema fields and metadata extraction across document pages.
- Added the option to merge a backup into the current tenant, resolving conflicting codes and updating related references.
- Improved tenant creation and deletion, restore progress and error reporting.
- Enabled multiple calculations for the same metadata in saved document searches.
- Upgraded the main application to .NET 10 and the MongoDB driver; switched JPEG thumbnail encoding to SkiaSharp.

## 🐞 Fixes
- Improved restore handling for existing MongoDB documents and GridFS files, including rollback and failure reporting.
- Prevented tenant deletion when GridFS files are referenced by another tenant.
- Corrected saved-search metadata handling to distinguish calculations for the same metadata.

## 🐳 Docker Images

| Image | Tag | Images |
|-------|------|------|
| domlan/biblio | 3.1206 | [Docker Hub](https://hub.docker.com/r/domlan/biblio/tags?name=3.1206) |
| domlan/biblio-ocr | 3.1206 | [Docker Hub](https://hub.docker.com/r/domlan/biblio-ocr/tags?name=3.1206) |
| domlan/biblio-deeplearning | 3.1206 | [Docker Hub](https://hub.docker.com/r/domlan/biblio-deeplearning/tags?name=3.1206) |
| postgres | 14.5-alpine | [Docker Hub](https://hub.docker.com/layers/library/postgres/14.5-alpine) |
| redis | 8.6.1-alpine | [Docker Hub](https://hub.docker.com/layers/library/redis/8.6.1-alpine) |
| redis/redisinsight | 3.2.0 | [Docker Hub](https://hub.docker.com/r/redis/redisinsight/tags?name=3.2.0) |
| rabbitmq | 3.13-management-alpine | [Docker Hub](https://hub.docker.com/layers/library/rabbitmq/3.13-management-alpine) |
| mongo | 8.0.3-noble | [Docker Hub](https://hub.docker.com/layers/library/mongo/8.0.3-noble) |

## ⚠️ Notes

Back up your data before upgrading. The `UpdateSearchViewMeta` PostgreSQL migration runs on application startup; check the startup logs. Existing documents and schemas are not automatically backfilled with the new multi-page extraction behavior.
