# Dinero

Personal finance, used through Claude.

- `mcp/` is the whole app: the `dinero-mcp` Cloud Run service (MCP connector, Plaid sync and Hosted Link, categorizer). See `mcp/README.md` for setup and deploys.
- The dashboard is a Claude "Data" dashboard that queries the connector; it is not in this repo.
- `docs/overhaul-plan.md` has the decisions, status and history.

There is no CI deploy: the connector is deployed by hand with `gcloud run deploy` (see `mcp/README.md`).
