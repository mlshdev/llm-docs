> Pinned source for Traefik Proxy v3.8.2: [docs/content/reference/routing-configuration/http/load-balancing/serverstransport.md](https://github.com/traefik/traefik/blob/70218401efdb4f8fc81c9a4b8da0a436acd0ce19/docs/content/reference/routing-configuration/http/load-balancing/serverstransport.md)

ServersTransport allows you to configure the transport between Traefik and your HTTP servers.

## Configuration Example

Declare the serversTransport:

**Structured (YAML)**

```yaml
http:
  serversTransports:
    mytransport:
      serverName: "myhost"
      certificates:
        - "/path/to/cert1.pem"
        - "/path/to/cert2.pem"
      insecureSkipVerify: true
      rootCAs:
        - "/path/to/rootca1.pem"
        - "/path/to/rootca2.pem"
      maxIdleConnsPerHost: 100
      disableHTTP2: true
      peerCertSANs:
        - type: DNSName
          value: foo.com
        - type: URI
          value: spiffe://example.org/peer
      forwardingTimeouts:
        dialTimeout: "30s"
        responseHeaderTimeout: "10s"
        readTimeout: "30s"
        writeTimeout: "30s"
        idleConnTimeout: "60s"
        readIdleTimeout: "5s"
        pingTimeout: "15s"
      spiffe:
        ids:
          - "spiffe://example.org/id1"
          - "spiffe://example.org/id2"
        trustDomain: "example.org"
      cipherSuites: 
        - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
        - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
      minVersion: VersionTLS12
      maxVersion: VersionTLS12
```

**Structured (TOML)**

```toml
[http.serversTransports.mytransport]
  serverName = "myhost"
  certificates = ["/path/to/cert1.pem", "/path/to/cert2.pem"]
  insecureSkipVerify = true
  rootCAs = ["/path/to/rootca1.pem", "/path/to/rootca2.pem"]
  maxIdleConnsPerHost = 100
  disableHTTP2 = true
  peerCertSANs = [{type = "DNSName", value = "foo.com"}, {type = "URI", value = "spiffe://example.org/peer"}]
  cipherSuites = ["TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256","TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384"]
  minVersion = "VersionTLS12"
  maxVersion = "VersionTLS12"

  [http.serversTransports.mytransport.forwardingTimeouts]
    dialTimeout = "30s"
    responseHeaderTimeout = "10s"
    readTimeout = "30s"
    writeTimeout = "30s"
    idleConnTimeout = "60s"
    readIdleTimeout = "5s"
    pingTimeout = "15s"

  [http.serversTransports.mytransport.spiffe]
    ids = ["spiffe://example.org/id1", "spiffe://example.org/id2"]
    trustDomain = "example.org"
```

Attach the serversTransport to a service:

**Structured (YAML)**

```yaml
## Dynamic configuration
http:
  services:
    Service01:
      loadBalancer:
        serversTransport: mytransport
```

**Structured(TOML)**

```toml
## Dynamic configuration
[http.services]
  [http.services.Service01]
    [http.services.Service01.loadBalancer]
      serversTransport = "mytransport"
```

**Labels**

```yaml
labels:
  - "traefik.http.services.Service01.loadBalancer.serversTransport=mytransport"
```

**Tags**

```json
{
  // ...
  "Tags": [
    "traefik.http.services.Service01.loadBalancer.serversTransport=mytransport"
  ]
}
```

## Configuration Options

| Field                                                                                               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Default | Required |
| :-------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------ | :------- |
| <a id="opt-serverName"></a>`serverName`                                                             | Configures the server name that will be used as the SNI.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | ""      | No       |
| <a id="opt-certificates"></a>`certificates`                                                         | Defines the list of certificates (as file paths, or data bytes) that will be set as client certificates for mTLS.                                                                                                                                                                                                                                                                                                                                                                                                                            | \[]     | No       |
| <a id="opt-insecureSkipVerify"></a>`insecureSkipVerify`                                             | Controls whether the server's certificate chain and host name is verified.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | false   | No       |
| <a id="opt-rootCAs"></a>`rootCAs`                                                                   | Set of root certificate authorities to use when verifying server certificates. (for mTLS connections).                                                                                                                                                                                                                                                                                                                                                                                                                                       | \[]     | No       |
| <a id="opt-cipherSuites"></a>`cipherSuites`                                                         | Defines the cipher suites to use when contacting backend servers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | \[]     | No       |
| <a id="opt-minVersion"></a>`minVersion`                                                             | Defines the minimum TLS version to use when contacting backend servers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | ""      | No       |
| <a id="opt-maxVersion"></a>`maxVersion`                                                             | Defines the maximum TLS version to use when contacting backend servers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | ""      | No       |
| <a id="opt-curvePreferences"></a>`curvePreferences`                                                 | Defines the key exchanges to offer when contacting backend servers, with the same values as the [TLS options `curvePreferences`](https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/http/tls/tls-options#curve-preferences).<br />It replaces the Go defaults, and the connections to a server that supports none of the listed key exchanges fail.<br />To only allow post-quantum key exchanges, also set `minVersion` to `VersionTLS13`. Otherwise, Traefik logs a warning, including for the default servers transport. |         | No       |
| <a id="opt-maxIdleConnsPerHost"></a>`maxIdleConnsPerHost`                                           | Maximum idle (keep-alive) connections to keep per-host. If zero, `DefaultMaxIdleConnsPerHost` (2) is used.                                                                                                                                                                                                                                                                                                                                                                                                                                   | 0       | No       |
| <a id="opt-disableHTTP2"></a>`disableHTTP2`                                                         | Disables HTTP/2 for connections with servers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | false   | No       |
| <a id="opt-peerCertSANs"></a>`peerCertSANs`                                                         | Defines the SANs (Subject Alternative Names) used to match against SANs during the peer certificate verification.                                                                                                                                                                                                                                                                                                                                                                                                                            | \[]     | No       |
| <a id="opt-peerCertSANs-type"></a>`peerCertSANs[].type`                                             | Defines the SAN type (`URI` or `DNSName`) to match against the peer certificate's Subject Alternative Names.                                                                                                                                                                                                                                                                                                                                                                                                                                 | ""      | No       |
| <a id="opt-peerCertSANs-value"></a>`peerCertSANs[].value`                                           | Defines the SAN value to match against the peer certificate's Subject Alternative Names.                                                                                                                                                                                                                                                                                                                                                                                                                                                     | ""      | No       |
| <a id="opt-forwardingTimeouts-dialTimeout"></a>`forwardingTimeouts.dialTimeout`                     | Amount of time to wait until a connection to a server can be established.<br />0 = no timeout                                                                                                                                                                                                                                                                                                                                                                                                                                                | 30s     | No       |
| <a id="opt-forwardingTimeouts-responseHeaderTimeout"></a>`forwardingTimeouts.responseHeaderTimeout` | Amount of time to wait for a server's response headers after fully writing the request (including its body, if any).<br />0 = no timeout                                                                                                                                                                                                                                                                                                                                                                                                     | 0s      | No       |
| <a id="opt-forwardingTimeouts-readTimeout"></a>`forwardingTimeouts.readTimeout`                     | Defines a timeout for reading a response from the proxied server. The timeout between two successive read operations. The connection is closed if nothing is transmitted within this time.<br />0 = no timeout                                                                                                                                                                                                                                                                                                                               | 0s      | No       |
| <a id="opt-forwardingTimeouts-writeTimeout"></a>`forwardingTimeouts.writeTimeout`                   | Defines a timeout for transmitting a request to the proxied server. The timeout between two successive write operations. The connection is closed if nothing is transmitted within this time.<br />0 = no timeout                                                                                                                                                                                                                                                                                                                            | 0s      | No       |
| <a id="opt-forwardingTimeouts-idleConnTimeout"></a>`forwardingTimeouts.idleConnTimeout`             | Maximum amount of time an idle (keep-alive) connection will remain idle before closing itself.<br />0 = no timeout                                                                                                                                                                                                                                                                                                                                                                                                                           | 90s     | No       |
| <a id="opt-forwardingTimeouts-readIdleTimeout"></a>`forwardingTimeouts.readIdleTimeout`             | Defines the timeout after which a health check using ping frame will be carried out if no frame is received on the HTTP/2 connection.                                                                                                                                                                                                                                                                                                                                                                                                        | 0s      | No       |
| <a id="opt-forwardingTimeouts-pingTimeout"></a>`forwardingTimeouts.pingTimeout`                     | Defines the timeout after which the HTTP/2 connection will be closed if a response to ping is not received.                                                                                                                                                                                                                                                                                                                                                                                                                                  | 15s     | No       |
| <a id="opt-spiffe"></a>`spiffe`                                                                     | Defines the SPIFFE configuration. An empty `spiffe` section enables SPIFFE (that allows any SPIFFE ID).<br />It cannot be combined with `serverName`, `insecureSkipVerify`, `rootCAs`, `certificates`, and `peerCertSANs`.                                                                                                                                                                                                                                                                                                                   |         | No       |
| <a id="opt-spiffe-ids"></a>`spiffe.ids`                                                             | Defines the allowed SPIFFE IDs.<br />This takes precedence over the SPIFFE TrustDomain.                                                                                                                                                                                                                                                                                                                                                                                                                                                      | \[]     | No       |
| <a id="opt-spiffe-trustDomain"></a>`spiffe.trustDomain`                                             | Defines the SPIFFE trust domain.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | ""      | No       |

## Invalid TLS Options

By default, when the TLS options of a servers transport are invalid, for instance an unknown cipher suite or key exchange,
Traefik logs an error and uses the default TLS configuration for this servers transport, which ignores all its TLS options.

The [`core.strictHTTPServersTransport`](https://doc.traefik.io/traefik/v3.8/reference/install-configuration/configuration-options#opt-core-stricthttpserverstransport) install configuration option disables this fallback:
the routers using a service that references the invalid servers transport are in error, and are not built.

**File (YAML)**

```yaml
## Install configuration
core:
  strictHTTPServersTransport: true
```

**File (TOML)**

```toml
## Install configuration
[core]
  strictHTTPServersTransport = true
```

**CLI**

```bash
## Install configuration
--core.strictHTTPServersTransport=true
```
