<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Your Whole Azure Estate with Resource Graph KQL in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-azure-resourcegraph/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-azure-resourcegraph/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-azure-resourcegraph/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-azure-resourcegraph?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/azure-resourcegraph/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-azure-resourcegraph</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker (**Azure Resource Graph**) for DuckDB. Whole-estate Azure inventory via Azure Resource Graph as one DuckDB table function, `resourcegraph_query(kql)`. It runs one KQL query across every subscription the service principal can read (optionally scoped to specific subscriptions) and returns one JSON `result` row per matching resource; extract fields with `json_extract(result, '$.name')` or the `->` / `->>` operators. Each scan is a point-in-time snapshot with no change feed or cursor. A credential-free `kql_recipes` view lists ready-made queries.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/azure-resourcegraph/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'azure' AS azure (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-azure-resourcegraph'
);

-- Bind resourcegraph_query and expose its result column (credential-free;
-- drop LIMIT 0 and attach an azure_graph secret to run the KQL against your
-- estate)
SELECT result
FROM azure.main.resourcegraph_query(
  'Resources | project name, type, location'
)
LIMIT 0;

-- Count resources by type across the estate
SELECT result ->> 'type' AS type, count(*)
FROM azure.main.resourcegraph_query('Resources | project type')
GROUP BY 1
ORDER BY 2 DESC;

-- Query a single subscription by GUID
SELECT result
FROM azure.main.resourcegraph_query(
  'Resources | project name, location',
  subscriptions := '00000000-0000-0000-0000-000000000000'
);
```

## Documentation

- **[Orchard: Query Your Whole Azure Estate with Resource Graph KQL](https://query.farm/products/orchard/connectors/azure-resourcegraph/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/azure-resourcegraph/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
