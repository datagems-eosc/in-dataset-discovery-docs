# Security

## Authentication

Authentication is handled via the **OAuth 2.0** and **OpenID Connect (OIDC)** protocols. Every request to a protected endpoint must include a valid JSON Web Token (JWT) in the `Authorization` header as a Bearer token.

The service validates incoming JWTs against the OIDC provider's public keys. The token's signature, issuer, and audience are all verified to ensure its authenticity.

## Authorization

Authorization uses the realm roles in the validated token (`realm_access.roles`). A protected route accepts `dg_user`, `dg_admin`, or `dg_system`. A token whose only realm role is `user` is rejected. `USER_ROLES` is not read.

Protected routes include `GET /text2geo`, `POST /text2sql`, `GET /explore`, `POST /text2sql4ap`, `POST /explore4ap`, and `/textQuestionAnswer`. `/health` stays open. A caller without one of those roles receives HTTP 403 `FORBIDDEN`.

## Dataset search grants

`POST /text2sql`, `POST /text2sql4ap`, and `POST /explore4ap` also require a search grant on the dataset, read from the DataGEMS Gateway. `dg_admin` and `dg_system` skip that check. Any other caller receives HTTP 403 `FORBIDDEN` when the dataset id is not among those grants. The check runs before the dataset cache is read.

`GET /explore` does not take a dataset id. It checks the realm role and then reads the configured ERA5-Land database. It does not check a dataset search grant.

- **Database access:**
    - `POST /text2sql` takes `parameters.dataset_id`. Database name and schema come from a SQL table `contentUrl` (`database.schema.table`). Host, port, username, and password are `DB_HOST`, `DB_PORT`, `DB_USER`, and `DB_PASSWORD`.
    - `GET /explore` uses the service ERA5-Land settings (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME_ERA5LAND`, `DB_SCHEMA_ERA5LAND`).
    - `POST /text2sql4ap` and `POST /explore4ap` take an analytical pattern graph. Host, port, and database name come from the connection node's `contentUrl`, and the service authenticates with `DB_USER` and `DB_PASSWORD`. The schema is `public`.
