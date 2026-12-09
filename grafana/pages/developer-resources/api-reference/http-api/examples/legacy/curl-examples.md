> Pinned source for Grafana v13.4.0: [docs/sources/developer-resources/api-reference/http-api/examples/legacy/curl-examples.md](https://github.com/grafana/grafana/blob/4382f47d9e675888cc1d547a3c6dd559b255a358/docs/sources/developer-resources/api-reference/http-api/examples/legacy/curl-examples.md)

# Legacy cURL examples

> **Note**
>
> Starting in Grafana 13, `/api` endpoints are being deprecated in favor of the `/apis` route. Note that while Grafana is working on migrating existing APIs, currently there may not be an exact match to the legacy API you're using.
>
> **This change doesn't disrupt or break your current setup**. Legacy APIs are not being disabled and remain fully accessible and operative, but `/api` routes will no longer be updated.
>
> To learn more refer to the [new API structure in Grafana](https://grafana.com/docs/grafana/v13.4/developer-resources/api-reference/http-api/apis/).

This page provides examples of calls to the Grafana API using cURL.

The most basic example for a dashboard for which there is no authentication. You can test the following on your local machine, assuming a default installation and anonymous access enabled, required:

```
curl http://localhost:3000/api/search
```

Here's a cURL command that works for getting the home dashboard when you are running Grafana locally with [basic authentication](https://grafana.com/docs/grafana/v13.4/setup-grafana/configure-access/configure-authentication/#basic-auth) enabled using the default admin credentials:

```
curl http://admin:admin@localhost:3000/api/search
```

To pass a username and password with [HTTP basic authorization](https://grafana.com/docs/grafana/v13.4/administration/roles-and-permissions/access-control/manage-rbac-roles/), encode them as base64.
You can't use authorization tokens in the request.

For example, to [list permissions associated with roles](https://grafana.com/docs/grafana/v13.4/administration/roles-and-permissions/access-control/manage-rbac-roles/) given a username of `user` and password of `password`, use:

```
curl --location '<grafana_url>/api/access-control/builtin-roles' --user 'user:password'
```
