# Connecting to z/OSMF

Use this when you are helping someone call z/OSMF REST APIs on a system they can use. Do the steps in order. Each step has a check. Stop when a check fails and use the troubleshooting section.

The specifications in this repository were captured from `GET /zosmf/api/docs` on 2026-11-28. The captured document's `info.version` is `1.0.0`. That field is not a z/OSMF product version. Which operations respond depends on the z/OSMF version, the PTF level, and which optional services the site has enabled. A 404 on an operation that is present in `spec/services/` can mean the site has not enabled that service.

Do not commit credentials, tokens, cookies, or a host-specific copy of these specs with a filled-in server. Do not invent paths, query names, or JSON fields. Cite the captured operation or an IBM or Zowe page for every new claim.

## Step 1. Ask which system

Ask the person for all of the following before you send a request:

- Hostname or IP address of the z/OSMF server.
- HTTPS port. IBM's z/OS 3.1.0 IZUPRMxx documentation says `HTTP_SSL_PORT` defaults to 443 and that a site can override it: <https://www.ibm.com/docs/en/zos/3.1.0?topic=system-izuprmxx-reference-information>. Use the port they give you.
- z/OS user ID.
- TLS situation: a CA bundle path, a certificate already in the trust store, or an explicit choice to skip verification.
- Whether they call z/OSMF directly, or through Zowe API Mediation Layer. See Step 6 before choosing a URL prefix.

Do not put the password in a file in this repository, and do not write it into the chat if they can pass it another way.

**Check:** You can fill in host, port, user ID, TLS choice, and direct-or-gateway. `git status` shows no new credential file.

## Step 2. Keep secrets out of the repository

Set the connection values in the environment of the shell you use for `curl`. `.gitignore` ignores `.env`, `.netrc`, and `.curlrc`.

```bash
export ZOSMF_HOST="the-host-they-gave-you"
export ZOSMF_PORT="the-port-they-gave-you"
export ZOSMF_USER="their-user-id"
# Prefer letting curl prompt for the password:
#   curl --user "$ZOSMF_USER"
# If the shell is non-interactive, export ZOSMF_PASSWORD in that shell only.
# Do not write it into the repository.
```

**Check:** `git status --short` is empty of `.env`, `.netrc`, and any file that contains the password. `git check-ignore -v .env .netrc` reports the ignore rule when those names exist.

## Step 3. Choose TLS on purpose

Pick one of these and keep it in `TLS_OPT` for the later commands.

Trust store already has the site CA, or the certificate is publicly trusted:

```bash
TLS_OPT=()
```

Site CA bundle file:

```bash
TLS_OPT=(--cacert "$ZOSMF_CA_BUNDLE")
```

Certificate that this machine does not trust, including a self-signed certificate, and they have accepted the risk:

```bash
TLS_OPT=(--insecure)
```

`--insecure` does not authenticate the server. A network attacker can present a different certificate and read or change the user ID and password. Prefer a CA bundle. Use `--insecure` only when they have said the certificate is not in the trust store and they still want the call to proceed.

**Check:** `TLS_OPT` matches the situation they described. You can point at the choice in the command you are about to run.

## Step 4. Send Basic authentication and the CSRF header

IBM documents HTTP Basic authentication: the client sends a z/OS user ID and password. The same page's curl examples send header `X-CSRF-ZOSMF-HEADER` with the value `dummy`. The header may be any value, including an empty string. It is required for browser and non-browser applications when CSRF checking is on. `CSRF_SWITCH` defaults to `ON`.

- <https://www.ibm.com/docs/en/zos/3.1.0?topic=guide-using-zosmf-rest-services>
- <https://www.ibm.com/docs/en/zos/3.1.0?topic=system-izuprmxx-reference-information>

The service files model this as security scheme `basicAuth` and a required path parameter `X-CSRF-ZOSMF-HEADER`.

**Check:** The `curl` command includes `--user` and `--header "X-CSRF-ZOSMF-HEADER: dummy"`. It does not print the password in its arguments in a way that will be committed.

## Step 5. Three read checks

Run these against the host and port from Step 1. The paths are the direct z/OSMF paths from the captured spec. They already include `/zosmf`.

The checks use `curl`. `--user "$ZOSMF_USER"` prompts for the password. For a non-interactive shell, use `--user "${ZOSMF_USER}:${ZOSMF_PASSWORD}"` and do not record the shell history in the repository.

### 5a. `GET /zosmf/info`

Captured operation `RetrievezOSMFinformation` in [`spec/services/information-apis.yaml`](spec/services/information-apis.yaml). The captured operation has no query parameters. The service file adds the CSRF header.

```bash
curl --silent --show-error \
  --write-out "\nHTTP_STATUS:%{http_code}\n" \
  --header "X-CSRF-ZOSMF-HEADER: dummy" \
  --header "Accept: application/json" \
  --user "$ZOSMF_USER" \
  "${TLS_OPT[@]}" \
  "https://${ZOSMF_HOST}:${ZOSMF_PORT}/zosmf/info"
```

**Check:** The status line is `HTTP_STATUS:200` and the body is a JSON object. If the object contains `zosmf_version`, `zosmf_full_version`, `zos_version`, or `api_version`, those are the running system's values from this response. Absence of a field is allowed: the captured schema does not mark them required. A certificate error, a non-200 status, or a non-JSON body fails this step.

### 5b. `GET /zosmf/restfiles/ds?dslevel=`

Captured operation `GetListDataSets` in [`spec/services/dataset-apis.yaml`](spec/services/dataset-apis.yaml). Query parameter `dslevel` is marked required. The description also says either `dslevel` or `volser` must be specified. Both texts are in the captured operation. Ask the person for a data set name filter they are allowed to list. Do not assume the user ID is a high-level qualifier.

The captured description says the value must be URL-encoded, and that a percent-sign wildcard has to be sent as `%25`. `curl --data-urlencode` does that encoding. It also says the name, including wildcards, cannot exceed 44 characters and that lowercase is folded to uppercase.

```bash
export ZOSMF_DSLEVEL="the-filter-they-gave-you"
curl --silent --show-error --get \
  --write-out "\nHTTP_STATUS:%{http_code}\n" \
  --data-urlencode "dslevel=${ZOSMF_DSLEVEL}" \
  --header "X-CSRF-ZOSMF-HEADER: dummy" \
  --header "Accept: application/json" \
  --user "$ZOSMF_USER" \
  "${TLS_OPT[@]}" \
  "https://${ZOSMF_HOST}:${ZOSMF_PORT}/zosmf/restfiles/ds"
```

**Check:** `HTTP_STATUS:200` and a JSON object. The captured 200 schema includes `items`, `returnedRows`, and `JSONversion`. An empty `items` array with status 200 is a completed call, not a transport failure. A 4xx or 5xx status fails this step. Show them the status and the response body, not the `Authorization` header.

### 5c. `GET /zosmf/restjobs/jobs?owner=`

Captured operation `GetListJobs` in [`spec/services/jobs-apis.yaml`](spec/services/jobs-apis.yaml). Query parameter `owner` is optional. The captured description says it defaults to the z/OS user ID, is folded to uppercase, and cannot exceed eight characters. Pass the user ID they gave you when they want that user's jobs.

```bash
export ZOSMF_OWNER="the-owner-they-gave-you"
curl --silent --show-error --get \
  --write-out "\nHTTP_STATUS:%{http_code}\n" \
  --data-urlencode "owner=${ZOSMF_OWNER}" \
  --header "X-CSRF-ZOSMF-HEADER: dummy" \
  --header "Accept: application/json" \
  --user "$ZOSMF_USER" \
  "${TLS_OPT[@]}" \
  "https://${ZOSMF_HOST}:${ZOSMF_PORT}/zosmf/restjobs/jobs"
```

**Check:** `HTTP_STATUS:200` and a JSON array. The captured 200 schema is an array of job objects. An empty array with status 200 means the filter matched nothing.

## Step 6. Direct z/OSMF or Zowe API Mediation Layer

The paths in `spec/services/` are the direct z/OSMF paths. They start with `/zosmf`. Use them unchanged when the person calls z/OSMF directly.

Zowe documents a gateway in front of z/OSMF. The prefix is site-specific, and Zowe's own pages do not publish one string for it:

- Zowe 3 breaking changes say to call `{apimlUrl}/ibmzosmf/{zosmfEndpoint}` rather than `{apimlUrl}/zosmf/{zosmfEndpoint}`: <https://docs.zowe.org/v3.5.x/whats-new/breaking-changes-v3/>
- Zowe 2.15 shows an example base path `ibmzosmf/api/v1` and says the format can vary by site: <https://docs.zowe.org/v2.15.x/user-guide/cli-using-integrating-apiml/>
- Zowe 3.4 shows an example gateway URL `https://gateway:10010/ibmzosmf/api/restjobs/jobs/...` for unversioned z/OSMF routing: <https://docs.zowe.org/v3.4.x/extend/extend-apiml/implementing-routing-to-the-api-gateway/>

Those examples disagree in detail. Do not copy one of them into a service file, and do not pick one unless the person says it is the prefix their gateway uses. Ask them for the gateway host, port, and path prefix. Then run Step 5 again with that origin and with the prefix immediately before `/zosmf/...`.

No `basePath` variable is in the service files. The captured swagger has no `basePath`.

**Check:** They told you "direct", and the three checks used `https://host:port/zosmf/...`, or they told you a gateway prefix and the three checks used that prefix. You can quote where the prefix came from.

## Step 7. Use a service file when you add a call

1. Find the operation in [`spec/INDEX.md`](spec/INDEX.md).
2. Open the service file named there.
3. Use that operation's method, path, parameter names, `requestBody` media types, and response codes.
4. Substitute `host` and `port` from Step 1. Leave the committed server template as `https://{host}:{port}`.
5. Send `X-CSRF-ZOSMF-HEADER` and Basic authentication unless the person is using a token flow they can point at in the captured operation text.
6. If you change a service file, validate every file with the command in [`README.md`](README.md) and add the edit to [`spec/CHANGES.md`](spec/CHANGES.md). Cite the captured document or an IBM or Zowe URL for the change.

**Check:** The new request's method, path, and field names appear in the service file you named. `openapi-spec-validator` accepts the file you edited.

## Troubleshooting

**Certificate error.** The trust store does not contain the server certificate. Go back to Step 3. Do not switch to `--insecure` unless they accept that tradeoff.

**Connection refused or timeout.** Confirm host and port with them. The IZUPRMxx default of 443 is only a default. Their server can listen elsewhere.

**401.** IBM's login page for `POST /zosmf/services/authenticate` lists these outcomes, among others: return code 8 reason 1 when the user ID, password, or SAF access is rejected; return code 8 reason 12 when the password or passphrase is expired; return code 8 reason 28 when the user ID is revoked. If the z/OSMF setting "Display error details when login fails" is off, an expired or revoked user ID is reported as the general failure (return code 8, reason 1). Source: <https://www.ibm.com/docs/en/zos/3.1.0?topic=services-log-in-zosmf-server>.

The captured change operation is `PUT /zosmf/services/authenticate` with JSON fields `userID`, `oldPwd`, and `newPwd`, header `Content-Type: application/json`, and `X-CSRF-ZOSMF-HEADER`. IBM's authentication page lists that PUT as "Change the user password or passphrase": <https://www.ibm.com/docs/en/zos/3.1.0?topic=services-zosmf-authentication>. The z/OS 3.2.0 page for the same operation describes `oldPwd` as the current password and `newPwd` as the replacement, and says `Content-Type` is `application/json`: <https://www.ibm.com/docs/en/zos/3.2.0?topic=services-change-user-password-passphrase>. The login page says to reset an expired password. It was not verified here that an expired password is accepted as `oldPwd`.

```bash
python3 -c 'import json, os, sys; json.dump({"userID": os.environ["ZOSMF_USER"], "oldPwd": os.environ["ZOSMF_OLD_PASSWORD"], "newPwd": os.environ["ZOSMF_NEW_PASSWORD"]}, sys.stdout)' \
  | curl --silent --show-error --request PUT \
    --write-out "\nHTTP_STATUS:%{http_code}\n" \
    --header "X-CSRF-ZOSMF-HEADER: dummy" \
    --header "Content-Type: application/json" \
    --user "$ZOSMF_USER" \
    "${TLS_OPT[@]}" \
    --data-binary @- \
    "https://${ZOSMF_HOST}:${ZOSMF_PORT}/zosmf/services/authenticate"
```

`python3` is used here only to JSON-encode the three environment values. A quote or backslash in a password stays inside the JSON string. The values are not written into a repository file.

**Check for a password change:** `HTTP_STATUS:200` and a JSON body. The captured schema requires `returnCode`, `reasonCode`, and `message`. Do not store the old or new password in the repository.

**403.** The user is known and is not allowed to call that resource. IBM's Swagger interface page gives the browser address for the Swagger UI and the EJBROLE profiles that need READ access: <https://www.ibm.com/docs/en/zos/3.1.0?topic=guide-using-zosmf-rest-services>. The captured document itself was served from `GET /zosmf/api/docs`. A 403 on another path means that path is forbidden for this user, not that the host is wrong.

**404.** The path is not served by this system, or the resource name is wrong. Compare the path with `spec/INDEX.md`. Remember that optional services may be absent even though the captured document lists them.
