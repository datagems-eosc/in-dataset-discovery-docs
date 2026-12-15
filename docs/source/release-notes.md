# Release notes

Entries are added here before a version is tagged. The heading stays **Unreleased** until the git tag exists. Published version numbers do not move backwards. The deployed version is the image tag, not the version string in `pyproject.toml`.

## v1.9.0

Protected routes accept a token that carries `dg_user`, `dg_admin`, or `dg_system`. A token whose only realm role is `user` is rejected. `USER_ROLES` is not read.

`POST /text2sql`, `POST /text2sql4ap`, and `POST /explore4ap` require a search grant on the dataset unless the caller is `dg_admin` or `dg_system`. The check runs before the dataset cache is read. A missing grant is HTTP 403 `FORBIDDEN`. `GET /explore` still takes only a question and reads the configured ERA5-Land database. It does not check a dataset search grant.

`POST /text2sql` takes `parameters.dataset_id` and no longer accepts `db_info`. Database name and schema come from a SQL table `contentUrl` (`database.schema.table`). Host, port, username, and password are `DB_HOST`, `DB_PORT`, `DB_USER`, and `DB_PASSWORD`. A missing `contentUrl`, a value that is not those three segments, or SQL tables that do not share one database and schema is HTTP 503 `UPSTREAM_UNAVAILABLE`.

## Unreleased

### Language-model failures

A failure of the language model, or of a geospatial lookup that cannot be reached or returns a response this service cannot use, is HTTP 503 with code `UPSTREAM_UNAVAILABLE` on `/text2geo`, `/text2sql`, `/explore`, `POST /text2sql4ap`, and `POST /explore4ap`. The message names the dependency (`The language model is temporarily unavailable. Retry later.` or `A geospatial lookup is temporarily unavailable. Retry later.`), and `context.dependency` is `language-model` or `geospatial-lookup`. Gateway forwards that message. HTTP 400 `QUESTION_UNANSWERABLE` stays reserved for a question the dataset cannot answer, because that status is what the UI presents as a question to rephrase. `GET /health` stays HTTP 200. Its `status` is `degraded`, and `checks.llm` is `unavailable`, when the configured model does not answer.

### ERA5-Land grid relations

On an ERA5-Land database the meteo text-to-SQL agent reads elevation from `meteo_elevation_grid_view` and population from `meteo_population_grid_view`. Both relations are already aligned to the 0.1 degree grid of the other `meteo_*` tables. Elevation stores `min_elevation`, `max_elevation`, `mean_elevation`, and `median_elevation` in metres. Population stores `size` in persons. A threshold on altitude uses `mean_elevation`. Both grid relations store `numeric(4,1)` coordinates. A meteorology fact coordinate is `real`, so a join rounds that side: `ROUND(CAST(fact.latitude AS DECIMAL), 1) = view.latitude`, and the same for longitude.

The ERA5-Land prompt also states three aggregation rules: sum population only after the weather rows are one row per grid cell, apply a Celsius mean with `HAVING AVG(column) - 273.15`, and keep a share in the range 0 to 1. The dominant land-cover class is `ranks[1][1]`; a class that is included is scanned with `CROSS JOIN LATERAL GENERATE_SUBSCRIPTS`.

`meteo_tp.tp` is metres of water. A threshold given in millimetres uses `SUM(tp) * 1000`.

The fine tables `meteo_elevation` and `meteo_population` are excluded from the ERA5-Land table allowlist. Relations whose names end with `grid_view` are included. Schema listing reads tables, views, and materialized views, because the grid relations are materialized views. Other databases still see their live schema. Few-shot SQL that read `meteo_elevation` now reads `meteo_elevation_grid_view`, with a threshold on `mean_elevation` and a minimum or maximum taken from `min_elevation` or `max_elevation`.

### Error responses

Every HTTP 4XX and 5XX response is a JSON object with `source` `in-dataset-discovery`, a stable `code`, `visibility` (`user` or `system`), `message`, and the request `correlationId`. Schema failures stay HTTP 422 and list the fields in `context.errors`. A question the dataset cannot answer stays HTTP 400 with code `QUESTION_UNANSWERABLE`. A failure of MoMa, DMM, the OIDC provider, or the dataset database stays HTTP 424 with code `FAILED_DEPENDENCY`, and `causes` carries the called service's error object. Exception text, connection strings, credentials, SQL, and file paths are logged under `correlationId` and are not part of the body. The codes, statuses, and caller actions are listed in the error-code reference.

### Configuration

`DATAGEMS_BASE_URL` is the origin for MoMa and DMM. When `MOMA_API_URL` or `DMM_API_URL` is unset, the client calls that origin plus `/moma2/v1` or `/dmm/api/v1`. The MoMa node path remains `/api/nodes/{node_id}` and the DMM dataset path remains `/dataset/get/{dataset_id}`. `OIDC_ISSUER_URL` and `GATEWAY_API_URL` are separate settings and do not follow `DATAGEMS_BASE_URL`.

Database credentials still come from `DB_USER` and `DB_PASSWORD`. Only the host, port, and database name are taken from the MoMa connection node `contentUrl`.

The development ConfigMap sets `DATAGEMS_BASE_URL`, `OIDC_ISSUER_URL`, and `GATEWAY_API_URL` independently. A production rollout can point MoMa and DMM at another origin without changing the OIDC issuer or the Gateway.

From v1.9.0, protected routes accept `dg_user`, `dg_admin`, or `dg_system`. `USER_ROLES` is not read.

### Analytical-pattern explore

`POST /explore4ap` passes the database connection resolved from the analytical-pattern graph into the meteo text-to-SQL agent. The connection carries `db_host`, `db_port`, `db_database`, `db_username`, `db_pass`, and `db_schema`.

`GET /explore` does not receive that connection. It still uses `DB_NAME_ERA5LAND` and `DB_SCHEMA_ERA5LAND` from the process environment.

`POST /text2sql4ap` already executed against the resolved connection. This change does not alter its request or response schema.
