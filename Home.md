# Modding Knowledge

The dedicated central home for public, source-attributed multi-game modding databases. Athena and other tools are consumers.

## Available now

The first verified live refresh contains **120 entities and 171 attributed observations**, including five public creator accounts and seven accepted team memberships for Sodium, Lithium and Iris. Membership is not a claim of sole authorship or a complete creator catalog. Bethesda tool/runtime facts and 100 conditional LOOT metadata records with retained source context are also present. Coverage is partial; LOOT conditions are unevaluated and provider declarations are not game-tested compatibility.

- [Current downloadable SQLite snapshot](https://github.com/Herbertofury/Modding-Knowledge/blob/main/artifacts/modding-knowledge-latest.sqlite.gz)
- [Current integrity, counts and hashes](https://github.com/Herbertofury/Modding-Knowledge/blob/main/artifacts/latest-validation.json)
- [Read-only JSON query and build instructions](https://github.com/Herbertofury/Modding-Knowledge#use-it)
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