# z/OSMF REST specifications

This repository holds an OpenAPI view of the z/OSMF REST APIs and the notes for using them against a z/OSMF system you can reach.

The captured document is [`spec/ibm/zosmf-api.swagger.json`](spec/ibm/zosmf-api.swagger.json). It is IBM's z/OSMF REST API document as served by a z/OSMF system at `GET /zosmf/api/docs`, captured on 2026-11-28. The document's `info.title` is "z/OSMF REST APIs" and its `info.description` is "Discover REST APIs for z/OSMF". Its `info.version` is `1.0.0`. That field is not a z/OSMF product version. The product release was not in the captured document. A running system can report `zosmf_version`, `zosmf_full_version`, and `zos_version` from `GET /zosmf/info` when it sends those fields.

One top-level `host` field named a single system. It was removed before commit. See [`spec/CHANGES.md`](spec/CHANGES.md). Nothing else in the captured JSON was changed.

[`spec/services/`](spec/services/) is an OpenAPI 3.0.3 view: one file per IBM tag, 21 files. The captured document has 254 operations. The service files have 253 OpenAPI operations because two UNIX file PUTs use the same path template. See [`spec/CHANGES.md`](spec/CHANGES.md). Each file is self-contained. The server URL is `https://{host}:{port}`. `host` defaults to the placeholder `zosmf.example.com`. `port` defaults to `443` because IBM's z/OS 3.1.0 IZUPRMxx documentation says `HTTP_SSL_PORT` defaults to 443 and a site can override it. That is a statement about the product documentation, not about the system that served the captured document. Paths already start with `/zosmf`. The captured swagger has no `basePath`.

Which of these operations a system actually serves depends on the z/OSMF version, the PTF level, and which optional services the site has enabled.

[`spec/INDEX.md`](spec/INDEX.md) lists every service file and every operation. [`AGENTS.md`](AGENTS.md) is the connection procedure for an agent: collect the caller's host, port, user ID, and certificate setup, then run `curl` checks.

There is no license file. The repository did not have one, and none is added here.

## What is in the service files

Each service file has:

- `info.title`, `info.description`, and `info.version` (`1.0.0`, the captured document field, not a product version)
- a templated server
- HTTP Basic authentication (`basicAuth`)
- header `X-CSRF-ZOSMF-HEADER` required on every path
- the paths for that tag and the component schemas those paths use

IBM documents Basic authentication and the CSRF header in [Using the z/OSMF REST services](https://www.ibm.com/docs/en/zos/3.1.0?topic=guide-using-zosmf-rest-services). `CSRF_SWITCH` defaults to `ON` in [IZUPRMxx](https://www.ibm.com/docs/en/zos/3.1.0?topic=system-izuprmxx-reference-information). The header value may be any string, including an empty string. IBM's curl examples use `dummy`.

The captured swagger did not define security schemes. It also described client certificates and, on `DELETE /zosmf/services/authenticate`, cookies named `LtpaToken2` and `jwtToken`. Those are not separate schemes in the service files. The operation text is unchanged.

## Check the service files

The check uses `PyYAML` and `openapi-spec-validator`. They are not dependencies of this repository.

```bash
python3 - << 'PY'
from pathlib import Path
import yaml
from openapi_spec_validator import validate_spec

for path in sorted(Path("spec/services").glob("*.yaml")):
    validate_spec(yaml.safe_load(path.read_text()))
    print("ok", path)
PY
```

## Later work

These calls are the captured operations a later client can wrap. This repository does not include that client.

- Define and manage VSAM clusters through `PUT /zosmf/restfiles/ams` (AMS APIs (IDCAMS)). The captured body is JSON. The required `input` array holds IDCAMS command lines. The captured example is a `DEFINE CLUSTER` statement.
- Read and write data set and USS file contents through the Dataset APIs and File APIs, and later present records as JSON. The captured read operations return the media types they declare. They are not a separate JSON-record API.
- Submit batch JCL through `PUT /zosmf/restjobs/jobs` (Jobs APIs). The captured operation accepts `text/plain`, `application/json`, and `application/octet-stream`. The captured spec has no separate File Manager tag. IBM File Manager batch JCL would be submitted as JCL through this jobs operation.
- Call the same operations from a notebook, and later expose them as LangChain or LangGraph tools.

Do not invent request fields. Read the operation in the service file, and record any spec edit in `spec/CHANGES.md`.
