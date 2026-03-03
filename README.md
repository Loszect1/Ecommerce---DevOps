# DevOps (Local Development Stack)

This folder contains Docker Compose stacks to run the project dependencies locally.

## Start the dev stack

From `devops/`:

```bash
docker compose -f docker-compose.dev.yml up -d --build
```

To include Kibana:

```bash
docker compose -f docker-compose.dev.yml --profile observability up -d
```

To watch logs:

```bash
docker compose -f docker-compose.dev.yml logs -f
```

To stop:

```bash
docker compose -f docker-compose.dev.yml down
```

To reset all persisted data (Postgres/Elasticsearch/ClickHouse):

```bash
docker compose -f docker-compose.dev.yml down -v
```

## Services + Ports

- **Postgres**: `localhost:5432`
- **Redis**: `localhost:6379`
- **Backend**: `localhost:8080`
- **Frontend**: `localhost:3000`
- **Elasticsearch**: `localhost:9200`
- **Kibana (optional)**: `localhost:5601`
- **ClickHouse HTTP**: `localhost:8123`
- **ClickHouse Native**: `localhost:9000`

## Backend env vars (recommended)

When the backend runs **inside Docker** (as in `docker-compose.dev.yml`), use the service DNS names:

- **`ELASTICSEARCH_URL`**: `http://elasticsearch:9200`
- **`CLICKHOUSE_DSN`**: `clickhouse://clickhouse:9000?username=default&database=default`

When the backend runs **on your host machine** (outside Docker), point to localhost:

- **`ELASTICSEARCH_URL`**: `http://localhost:9200`
- **`CLICKHOUSE_DSN`**: `clickhouse://localhost:9000?username=default&database=default`

