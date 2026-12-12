# Modding Knowledge

The dedicated central home for public, source-attributed multi-game modding databases. Athena and other tools are consumers.

## Available now

The complete pinned LOOT tranche brings the published snapshot to **4,775 entities and 4,875 attributed observations** as of November 15, 2026. This includes all **4,745 plugin rows** of one reviewed CC0 Oblivion masterlist, retained top-level context, Bethesda tool/runtime facts, and seven selected Modrinth projects with eleven public creator accounts and thirteen accepted team memberships. Current counts remain authoritative in the validation manifest below.

This is complete coverage of that single pinned LOOT document, not every mod or every game. LOOT conditions remain unevaluated; provider declarations are not game-tested compatibility. Membership is not sole authorship or a complete creator catalog. [LOOT importer, source provenance and limits](https://github.com/Herbertofury/Modding-Knowledge/blob/main/docs/loot-import.md).

- [Current downloadable SQLite snapshot](https://github.com/Herbertofury/Modding-Knowledge/blob/main/artifacts/modding-knowledge-latest.sqlite.gz)
- [Current integrity, counts and hashes](https://github.com/Herbertofury/Modding-Knowledge/blob/main/artifacts/latest-validation.json)
- [Read-only JSON query and build instructions](https://github.com/Herbertofury/Modding-Knowledge#use-it)
- [Query mod health](https://github.com/Herbertofury/Modding-Knowledge/blob/main/docs/mod-health-query.md#consumer): run `cargo run --locked --bin query_health -- --json --help` for inputs. The command reads an existing snapshot without changing it. With `--json`, read reports on stdout (exit 0) and errors on stderr (2: input; 1: snapshot, evidence limit or output). `unknown` is not a compatibility verdict.
- [Structured records](https://github.com/Herbertofury/Modding-Knowledge/blob/main/data/reviewed-bundle.json)

## Refresh and reliability

A bounded anonymous Modrinth refresh is configured hourly at minute 23 UTC. The first hosted run completed successfully and published a validated database. Source-policy gates, fourteen-request maximum for seven explicitly selected projects, response limits, rate-limit backoff and failure preservation protect the last-good snapshot. GitHub scheduling is not a guarantee of uninterrupted execution or freshness; inspect the receipt before relying on the data. Other providers are not automatically refreshed yet.

- [Last attempt and last success receipt](https://github.com/Herbertofury/Modding-Knowledge/blob/main/data/live/modrinth-refresh.json)
- [Refresh scope and safeguards](https://github.com/Herbertofury/Modding-Knowledge/blob/main/docs/refresh-modrinth.md)
- [Coverage and priorities](https://github.com/Herbertofury/Modding-Knowledge/blob/main/wiki/Coverage.md)
- [Public data rules](https://github.com/Herbertofury/Modding-Knowledge/blob/main/wiki/Rules.md)
- [Native storage API](https://github.com/Herbertofury/Modding-Knowledge/blob/main/docs/storage-api.md)
- [Source inventory](https://github.com/Herbertofury/Modding-Knowledge/blob/main/SOURCES.md)
- [Migration and refresh contract](https://github.com/Herbertofury/Modding-Knowledge/blob/main/docs/migration-refresh.md)

The linked version-controlled documents and manifests are canonical. No exhaustive coverage, hosted HTTP API or native game acceptance is claimed. The original dated snapshot is preserved separately. Missing records never imply safety.