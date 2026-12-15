# Application services

This inventory describes the services imported from the source repository. Ports are
the default application ports used by the source or Dockerfiles; a service can
override a port with its `PORT` environment variable unless noted otherwise.

| Service | Language / framework | Port | Direct service dependencies | Other dependencies |
|---|---|---:|---|---|
| `frontend` | Go / HTTP and gRPC | 8080 (HTTP) | `currencyservice`, `productcatalogservice`, `cartservice`, `recommendationservice`, `shippingservice`, `checkoutservice`, `adservice`; optional `shoppingassistantservice` and packaging HTTP service | OpenTelemetry collector when tracing is enabled |
| `adservice` | Java / gRPC | 9555 | None | None |
| `cartservice` | C# / ASP.NET Core gRPC | 7070 | None | Cart store: Redis (default/fallback), Google Cloud Spanner, or AlloyDB |
| `checkoutservice` | Go / gRPC | 5050 | `shippingservice`, `productcatalogservice`, `cartservice`, `currencyservice`, `emailservice`, `paymentservice` | OpenTelemetry collector when tracing is enabled |
| `currencyservice` | JavaScript / Node.js gRPC | 7000 | None | OpenTelemetry collector when tracing is enabled |
| `emailservice` | Python / gRPC | 8080 | None | None in dummy mode |
| `loadgenerator` | Python / Locust | None (client) | `frontend` through `FRONTEND_ADDR` | Generates HTTP traffic only |
| `paymentservice` | JavaScript / Node.js gRPC | 50051 | None | None |
| `productcatalogservice` | Go / gRPC | 3550 | None | Local `products.json`; optional AlloyDB, Google Secret Manager, and Google Cloud credentials |
| `recommendationservice` | Python / gRPC | 8080 | `productcatalogservice` | OpenTelemetry collector when tracing is enabled |
| `shippingservice` | Go / gRPC | 50051 | None | None |
| `shoppingassistantservice` | Python / Flask | 8080 (HTTP) | None | Google Secret Manager, AlloyDB, Google Generative AI (Gemini), LangChain, and Google Cloud credentials |

## Dependency notes

- gRPC service addresses are supplied through `*_SERVICE_ADDR` environment
  variables. The `frontend` and `checkoutservice` require their downstream
  addresses at startup.
- The cart service selects a store from `REDIS_ADDR`, `SPANNER_PROJECT` /
  `SPANNER_CONNECTION_STRING`, or `ALLOYDB_PRIMARY_IP`, in that order. With no
  configured backend it falls back to an in-memory cache/store.
- The product catalog reads `products.json` locally unless
  `ALLOYDB_CLUSTER_NAME` is configured, in which case it reads from AlloyDB.
- `shoppingassistantservice` is used by the frontend at
  `SHOPPING_ASSISTANT_SERVICE_ADDR` when the assistant is enabled.
- `PACKAGING_SERVICE_URL` is an optional HTTP dependency used by the frontend;
  no packaging service implementation is included in this imported source.
- Services can optionally export traces to `COLLECTOR_SERVICE_ADDR`.
