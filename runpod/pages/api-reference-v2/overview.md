> Pinned source for Runpod main: [api-reference-v2/overview.mdx](https://github.com/runpod/docs/blob/26c3cd1cfa140abf25be88c24be9eac964d78558/api-reference-v2/overview.mdx)
> Canonical documentation: https://docs.runpod.io/api-reference-v2/overview

# API v2

Manage Runpod Pods, Serverless endpoints, Clusters, storage, templates, billing, and account resources programmatically with the REST API v2.

The Runpod REST API v2 provides programmatic access to your Runpod resources over standard HTTP. Use it to create and manage Pods, query Serverless endpoints, provision storage, and retrieve billing data — without using the console.

> **Note**
>
> REST API v1 is deprecated and no longer available.
>
> If you have an existing REST v1 or GraphQL integration, run `/runpod:migrate` with the [Runpod skills plugin](https://docs.runpod.io/get-started/agent-skills#migrate-an-existing-integration) installed in your coding agent to migrate it to v2 automatically. See the [migration guide](https://docs.runpod.io/api-reference-v2/migrate-from-v1) for details.

## Base URL

```
https://api.runpod.io/v2
```

The Runpod REST API v2 provides programmatic access to all Runpod compute resources. Integrate GPU infrastructure into your applications, workflows, and automation systems.

## Available resources

- **Pods**: Create and manage persistent GPU instances for development, training, and long-running workloads.
- **Serverless**: Deploy and scale containerized applications with autoscaling and job monitoring.
- **Templates**: Save and reuse Pod and endpoint configurations.
- **Network volumes**: Create persistent storage attachable to multiple resources.
- **Global volumes**: Create storage that isn't tied to a data center and mounts into Pods and Serverless workers in any data center.
- **Container registry auth**: Connect to private Docker registries.
- **Catalog**: Browse GPU types and their prices, CPU types, data centers, public templates, Hub repos, and skills.
- **Billing**: Access usage metrics and billing information.

## Authentication

Every request except the [sign-up requests](https://docs.runpod.io/api-reference-v2/signup/start-an-authentication-attempt) and the OpenAPI schema download below needs a [Runpod API key](https://docs.runpod.io/get-started/credentials), sent in the `Authorization` header as `Bearer RUNPOD_API_KEY`. The API uses standard HTTP methods and returns JSON responses.

## Rate limits

The API limits how many requests each user can send per minute, hour, and day. Responses include `RateLimit` headers that report your remaining quota, and requests over the limit return `429 Too Many Requests`. To learn how to read these headers and build a client that handles them, see [Rate limits](https://docs.runpod.io/api-reference-v2/rate-limits).

## OpenAPI schema

Retrieve the complete OpenAPI specification for client generation, request validation, or tooling integration.

```bash cURL
curl --request GET \
  --url https://api.runpod.io/v2/openapi.json \
```

```python Python
import requests

url = "https://api.runpod.io/v2/openapi.json"
response = requests.get(url)
print(response.json())
```
