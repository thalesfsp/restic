# REST server behind Keycloak (OAuth2 client credentials)

This fork of restic can authenticate to a REST server with an OAuth2 access
token instead of a username and password. restic gets the token from Keycloak
with the client credentials grant: no person and no browser are involved.

```
restic ──(1) client_id + secret──▶ Keycloak token endpoint
       ◀─(2) access token (JWT)───
restic ──(3) Authorization: Bearer <JWT>──▶ oauth2-proxy ──(4) X-Forwarded-User──▶ rest-server
```

1. restic sends its client id and the secret (read from a file) to Keycloak.
2. Keycloak returns a signed access token, valid for a few minutes.
3. restic sends the token with every request.
4. oauth2-proxy checks the signature, issuer, audience and expiry, then
   passes the request to rest-server with the account name in
   `X-Forwarded-User`. rest-server trusts that header and serves only that
   account's repository.

## restic

| Variable | Meaning |
|---|---|
| `RESTIC_REST_OIDC_TOKEN_URL` | Keycloak token endpoint, `https://<keycloak>/realms/<realm>/protocol/openid-connect/token` |
| `RESTIC_REST_OIDC_CLIENT_ID` | client id of the backup machine in Keycloak |
| `RESTIC_REST_OIDC_CLIENT_SECRET_FILE` | path of a file that contains the client secret (mode `0600`) |
| `RESTIC_REST_OIDC_SCOPE` | optional, space separated scopes |

```console
$ export RESTIC_REPOSITORY=rest:https://backup.example.com/service-account-restic-host1/
$ export RESTIC_REST_OIDC_TOKEN_URL=https://keycloak.example.com/realms/lab/protocol/openid-connect/token
$ export RESTIC_REST_OIDC_CLIENT_ID=restic-host1
$ export RESTIC_REST_OIDC_CLIENT_SECRET_FILE=/etc/restic/client-secret
$ restic snapshots
```

Behaviour:

- The secret is only read from the file. It is never accepted on the command
  line or in an environment variable, and it never appears in error messages.
- A token is requested before the first request, cached, and replaced 30
  seconds before it expires (halfway through its lifetime if it lives less
  than a minute). A token without `expires_in` is kept for 60 seconds.
- If the server answers `401 Unauthorized` (token revoked, clock skew),
  restic gets a new token and repeats the request once. A second `401` is an
  error.
- If no token can be obtained, no request is sent to the REST server. If
  Keycloak rejects the client (wrong id or secret, HTTP 4xx), restic stops at
  once. The error shows the HTTP status and the OAuth2 error code (for
  example `401 (unauthorized_client)`), never the text of the response, so
  check the Keycloak log for details. If Keycloak cannot be reached, restic retries with backoff like for any
  other network error, which can take several minutes before it gives up.
- The token is only sent to the scheme, host and port of the repository URL,
  never to another host the server redirects to.
- The token URL must use `https` (plain `http` is accepted for `localhost`
  only) and must not contain a user name or password. `--cacert` applies to
  the token endpoint too. A redirect from the token endpoint is not followed,
  so the secret is only ever sent to that URL.
- The OIDC variables cannot be combined with `RESTIC_REST_USERNAME`,
  `RESTIC_REST_PASSWORD` or a `user:password@` in the repository URL. Without
  the OIDC variables, basic authentication works as before.

## Keycloak

Two clients in the realm: one for the gateway (oauth2-proxy) and one per
backup machine.

### Gateway client (`rest-gateway`)

1. Clients → Create client. Type: OpenID Connect. Client ID: `rest-gateway`.
2. Capability config: Client authentication **on**. Standard flow, direct
   access grants and service accounts can all stay **off**: oauth2-proxy only
   verifies tokens with the realm's public keys here, it never logs anyone in.
   oauth2-proxy still needs the client id and a secret in its configuration.
3. Credentials tab: copy the client secret into the oauth2-proxy secret file.

### Backup machine client (`restic-host1`)

1. Clients → Create client. Type: OpenID Connect. Client ID: `restic-host1`.
2. Capability config: Client authentication **on**, Authorization **off**.
   Authentication flow: tick **Service accounts roles** only, untick Standard
   flow and Direct access grants.
3. Credentials tab: Client Authenticator "Client Id and Secret". Copy the
   secret into `/etc/restic/client-secret` on the backup machine
   (`chmod 600`, owned by the user that runs restic).
4. Client scopes tab → `restic-host1-dedicated` → Add mapper → By
   configuration → **Audience**. Included Client Audience: `rest-gateway`.
   Add to access token: **on**. Without this, oauth2-proxy rejects the token
   because its `aud` claim does not contain `rest-gateway`.
5. Optional, Advanced tab: Access Token Lifespan. The realm default (5
   minutes) is fine; restic refreshes the token on its own.

Keycloak names the service account user `service-account-<client id>`. That
name is the token's `preferred_username` claim, and with the configuration
below it becomes the repository directory on the REST server, e.g.
`service-account-restic-host1`.

To revoke a machine, disable its client or regenerate its secret. Tokens
already issued stay valid until they expire (at most the access token
lifespan).

## oauth2-proxy

Validated with oauth2-proxy v7.15.6. oauth2-proxy accepts the bearer token
only after checking its signature against the realm's keys, the issuer, the
audience (`client_id`) and the expiry.

```toml
provider = "keycloak-oidc"
oidc_issuer_url = "https://keycloak.example.com/realms/lab"
client_id = "rest-gateway"
client_secret_file = "/etc/oauth2-proxy/rest-gateway-secret"
cookie_secret_file = "/etc/oauth2-proxy/cookie-secret"   # 32 random bytes, required even if unused
http_address = "127.0.0.1:4180"
upstreams = [ "http://127.0.0.1:8000/" ]
email_domains = [ "*" ]

# accept JWT bearer tokens, and answer 401/403 instead of redirecting to a login page
skip_jwt_bearer_tokens = true
bearer_token_login_fallback = false
api_routes = [ "^/" ]

# X-Forwarded-User = preferred_username (service-account-<client id>) instead
# of the subject UUID; oauth2-proxy overwrites any X-Forwarded-User the client sends
oidc_email_claim = "preferred_username"
prefer_email_to_user = true
pass_user_headers = true
```

`oidc_issuer_url` must be exactly the `iss` claim of the tokens, i.e. the
Keycloak URL as the backup machines see it. Put TLS in front of oauth2-proxy
(for example Caddy or the proxy that already serves the other apps), or use
its `https_address` and certificate options.

Without `oidc_email_claim` and `prefer_email_to_user`, oauth2-proxy sets
`X-Forwarded-User` to the token's `sub` claim, a UUID, and the repository path
would have to be that UUID.

## rest-server

```console
$ rest-server --path /mnt/backup/restic --listen 127.0.0.1:8000 \
    --append-only --proxy-auth-username X-Forwarded-User --private-repos
```

- `--proxy-auth-username X-Forwarded-User`: trust the user name set by
  oauth2-proxy instead of a htpasswd file.
- `--private-repos`: each account can only use `/<user name>/`, e.g.
  `/service-account-restic-host1/`. A token for one machine does not open
  another machine's repository.
- `--append-only`: clients can add data but not delete or overwrite it, so a
  compromised machine cannot destroy its backups. `forget` and `prune` fail
  with `403 Forbidden`; run them on the server itself against the repository
  directory (local backend).

**rest-server must only be reachable through oauth2-proxy.** Anyone who can
connect to it directly can send their own `X-Forwarded-User` header. Bind it
to `127.0.0.1` (as above) or a socket only oauth2-proxy can reach, or firewall
the port.

## Without Keycloak (break-glass)

The repository is an ordinary restic repository on disk. If Keycloak is down,
for example to restore Keycloak itself, run restic on the storage server
against the directory, with no server and no sign-in:

```console
$ restic -r /mnt/backup/restic/service-account-restic-host1 snapshots
$ restic -r /mnt/backup/restic/service-account-restic-host1 restore latest --target /tmp/restore
```

## How this was tested

- Unit and integration tests in `internal/backend/rest/oidc_test.go` and
  `oidc_int_test.go`, with a mocked token endpoint and gatekeeper, and the
  full restic backend test suite against a real rest-server started with
  `--proxy-auth-username X-Forwarded-User --private-repos`.
- A manual run of the restic binary (`init`, `backup`, `snapshots`, `check`,
  `forget --prune`) through oauth2-proxy v7.15.6 configured as above and
  rest-server v0.15.0 with the flags above. The token issuer in that run was a
  local stand-in that serves OIDC discovery, JWKS and RS256 tokens with the
  claims of a Keycloak service account token, not a real Keycloak server.
