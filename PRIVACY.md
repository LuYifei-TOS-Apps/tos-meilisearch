# Meilisearch for TOS privacy policy

Meilisearch processes documents you send to its API, stored indexes, search requests, asynchronous task metadata, API keys, and the generated master key. Documents, indexes, and task records stay in the app-data directory. Docker Manager may retain request and runtime metadata in service logs. The package maintainer does not receive this information.

The package turns off Meilisearch's built-in analytics. Basic indexing and search use the local service. Setting up an external embedder may send text and authentication information to the configured provider. Configuring a local embedding model may download model files from the configured model repository. Consult those providers before enabling an integration. [Meilisearch configuration](https://www.meilisearch.com/docs/learn/configuration/instance_options)

The service runs as an unprivileged account. Only `/health` is needed without an API key in normal operation. Protect the generated master key, limit client keys to the intended indexes and actions, and restrict access to NAS storage and Docker Manager. Use encrypted transport for access outside a trusted network.

The NAS administrator sets retention for indexes, dumps, snapshots and logs. Administrators can use the Meilisearch API to read, update, export or delete indexed records and revoke API keys. Remove retained backups and app data when deleting the full local copy. Contact the NAS administrator about stored data and use this repository's issue tracker for packaging questions without including credentials or indexed content.
