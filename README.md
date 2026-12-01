<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">NHL Standings, Scores, Play-by-Play & Player Stats in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-nhl/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-nhl/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-nhl/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-nhl?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/nhl/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-nhl</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

NHL standings, scores, play-by-play, and player statistics as ordinary DuckDB tables.
`vgi-nhl` fetches data on demand from the NHL's public, keyless web and stats APIs and
returns typed Arrow data. It needs no credentials, and it does not rehost or persist any
NHL dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/nhl/">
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

ATTACH 'nhl' AS nhl (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-nhl@v0.3.1 vgi-nhl'
);

-- The 2025-26 opener (game 2025020001) ended Florida 3, Chicago 2.
SELECT home_team_abbrev, home_score, away_team_abbrev, away_score
FROM nhl.main.scores(date := DATE '2025-10-07')
WHERE game_id = 2025020001;

-- The opener's play-by-play contains its five goals.
SELECT count(*) AS goals
FROM nhl.main.play_by_play(2025020001)
WHERE event_type = 'goal';

-- Today's standings list every NHL team with a team code.
SELECT count(*) >= 32 AND count(team_abbrev) = count(*) AS populated
FROM nhl.main.current_standings;
```

## Documentation

- **[Orchard: NHL Standings, Scores, Play-by-Play & Player Stats](https://query.farm/products/orchard/connectors/nhl/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/nhl/#catalog): the full list of functions and tables with their arguments and columns.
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
