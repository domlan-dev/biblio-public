# Biblio

Biblio organizes and stores PDF documents. It combines a [.NET 10 web application](https://hub.docker.com/r/domlan/biblio) with [OCR](https://hub.docker.com/r/domlan/biblio-ocr) and [deep learning](https://hub.docker.com/r/domlan/biblio-deeplearning) services.

PostgreSQL stores configuration, MongoDB and GridFS store documents and files, Redis provides caching, and RabbitMQ handles background tasks.

## Getting started

Install Docker with Docker Compose, then clone the public repository:

```bash
git clone https://github.com/domlan-dev/biblio-public.git
cd biblio-public
```

Review `.env`: set your own credentials and paths, including the PostgreSQL, MongoDB, Redis, RabbitMQ and temporary-data directories. Create all directories referenced by the `PATH_BIBLIO_*` variables and ensure they are accessible to the containers. Do not commit credentials.

Start the services:

```bash
docker compose up -d
```

Open `http://<server-ip>:53478`. Use `docker compose logs -f` to follow startup. For HTTPS, configure TLS termination on a reverse proxy or load balancer.

## Chat assistant and MCP

`docker-compose.yml` also starts Ollama, [ollama-mcp-bridge](https://github.com/jonigl/ollama-mcp-bridge) and [open-meteo-mcp](https://github.com/cmer81/open-meteo-mcp). The bridge reads its MCP servers from `mcp-config.json`. The first startup builds open-meteo-mcp from source and downloads the chat model, so it needs internet access and can take a while.

Optional `.env` variables:

- `BIBLIO_CHAT_MODEL`: Ollama model used by the chat (default `qwen3.5:4b`).
- `OLLAMA_URL`: use an existing Ollama server instead of the bundled one (default `http://ollama:11434`), for example `http://host.docker.internal:11434` with Docker Desktop.

Biblio's MCP endpoint is `http://<server-ip>:53478/mcp`. It is **unauthenticated**: do not expose Biblio to untrusted networks. The bridge is published only on `127.0.0.1:8000`.

## Saved searches

Save a search from the search bar. In **Preferences > Saved searches**, rename or delete searches and choose which ones appear on Home. For document searches, configure sums, averages, minimums or maximums of numeric or amount metadata; the same metadata can be used once per calculation. Home tiles show the selected results over all matching documents, not just the current page. Missing or invalid values are excluded; an empty result is shown as a dash.

## Schema extraction rule assistant

In the schema metadata step, use the PDF preview to select fields on any page. New fields are saved only when their configuration is confirmed. For an existing schema, reselect the original PDF; its page dimensions must match the schema, but matching dimensions do not prove it is the correct document.

Open a saved schema and select a field to use the extraction rule assistant. Select the original PDF or up to ten similar samples (10 MB each). The assistant suggests labels, positions and, for numeric samples, an optional value regex. Suggestions are heuristic: review and edit them, then simulate against the samples and existing rules before confirming. Confirmed rules are appended, not replaced, and apply to all documents using the selected tag and metadata. Save or discard other pending field edits separately.

The assistant analyzes one page per sample, with a limit of 500 text fields per page. Image-only PDFs need text recognition first. Preview and sample PDFs are not stored, but the text analyzer may log extracted text.

Schema extraction reads each configured field from its own page; for repeated metadata, the first value in page order is used. A missing configured page causes an error. New imports evaluate extraction rules on every page; existing documents and schemas are not automatically backfilled.

## Tenants

In Preferences, create a tenant with the standard defaults or select an existing one. The selected tenant becomes the default for subsequent sessions.

Deleting the current tenant requires two confirmations and permanently removes its PostgreSQL records, MongoDB documents and GridFS attachments and thumbnails. Deletion is blocked if another tenant references a GridFS file. Backups and temporary AI training files are not deleted. Another tenant becomes the default, or a new one is created if needed.

Do not run other data-changing operations during deletion. PostgreSQL and MongoDB do not share a transaction; a failure can leave partial deletion. Check the logs and both databases before retrying.

## Restore

Make a fresh backup before restoring and avoid other data-changing operations during the restore.

- **Default restore:** retains the backup's tenant identifiers and replaces PostgreSQL tables. MongoDB documents and GridFS files with matching IDs are replaced; other MongoDB data remains.
- **Merge the backup into the current tenant:** imports data from all backup tenants into the selected tenant, renaming conflicting codes and updating references. The backup's default tenant preferences replace the current preferences, but the current tenant code, other tenants and global change-over state remain. The backup must contain exactly one default tenant in `Preferences.json`. Backup AI models are not imported; existing models remain but may need retraining.

Older backups may omit extraction rules, saved searches or their aggregates. Missing sections produce warnings and are not imported; inspect the archive and logs if those records were expected.

PostgreSQL and MongoDB do not share a transaction. An interruption or failed rollback can leave a partial restore: check the server logs and both databases before retrying. If a GridFS replacement and its rollback both fail, the logs identify a temporary snapshot of the previous file and chunks. Treat it as sensitive backup data and remove it after recovery.

## Upgrading

Back up your data before upgrading. PostgreSQL migrations run at application startup, including `UpdateSearchViewMeta`, which adds the calculation mode to the saved-search metadata primary key. Check the startup logs and ensure the deployed application contains the migration.

PDF pages are rendered with PDFium and JPEG thumbnails encoded with SkiaSharp. Existing trained models retain the historical 51-by-72-byte prefix of PDFium's BGRx bitmap rather than a conventional grayscale conversion; unpainted background bytes may be unspecified. Changing this input requires validating or retraining existing models.

## Docker Swarm

`stack-compose.yml` is a Docker Swarm stack example. Before deploying, review its settings and replace its example credentials with your own; restrict access to exposed service ports. Prepare shared storage mounted at the same paths on the worker nodes, including the RabbitMQ plugin configuration file referenced by the stack. Configure `.env` for the services.

For the chat assistant, also create `/mnt/swarm-volumes/ollama` and build open-meteo-mcp on every worker, because Swarm does not build images:

```bash
docker build -t open-meteo-mcp:2.5.8 https://github.com/cmer81/open-meteo-mcp.git#786532c01c77aa5e1b915146646a93a4f3c503d9
```

The stack distributes `mcp-config.json` as a Swarm config and does not publish the bridge port. `docker stack deploy` does not read `.env` to substitute variables in the stack file: to change `BIBLIO_CHAT_MODEL` or `OLLAMA_URL`, export them in the shell before deploying.

Then deploy:

```bash
docker stack deploy -c stack-compose.yml biblio
```

Kubernetes requires a separately adapted manifest; the Swarm file is not a Kubernetes manifest.

## Licence

Biblio is proprietary software, for personal use only. Modification and distribution for profit are not permitted. See [LICENSE](LICENSE) and the [full text](https://www.domlan.it/license). Third-party products remain subject to their own licences.

## Issues and suggestions

Report issues or suggestions in the [public issue tracker](https://github.com/domlan-dev/biblio-public/issues).
