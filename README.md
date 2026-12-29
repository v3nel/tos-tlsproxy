# TLSProxy for TerraMaster TOS 7

TLSProxy is a lightweight open-source TLS termination and reverse proxy with automatic Let's Encrypt certificates, SNI routing, HTTP/2 and QUIC/HTTP3 support, optional client TLS certificates, SSH certificate authority, and OIDC/SAML/passkey authentication.

TOS 7 App Center package (Docker, x86_64 and aarch64) of [TLSProxy](https://github.com/c2FmZQ/tlsproxy), published by Venel.

- Help and privacy policy (config.ini help link): https://v3nel.github.io/tos-tlsproxy/
- Privacy policy: [PRIVACY.md](PRIVACY.md)
- Web interface after install: http://<NAS-IP>:10080

## Features

- Automatic Let's Encrypt TLS certificate acquisition and renewal (HTTP-01 and TLS-ALPN-01)
- SNI-based reverse proxy for HTTP/HTTPS, TCP, TLS passthrough, SSH, and QUIC/HTTP3
- Encrypted on-disk secret storage using an auto-generated passphrase (mode 600)
- Optional built-in PKI/SSH certificate authorities and OIDC, SAML, or passkey SSO rules
- Minimal FROM scratch runtime image with 0 HIGH and 0 CRITICAL Trivy vulnerabilities

## How to use

1. TLSProxy has no graphical admin dashboard: all routing rules live in config/config.yaml inside DockerAppData/tlsproxy. First start creates a minimal valid file with backends: [] and redirects HTTP requests on port 10080 to HTTPS (HTTP 302).
2. Edit config/config.yaml to uncomment and adapt the example backend with your domain names and internal NAS services (for example 192.168.1.20:8080). TLSProxy reloads changes automatically every 30 seconds.
3. Forward external TCP ports 80 and 443 (plus UDP 443 for QUIC/HTTP3) on your router to NAS ports 10080 and 10443 when using Let's Encrypt certificates.
4. Back up config/secrets/passphrase together with config/config.yaml: the passphrase decrypts the master key and certificates stored under cache/. Never delete it unless you intend to re-issue certificates.

## Package details

| Item | Value |
|---|---|
| App ID | tlsproxy |
| Package version | 0.30.0 |
| Image | c2fmzq/tlsproxy:v0.30.0-http2legacy (Docker Hub) |
| Multi-arch index digest | sha256:25005c0533f933d2d350f04a1c04f1d807f89a11544c2510e4ebde51e465a83e |
| x86_64 digest | sha256:9ba8c0ca8516a547d1a62e17495fd7f609894c0b32b7a9ce894736e4dad899c2 |
| aarch64 digest | sha256:c9b14489983e7634edd0bc76c0051d975c3b8cdf7c079ccf9311c35bada3ed5d |
| User | 1000:1000 (non-root) |

Ports (NAS → container):

| NAS | Container | Use |
|---|---|---|
| 10080 | 10080 | web interface (http) |
| 10443 | 10443 | HTTPS / TLS termination (SNI, HTTP/2, TCP, SSH) |
| 10443/udp | 10443/udp | QUIC / HTTP/3 |

Data folders:

| NAS | Container | Content |
|---|---|---|
| `DockerAppData/tlsproxy/config` | `/config` | config.yaml and secrets/passphrase (mode 600 inside mode 700 secrets directory) |
| `DockerAppData/tlsproxy/cache` | `/.cache` | encrypted masterkey, tokens, ACME certificate cache, writable HOME, and runtime helper |

Archives (dist/):

~~~
edde5c812865652af0ddb8120dc3d57e3dec57c4ec191fd06be6c5d840635d20  tlsproxy_x86_64.tar.gz
87a0706c9daf18abcae4e3ca9b148bd53d10e68aa5d5277233ff4606f7e234b2  tlsproxy_aarch64.tar.gz
~~~

## Build and test

~~~sh
make build   # regenerate package/ and dist/ from tos7-spec.json + image-lock.json
make test    # static checks, official TOSAppSelfTestingTool, live Docker smoke test
~~~

No timezone is set: the containers use the NAS timezone. No root, no privileged mode, no host network, no reserved TOS port.

## License

Packaging files: MIT, see [LICENSE](LICENSE). TLSProxy itself: MIT, see [NOTICE](NOTICE).
