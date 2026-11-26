# Meilisearch for TOS 7

Meilisearch indexes JSON documents and serves full-text search over HTTP. This package uses the upstream 1.58.0 image on x86_64 and aarch64.

1. Install the package for your architecture in App Center. The API listens on port `19211`. Run `curl http://<NAS-IP>:19211/health` and expect `{"status":"available"}`.
2. Open a terminal in the `meilisearch` service using Docker Manager. Read `/var/lib/tos-meilisearch/data/.master-key` and put it in the `Authorization: Bearer ...` header for administrative API requests.
3. Create an index by posting `{"uid":"books","primaryKey":"id"}` to `/indexes`. Post a JSON array of records to `/indexes/books/documents`, wait for the task reported by the response to finish, then search through `/indexes/books/search`. Generate index-scoped keys for clients and keep the master key for administration.

The app starts in production mode. Use its HTTP API or an independent client. Keep the endpoint on a trusted LAN or put it behind an HTTPS reverse proxy before exposing it to clients outside that network.

Indexes, generated credentials, dumps and snapshots reside under `/var/lib/tos-meilisearch/data`, backed by the TOS app's `/data` directory. Use the documented dump and snapshot APIs for application-aware backups. To remove all local contents, delete any retained data directory and backup copies after uninstalling the package.

[Privacy policy](PRIVACY.md) · [Meilisearch API documentation](https://www.meilisearch.com/docs/reference/api/overview) · [Upstream source and license](https://github.com/meilisearch/meilisearch/tree/v1.58.0)
