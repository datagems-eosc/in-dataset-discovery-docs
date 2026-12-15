# Maintenance

This document outlines key maintenance tasks for the In-Dataset Discovery Service.

## Regular Maintenance Tasks

### Monitoring Service Health

Regularly monitor the service health using the `/health` endpoint to ensure all components are functioning correctly.

### API Key Management

- **Scayle credentials**: The default LLM is Scayle (`LLM_PROVIDER=scayle`). A chat API `401` means the credentials were rejected. Rotate `SCAYLE_PASSWORD` and restart the pods that should pick it up.
- **OpenAI API Key**: Required only when `LLM_PROVIDER=openai`.
- **LangChain API Key**: If using LangSmith, monitor usage and ensure the key is valid.

### Dependency Updates

Regularly update dependencies to:
- Fix security vulnerabilities
- Get bug fixes and performance improvements
- Stay compatible with external services (Overpass API, Scayle, Qdrant, etc.)

### Log Monitoring

Monitor application logs for:
- Error patterns that may indicate issues
- Performance degradation
- Authentication/authorization failures
- Downstream service failures (Scayle, Overpass, Wikidata, Qdrant `retrieval_degraded`, PostgreSQL)

### Database Connection Management

For `POST /text2sql`, `GET /explore`, `POST /text2sql4ap`, and `POST /explore4ap`:
- Monitor database connection performance
- `POST /text2sql` uses `DB_HOST`, `DB_PORT`, `DB_USER`, and `DB_PASSWORD`. `GET /explore` and the analytical-pattern endpoints use `DB_USER` and `DB_PASSWORD`.
- Watch for `retrieval_degraded` when `RETRIEVAL_ENABLED` is on and the Qdrant collections are missing.

## Troubleshooting

### Common Issues

1. **Scayle errors**: When the language model cannot be reached or returns a response this service cannot use, `/text2geo`, `/text2sql`, `/explore`, `POST /text2sql4ap`, and `POST /explore4ap` return HTTP 503 `UPSTREAM_UNAVAILABLE`. A failed place extraction is logged as `geospatial_place_name_extraction_failed`. `GET /health` stays HTTP 200 and sets `status` to `degraded`.
2. **Overpass or Wikidata failures**: The same routes return HTTP 503 `UPSTREAM_UNAVAILABLE` when a geospatial lookup cannot be reached or returns a response this service cannot use. A question that does not name a place is HTTP 400 `QUESTION_UNANSWERABLE`.
3. **Database connection failures**: For `POST /text2sql`, check `DB_HOST`, `DB_PORT`, `DB_USER`, and `DB_PASSWORD`, and the dataset table `contentUrl`. A `contentUrl` this service cannot read is HTTP 503 `UPSTREAM_UNAVAILABLE`. For `GET /explore` and the analytical-pattern endpoints, check `DB_USER`, `DB_PASSWORD`, and, on those endpoints, the connection-node `contentUrl`. A failure to open the dataset database returns `424`.
4. **Authentication and authorization**: A missing or rejected bearer token is HTTP 401. A token without `dg_user`, `dg_admin`, or `dg_system`, or a caller without a search grant on the dataset, is HTTP 403. `GET /explore` checks the role only.
5. **Retrieval**: `retrieval_degraded` at startup means text-to-SQL is running without few-shot examples from in-cluster Qdrant.

### Performance Optimization

- Monitor response times for each endpoint
- Consider caching frequently accessed data (e.g., Wikidata lookups)
- Optimize LLM prompts to reduce token usage and improve response times
- Monitor and optimize database query performance for text-to-SQL operations
