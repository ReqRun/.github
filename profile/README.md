# ReqRun

ReqRun is the reliability layer between your app and OpenAI-compatible models.

Use it when a request must complete or fail visibly instead of disappearing behind a timeout, retry storm, or process restart.

## What ReqRun does

- accepts OpenAI-compatible chat completion requests
- queues work durably
- retries transient failures
- deduplicates repeated operations with idempotency keys
- returns either a result or a durable `rr_` request id
- exposes request status later

## Start here

- Docs: [https://www.reqrun.com/docs](https://www.reqrun.com/docs)
- Quickstart: [https://www.reqrun.com/docs/quickstart](https://www.reqrun.com/docs/quickstart)
- API reference: [https://www.reqrun.com/docs/api](https://www.reqrun.com/docs/api)
- Hosted API: [https://api.reqrun.com](https://api.reqrun.com)
- Dashboard: [https://app.reqrun.com](https://app.reqrun.com)

## Public repos

- `reqrun`
- `reqrun-example-nextjs-route-handler`
- `reqrun-example-express-api`
- `reqrun-example-fastapi-service`

## Product boundary

ReqRun focuses on one job:

- reliable OpenAI-compatible request execution

ReqRun is not:

- a provider marketplace
- a workflow builder
- an analytics suite
- a model-routing platform
