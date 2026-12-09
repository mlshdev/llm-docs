> Pinned source for Grafana v13.4.0: [docs/sources/setup-grafana/configure-access/configure-authentication/saml/configure-saml-single-logout/_index.md](https://github.com/grafana/grafana/blob/4382f47d9e675888cc1d547a3c6dd559b255a358/docs/sources/setup-grafana/configure-access/configure-authentication/saml/configure-saml-single-logout/_index.md)

# Configure SAML Single Logout

The single logout feature allows users to log out from all applications associated with the current IdP session established via SAML SSO. If the `single_logout` option is set to `true` and a user logs out, Grafana requests IdP to end the user session which in turn triggers logout from all other applications the user is logged into using the same IdP session (applications should support single logout). Conversely, if another application connected to the same IdP logs out using single logout, Grafana receives a logout request from IdP and ends the user session.
