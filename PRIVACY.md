# Privacy policy — TLSProxy for TerraMaster TOS 7

Last updated: 2026-12-28. This policy covers the TOS 7 package of TLSProxy published by Venel (https://github.com/v3nel/tos-tlsproxy). The package runs the upstream application (https://github.com/c2FmZQ/tlsproxy) on your own NAS.

## 1. Who is responsible

The package is self-hosted. You, the owner of the NAS, are the only controller of the data the application stores. The package author (Venel) does not run any server for this app and receives no data from your installation: no telemetry, no analytics and no crash reports are added by the package.

## 2. What is stored, data flows, and where

All data stays on your NAS, under the application data folder:

- Proxy configuration (config/config.yaml), auto-generated encryption passphrase (config/secrets/passphrase, mode 600), encrypted master key, TLS certificates, OCSP cache, and optional local PKI/SSH CA keys or SSO tokens under cache/.
- DockerAppData/tlsproxy/config (mounted at /config): config.yaml and secrets/passphrase (mode 600 inside mode 700 secrets directory)
- DockerAppData/tlsproxy/cache (mounted at /.cache): encrypted masterkey, tokens, ACME certificate cache, writable HOME, and runtime helper

**Data flows:** With default configuration (backends: []), TLSProxy handles only local incoming requests (HTTP 302 redirect on port 10080) and stores its encrypted master key in DockerAppData/tlsproxy/cache. When backends are configured, traffic flows between external/LAN clients, TLSProxy, and the backend services you specify.

## 3. Retention period

Data is kept on your NAS until you delete it in the application or remove the application data folder. Container logs are rotated automatically (3 files of 10 MB). Uninstalling the app keeps this folder unless you choose to delete the application data in the App Center; when you do, it is removed.

## 4. Your rights (access, rectification / correction, portability / export, erasure / deletion)

Because all data lives locally on your NAS, you can exercise every right yourself without contacting the package author:

- **Access**: inspect stored files directly in the TOS File Manager under `DockerAppData/tlsproxy`, or view your records in the application interface.
- **Rectification / Correction**: edit settings, configuration files, or records directly inside the application or in `DockerAppData/tlsproxy` (restart the app after editing config files).
- **Portability / Export**: copy or archive `DockerAppData/tlsproxy` (and use any built-in export feature of TLSProxy) with the TOS File Manager or standard backup tools.
- **Erasure / Deletion**: delete individual records inside the application, or erase everything permanently by uninstalling TLSProxy in the App Center with "delete application data" enabled (or removing `DockerAppData/tlsproxy`).

If other people use your instance, you are responsible for answering their requests (GDPR articles 15 to 21 where they apply).

## 5. Security measures

- The containers run as a non-root user (UID:GID 1000:1000), with init: true, stop_grace_period: 30s, all Linux capabilities dropped (cap_drop: [ALL]), and no-new-privileges:true.
- Shell wrappers terminate with exec so SIGTERM stops PID 1 cleanly with zero zombie processes.
- No privileged mode, no host network, no Docker socket, no sensitive host bind mount, and no reserved TOS system port are used.
- No secrets, tokens, or passwords are hardcoded or set empty in docker-compose.yml; first-start secrets (where generated) use umask 077 with mode 700 directories / mode 600 files and are never logged.
- The image is pulled from Docker Hub and pinned by digest (c2fmzq/tlsproxy:v0.30.0-http2legacy).
- The main image is FROM scratch (0 HIGH / 0 CRITICAL CVEs in Trivy scan) and runs as UID:GID 1000:1000.
- The encryption passphrase is generated on first start into config/secrets/passphrase with umask 077 (directory mode 700, file mode 600), read directly at startup, never hardcoded in docker-compose.yml, and never printed to logs.
- Keep the NAS and this app updated, use strong passwords, and do not expose the port to the Internet without a reverse proxy with HTTPS.

## 6. Sharing with third parties — APIs, endpoints, and regions

The package itself shares nothing and sends no telemetry. Network connections, third-party APIs, endpoints, and regions used by the application:

- With the default empty configuration (backends: []), TLSProxy is 100% local and contacts no third-party APIs.
- Once you add domain backends in config/config.yaml (acceptTOS: true accepts the Let's Encrypt Subscriber Agreement), TLSProxy contacts the Let's Encrypt ACME API (https://acme-v02.api.letsencrypt.org, United States) to issue/renew certificates and OCSP responders for certificate status.
- If you configure optional OIDC/SAML identity providers or ECH DNS publishing, TLSProxy contacts only the endpoints and regions you specify.

## 7. Deletion channel and contact

- To delete all data: App Center → TLSProxy → Uninstall → choose to delete the application data, or delete the folder DockerAppData/tlsproxy in the file manager.
- Questions about this package or this policy: open an issue at https://github.com/v3nel/tos-tlsproxy/issues (no account data is needed; do not post personal data).
- Questions about the application itself: https://github.com/c2FmZQ/tlsproxy/issues

## Résumé en français

Toutes les données restent sur votre NAS, dans le dossier DockerAppData/tlsproxy. L'auteur du paquet ne reçoit aucune donnée (pas de télémétrie). Conservation : jusqu'à ce que vous les supprimiez. Vos droits en libre-service (accès, rectification/correction, portabilité/export, effacement/suppression) s'exercent directement sur le NAS via l'application ou le gestionnaire de fichiers TOS. API tierces : voir la section 6 ci-dessus. Suppression : désinstaller l'app en choisissant de supprimer les données, ou supprimer le dossier DockerAppData/tlsproxy. Contact : https://github.com/v3nel/tos-tlsproxy/issues
