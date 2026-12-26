# fund-infra

Local infrastructure for the Fund Advisor project.

```bash
cp .env.example .env     # fill in GEMINI_API_KEY
docker compose up -d
docker compose ps        # all three should be healthy
```

| Service | Host port |
|---|---|
| Postgres 16 + pgvector | 5432 |
| Redis 7.2 | 6379 |
| Kafka 3.9 (KRaft) | 9092 |

Standard ports. The earlier sentiment project used the same ones, so its containers must be
stopped before this stack starts — `docker compose down` in that project, or stop them in Docker
Desktop. Running both at once is not supported.

## Notes

**Postgres carries pgvector** rather than running a separate vector database. The embeddings and
the relational data share one datastore, one backup and one transaction boundary — a dedicated
vector store would be a second system to operate for no benefit at this size.

**Kafka is configured with 3 partitions, not the default 1.** With one partition a second
`fund-worker` instance receives no messages at all, no matter how many you start.

**Schema is owned by `fund-worker`.** Its Flyway migrations are the single source of truth;
`fund-api` runs with Flyway disabled. Two services sharing a database must have exactly one schema
owner, or they race on startup.

Stop with `docker compose down`; add `-v` to also drop the Postgres volume.
