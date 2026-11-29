# z/OSMF connection

`spec/services/` holds one OpenAPI 3.0.3 file per z/OSMF REST service. Each file lists that service's operations, parameters, and schemas. The server URL is `https://{host}:{port}`. Calls use HTTP Basic authentication and the header `X-CSRF-ZOSMF-HEADER`.

Before you call a system, ask the user for:

- z/OSMF host
- HTTPS port
- z/OS user ID
- whether the server certificate is self-signed

Do not write the password into the repository. Let `curl` prompt for it.

Check the connection with `GET /zosmf/info`. Add `-k` only when the certificate is self-signed. `-k` skips certificate verification.

```bash
curl --silent --show-error \
  --header "X-CSRF-ZOSMF-HEADER: dummy" \
  --header "Accept: application/json" \
  --user "$ZOSMF_USER" \
  "https://${ZOSMF_HOST}:${ZOSMF_PORT}/zosmf/info"
```

A successful check returns HTTP 200 and a JSON object. `dummy` is a placeholder header value; any value is accepted, including an empty string.
