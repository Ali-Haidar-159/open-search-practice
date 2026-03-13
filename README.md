# OpenSearch Mini Examples

Small, file-based examples for learning OpenSearch basics: index creation, mappings, bulk inserts, and common queries.

## What's in this repo
- `docker-compose.yml`: single-node OpenSearch + Dashboards stack.
- `note.md`: SQL-to-OpenSearch query examples (filters, ranges, bool queries, sorting, pagination, etc.).
- `dynamic_mapping.ndjson`: index creation with dynamic templates.
- `insert_data.ndjson`: bulk insert data for the `orders` index.
- `data.ndjson`: sample bulk payloads (no target index specified).
- `boolean.ndjson`: a sample bool query payload.
- `command.txt`: example `curl` request using `boolean.ndjson`.

## Quick start
1. Start OpenSearch and Dashboards

```bash
docker compose up -d
```

2. Verify OpenSearch is up

```bash
curl -ku admin:Ali@1234! https://localhost:9200
```

3. Create the `orders` index with dynamic templates

```bash
curl -ku admin:Ali@1234! -H "Content-Type: application/json" \
  -X PUT https://localhost:9200/orders \
  --data-binary @dynamic_mapping.ndjson
```

4. Bulk insert sample `orders` data

```bash
curl -ku admin:Ali@1234! -H "Content-Type: application/x-ndjson" \
  -X POST https://localhost:9200/orders/_bulk \
  --data-binary @insert_data.ndjson
```

5. Run a sample bool query

```bash
curl -ku admin:Ali@1234! -H "Content-Type: application/x-ndjson" \
  -X GET https://localhost:9200/students/_search \
  --data-binary @boolean.ndjson
```

OpenSearch Dashboards will be available at:
- `http://localhost:5601`

## Files and usage notes
- `dynamic_mapping.ndjson` is a **single JSON body** for a `PUT /orders` request (not a bulk file).
- `insert_data.ndjson` is a **bulk** file and must be sent with `Content-Type: application/x-ndjson`.
- `data.ndjson` contains bulk lines without a target index. Use it with a bulk endpoint that includes the index (e.g., `POST /orders/_bulk`) or add index names to each action line.
- `boolean.ndjson` is a query body (not a bulk file).

## Security note
The compose file sets a fixed admin password (`Ali@1234!`) for local testing. Change it before using this setup anywhere beyond local development.

## Reference examples
For more query examples (SQL equivalents, bool/must/should, range filters, paging, sorting, null checks, etc.), see `note.md`.
