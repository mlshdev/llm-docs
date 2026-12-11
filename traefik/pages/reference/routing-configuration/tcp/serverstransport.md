> Pinned source for Traefik Proxy v3.8.2: [docs/content/reference/routing-configuration/tcp/serverstransport.md](https://github.com/traefik/traefik/blob/70218401efdb4f8fc81c9a4b8da0a436acd0ce19/docs/content/reference/routing-configuration/tcp/serverstransport.md)

ServersTransport allows configuring the transport between Traefik and your TCP servers.

## Configuration Example

Declare the serversTransport:

**Structured (YAML)**

```yaml
tcp:
  serversTransports:
    mytransport:
      dialTimeout: "30s"
      dialKeepAlive: "20s"
      terminationDelay: "200ms"
      tls:
        serverName: "example.com"
        certificates:
          - "/path/to/cert1.pem"
          - "/path/to/cert2.pem"
        insecureSkipVerify: true
        rootCAs:
          - "/path/to/rootca.pem"
        peerCertSANs:
          - type: DNSName
            value: foo.com
          - type: URI
            value: spiffe://example.org/peer
        spiffe:
          ids:
            - "spiffe://example.org/id1"
            - "spiffe://example.org/id2"
          trustDomain: "example.org"
```

**Structured (TOML)**

```toml
[tcp.serversTransports.mytransport]
  dialTimeout = "30s"
  dialKeepAlive = "20s"
  terminationDelay = "200ms"

  [tcp.serversTransports.mytransport.tls]
    serverName = "example.com"
    certificates = ["/path/to/cert1.pem", "/path/to/cert2.pem"]
    insecureSkipVerify = true
    rootCAs = ["/path/to/rootca.pem"]
    peerCertSANs = [{type = "DNSName", value = "foo.com"}, {type = "URI", value = "spiffe://example.org/peer"}]

  [tcp.serversTransports.mytransport.tls.spiffe]
    ids = ["spiffe://example.org/id1", "spiffe://example.org/id2"]
    trustDomain = "example.org"
```

Attach the serversTransport to a service:

**Structured (YAML)**

```yaml
tcp:
  services:
    Service01:
      loadBalancer:
        serversTransport: mytransport
```

**Structured(TOML)**

```toml
## Dynamic configuration
[tcp.services]
  [tcp.services.Service01]
    [tcp.services.Service01.loadBalancer]
      serversTransport = "mytransport"
```

**Labels**

```yaml
labels:
  - "traefik.tcp.services.Service01.loadBalancer.serversTransport=mytransport"
```

**Tags**

```json
{
  // ...
  "Tags": [
    "traefik.tcp.services.Service01.loadBalancer.serversTransport=mytransport"
  ]
}
```

## Configuration Options

| Field                                                                                                               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Default | Required |
| :------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------ | :------- |
| <a id="opt-serverstransport-dialTimeout"></a>`serverstransport.`<br />`dialTimeout`                                 | Defines the timeout when dialing the backend TCP service. If zero, no timeout exists.                                                                                                                                                                                                                                                                                                                                                                                                               | 30s     | No       |
| <a id="opt-serverstransport-dialKeepAlive"></a>`serverstransport.`<br />`dialKeepAlive`                             | Defines the interval between keep-alive probes for an active network connection.                                                                                                                                                                                                                                                                                                                                                                                                                    | 15s     | No       |
| <a id="opt-serverstransport-terminationDelay"></a>`serverstransport.`<br />`terminationDelay`                       | Sets the time limit for the proxy to fully terminate connections on both sides after initiating the termination sequence, with a negative value indicating no deadline. More Information [here](#terminationdelay)                                                                                                                                                                                                                                                                                  | 100ms   | No       |
| <a id="opt-serverstransport-proxyProtocol"></a>`serverstransport.`<br />`proxyProtocol`                             | Defines the Proxy Protocol configuration. An empty `proxyProtocol` section enables Proxy Protocol version 2.                                                                                                                                                                                                                                                                                                                                                                                        |         | No       |
| <a id="opt-serverstransport-proxyProtocol-version"></a>`serverstransport.`<br />`proxyProtocol.version`             | Traefik supports PROXY Protocol version 1 and 2 on TCP Services. More Information [here](#proxyprotocolversion)                                                                                                                                                                                                                                                                                                                                                                                     | 2       | No       |
| <a id="opt-serverstransport-tls"></a>`serverstransport.`<br />`tls`                                                 | Defines the TLS configuration. An empty `tls` section enables TLS.                                                                                                                                                                                                                                                                                                                                                                                                                                  |         | No       |
| <a id="opt-serverstransport-tls-serverName"></a>`serverstransport.`<br />`tls`<br />`.serverName`                   | Configures the server name that will be used for SNI.                                                                                                                                                                                                                                                                                                                                                                                                                                               |         | No       |
| <a id="opt-serverstransport-tls-certificates"></a>`serverstransport.`<br />`tls`<br />`.certificates`               | Defines the list of certificates (as file paths, or data bytes) that will be set as client certificates for mTLS.                                                                                                                                                                                                                                                                                                                                                                                   |         | No       |
| <a id="opt-serverstransport-tls-insecureSkipVerify"></a>`serverstransport.`<br />`tls`<br />`.insecureSkipVerify`   | Controls whether the server's certificate chain and host name is verified.                                                                                                                                                                                                                                                                                                                                                                                                                          | false   | No       |
| <a id="opt-serverstransport-tls-rootCAs"></a>`serverstransport.`<br />`tls`<br />`.rootCAs`                         | Defines the root certificate authorities to use when verifying server certificates. (for mTLS connections).                                                                                                                                                                                                                                                                                                                                                                                         |         | No       |
| <a id="opt-serverstransport-tls-peerCertSANs"></a>`serverstransport.`<br />`tls.`<br />`peerCertSANs`               | Defines the SANs (Subject Alternative Names) used to match against SANs during the peer certificate verification.                                                                                                                                                                                                                                                                                                                                                                                   | \[]     | No       |
| <a id="opt-serverstransport-tls-peerCertSANs-type"></a>`serverstransport.`<br />`tls.`<br />`peerCertSANs[].type`   | Defines the SAN type (`URI` or `DNSName`) to match against the peer certificate's Subject Alternative Names.                                                                                                                                                                                                                                                                                                                                                                                        | ""      | No       |
| <a id="opt-serverstransport-tls-peerCertSANs-value"></a>`serverstransport.`<br />`tls.`<br />`peerCertSANs[].value` | Defines the SAN value to match against the peer certificate's Subject Alternative Names.                                                                                                                                                                                                                                                                                                                                                                                                            | ""      | No       |
| <a id="opt-serverstransport-tls-cipherSuites"></a>`serverstransport.`<br />`tls.`<br />`cipherSuites`               | Defines the cipher suites to use when contacting backend servers.                                                                                                                                                                                                                                                                                                                                                                                                                                   |         | No       |
| <a id="opt-serverstransport-tls-minVersion"></a>`serverstransport.`<br />`tls.`<br />`minVersion`                   | Defines the minimum TLS version to use when contacting backend servers.                                                                                                                                                                                                                                                                                                                                                                                                                             |         | No       |
| <a id="opt-serverstransport-tls-maxVersion"></a>`serverstransport.`<br />`tls.`<br />`maxVersion`                   | Defines the maximum TLS version to use when contacting backend servers.                                                                                                                                                                                                                                                                                                                                                                                                                             |         | No       |
| <a id="opt-serverstransport-tls-curvePreferences"></a>`serverstransport.`<br />`tls.`<br />`curvePreferences`       | Defines the key exchanges to offer when contacting backend servers, with the same values as the [TLS options `curvePreferences`](https://doc.traefik.io/traefik/v3.8/reference/routing-configuration/http/tls/tls-options#curve-preferences).<br />It replaces the Go defaults, and the connections to a server that supports none of the listed key exchanges fail.<br />To only allow post-quantum key exchanges, also set `tls.minVersion` to `VersionTLS13`. Otherwise, Traefik logs a warning. |         | No       |
| <a id="opt-serverstransport-tls-spiffe"></a>`serverstransport.`<br />`tls.spiffe`                                   | Defines the SPIFFE configuration. An empty `spiffe` section enables SPIFFE (that allows any SPIFFE ID).<br />It cannot be combined with `tls.serverName`, `tls.insecureSkipVerify`, `tls.rootCAs`, `tls.certificates`, and `tls.peerCertSANs`.                                                                                                                                                                                                                                                      |         | No       |
| <a id="opt-serverstransport-tls-spiffe-ids"></a>`serverstransport.`<br />`tls.spiffe`<br />`.ids`                   | Allow SPIFFE IDs.<br />This takes precedence over the SPIFFE TrustDomain.                                                                                                                                                                                                                                                                                                                                                                                                                           |         | No       |
| <a id="opt-serverstransport-tls-spiffe-trustDomain"></a>`serverstransport.`<br />`tls.spiffe`<br />`.trustDomain`   | Allow SPIFFE trust domain.                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | ""      | No       |

> **SPIFFE**
> Please note that SPIFFE must be enabled in the [install configuration](https://doc.traefik.io/traefik/v3.8/reference/install-configuration/tls/spiffe) (formerly known as static configuration) before using it to secure the connection between Traefik and the backends.

### `terminationDelay`

As a proxy between a client and a server, it can happen that either side (e.g. client side) decides to terminate its writing capability on the connection (i.e. issuance of a FIN packet).
The proxy needs to propagate that intent to the other side, and so when that happens, it also does the same on its connection with the other side (e.g. backend side).

However, if for some reason (bad implementation, or malicious intent) the other side does not eventually do the same as well,
the connection would stay half-open, which would lock resources for however long.

To that end, as soon as the proxy enters this termination sequence, it sets a deadline on fully terminating the connections on both sides.

The termination delay controls that deadline.
A negative value means an infinite deadline (i.e. the connection is never fully terminated by the proxy itself).

### `proxyProtocol.version`

Traefik supports [PROXY Protocol](https://www.haproxy.org/download/2.0/doc/proxy-protocol.txt) version 1 and 2 on TCP Services.
It can be configured by setting `proxyProtocol.version` on the serversTransport.
The option specifies the version of the protocol to be used. Either 1 or 2.
