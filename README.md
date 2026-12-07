# fund-infra

Local infrastructure for the Fund Advisor project.

```bash
cp .env.example .env     # fill in GEMINI_API_KEY
docker compose up -d
docker compose ps        # all three should be healthy
```

| Service | Host port | Why not the default |
|---|---|---|
| Postgres 16 + pgvector | **5433** | 5432 is taken by the earlier sentiment project |
| Redis 7.2 | **6380** | 6379 likewise |
| Kafka 3.9 (KRaft) | **9094** | 9092 likewise |

Both services point at these ports in their `application.yml`.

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
