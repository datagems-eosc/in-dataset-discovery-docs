# Status & Error Codes

A successful call is HTTP 200. `POST /text2sql`, `GET /explore`, `POST /text2sql4ap`, and `POST /explore4ap` can also return HTTP 200 with `"status": "error"` in the body. That soft failure means the call was accepted, but SQL generation or execution did not succeed. The log event is `text2sql_soft_failed` or `meteo_agent_soft_failed`. That body is not an error object.

Every response with an HTTP 4XX or 5XX status has a JSON body (`Content-Type: application/json`) in the platform error format. The HTTP status remains the primary signal. The object identifies this service and a stable code.

```json
{
  "source": "in-dataset-discovery",
  "code": "QUESTION_UNANSWERABLE",
  "visibility": "user",
  "message": "The question cannot be answered from this dataset.",
  "correlationId": "4f0c2a9e-1b2c-4d5e-8f01-223344556677"
}
```

| Field | Required | Meaning |
| :--- | :--- | :--- |
| `source` | yes | Always `in-dataset-discovery`. |
| `code` | yes | Stable code, unique in this service. Callers may branch on it. |
| `visibility` | yes | `user`: the UI may show `message` as written. `system`: the UI shows a generic message and the `correlationId`. |
| `message` | yes | Short English description. |
| `context` | no | Structured details, such as `errors` for a rejected field or `datasetId` for a missing dataset. |
| `correlationId` | recommended | Value of the request header `x-tracking-correlation`. The same value is written on the log events for the request. |
| `causes` | when a called service failed | Errors received from that service, closest first. The last entry is the initial cause. |

`visibility: user` is used only for a message written for an end user. Configuration, exception text, and dependency diagnostics stay `system`.

No error body contains a stack trace, raw exception text, a connection string, an internal host or URL, a credential or token, a SQL statement, or a file path. Those details are logged under `correlationId`.

A called service that fails produces HTTP 424 `FAILED_DEPENDENCY`. `causes` starts with that service's error object, with `statusCode` added and without its own `causes`, and then continues with those `causes` unchanged. A body that is not an error object is not copied. The cause is then `code: UPSTREAM_ERROR`, `visibility: system`, and the source name and HTTP status that this service did observe.

Request-schema validation is HTTP 422 `VALIDATION_ERROR`. Field problems are in `context.errors` as `{ "field", "message" }`. The submitted value is not repeated.

A question that does not name a place, or that the dataset cannot answer, is HTTP 400 `QUESTION_UNANSWERABLE`. A failure of the language model, or of a geospatial lookup that cannot be reached or returns a response this service cannot use, is HTTP 503 `UPSTREAM_UNAVAILABLE`. The message names that dependency, and `context.dependency` is `language-model` or `geospatial-lookup`. On `POST /text2sql`, a SQL table `contentUrl` that is missing or is not `database.schema.table`, or SQL tables that do not share one database and schema, is the same HTTP 503 code with message "The upstream service is unavailable." A failed place extraction is still logged as `geospatial_place_name_extraction_failed`.

## Codes

| Code | HTTP status | Visibility | Meaning | What the caller can do |
| :--- | :--- | :--- | :--- | :--- |
| `QUESTION_UNANSWERABLE` | 400 | user | The question cannot be grounded in the dataset. | Ask a question the dataset can answer. |
| `VALIDATION_ERROR` | 400 or 422 | user | The request is not valid. HTTP 422 is a schema failure and lists fields in `context.errors`. HTTP 400 is a check after parsing, and `message` states the problem. | Correct the request and send it again. |
| `BAD_REQUEST` | 400 | user | HTTP 400 whose detail cannot be shown. | Correct the request. The log for `correlationId` has the detail. |
| `UNAUTHENTICATED` | 401 | user | The bearer token is missing or was rejected. | Send a token issued for this service. |
| `FORBIDDEN` | 403 | user | The token has none of `dg_user`, `dg_admin`, and `dg_system`, or the caller has no search grant on the dataset. `dg_admin` and `dg_system` skip the grant check. `GET /explore` checks the role only. | Call with a token that holds one of those roles, and a search grant on the dataset when the route requires one. |
| `NOT_FOUND` | 404 | user | No route matches the path. | Use a path from the API reference. |
| `METHOD_NOT_ALLOWED` | 405 | user | The method is not accepted on this path. | Use the method documented for the route. |
| `PAYLOAD_TOO_LARGE` | 413 | user | The body exceeds the server limit. | Send a smaller body. |
| `DATASET_NOT_FOUND` | 422 | user | The dataset id or database node id does not resolve. `context.datasetId` is that id. | Check the identifiers on the analytical pattern graph. |
| `DATASET_ERROR` | 422 | system | The dataset could not be loaded, for example because the graph or the connection node is incomplete. The reason is only in the log. | Report `correlationId`. |
| `FAILED_DEPENDENCY` | 424 | user | MoMa, DMM, the OIDC provider, or the dataset database failed. `causes` holds the chain. | Read the last cause. Report `correlationId` when that cause is `system`. |
| `UPSTREAM_ERROR` | — | system | Placed on a `causes` entry when the called service did not return an error object. The HTTP status of this response is 424. | Report `correlationId`. |
| `INTERNAL_ERROR` | 500 | system | An unexpected failure, including an exception that escaped a route. | Report `correlationId`. |
| `BAD_GATEWAY` | 502 | system | A called service returned a response this service cannot use. | Report `correlationId`. |
| `UPSTREAM_UNAVAILABLE` | 503 | user | Wikidata, Overpass, or the language model could not be reached, or returned a response this service cannot use. `message` names that dependency, and `context.dependency` is `language-model` or `geospatial-lookup`. On `POST /text2sql`, an unusable SQL table `contentUrl` uses the same code and the message "The upstream service is unavailable." A question the dataset cannot answer stays `QUESTION_UNANSWERABLE`. | Retry later. Read `message`. |
| `SERVICE_UNAVAILABLE` | 503 | system | HTTP 503 raised outside the query path above. | Report `correlationId`. |
| `GATEWAY_TIMEOUT` | 504 | system | A called service did not answer in time. | Retry later, and report `correlationId` if it persists. |
| `HTTP_ERROR` | other 4XX | user | A client status that has no dedicated code. | Use the HTTP status and `message`. |
