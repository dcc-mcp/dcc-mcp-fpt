# Install dcc-mcp-fpt

<!-- install-sop-version: 1 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dcc-buddy-shotgrid-icon-dark.svg">
  <img align="right" src="docs/assets/dcc-buddy-shotgrid-icon.svg" width="32" height="32" alt="">
</picture>

This runbook installs, verifies, upgrades, and removes the DCC-MCP adapter for
Autodesk Flow Production Tracking (ShotGrid) following the
[DCC-MCP Adapter Install SOP v1](https://dcc-mcp.github.io/dcc-mcp-core/guide/adapter-install-sop).
This adapter is a standalone service. It does not install anything into a DCC
application. The Python wheel owns the MCP server; a version-pinned `fpt`
binary owns bounded ShotGrid API commands.

## Requirements

- **Host/endpoint:** an operator-owned Autodesk Flow Production Tracking
  (ShotGrid) site reachable over the network. No host application plug-in,
  local SDK, or GUI installation is required.
- **Python:** 3.8-3.12, in the environment that owns the standalone service.
  Use the same interpreter for pip, `doctor`/`status`/`verify`, and startup.
- **dcc-mcp-core:** `>=0.22.2,<1.0.0`; enforced by `doctor` and `verify`.
- **Platforms:** Windows x86-64, macOS Apple silicon/Intel, and Linux x86-64.
  See the version matrix below.
- **Permissions:** write access to the selected Python environment for pip and
  to the per-user `fpt` cache directory; read access to the operator's
  credential store for the selected authentication mode. No elevation is needed.
- **Authentication:** one operator-owned mode: an `fpt` profile, script user,
  user/password, or session token.
- **Policy:** a `SHOTGRID_PERMISSION_LEVEL` ceiling of `read`, `write`, or `admin`;
  when unset the server defaults to `admin`. Set `SHOTGRID_PERMISSION_LEVEL=read`
  (or `SHOTGRID_READ_ONLY=true`) explicitly to restrict writes and deletes.

Secrets belong in the OS credential store, a local secret manager, or process
environment. Never put passwords, API keys, or session tokens in MCP arguments,
repository files, logs, or receipts.

## Supported versions and platforms

Use `<target-python>` below for the exact interpreter that will own the
standalone service (for example `python`, `python3.12`, or a virtual
environment's `python`). Interpreter selection for the wheel install is
`--python` > `DCC_MCP_INSTALL_PYTHON` > the chosen `<target-python>`; the
universal Core installer records the selected source in its plan.

| Platform | Python | dcc-mcp-core | Pinned `fpt` asset |
| --- | --- | --- | --- |
| Windows x86-64 | 3.8-3.12 | `>=0.22.2,<1.0.0` | `x86_64-pc-windows-msvc` |
| macOS Apple silicon | 3.8-3.12 | `>=0.22.2,<1.0.0` | `aarch64-apple-darwin` |
| macOS Intel | 3.8-3.12 | `>=0.22.2,<1.0.0` | `x86_64-apple-darwin` |
| Linux x86-64 | 3.8-3.12 | `>=0.22.2,<1.0.0` | `x86_64-unknown-linux-gnu` |

The adapter currently pins `fpt` 0.2.25. Unsupported architectures must use an
operator-managed binary through `DCC_MCP_FPT_CLI_PATH`; the adapter never
scrapes a mutable "latest" download. `doctor`, `status`, and `verify` enforce
the Core, `fpt`, and platform floors and report detected versions instead of
attempting a best-effort connection.

## Agent quick path

Generate and review the universal Core plan, then execute the approved wheel
plan non-interactively:

Prerequisite: `dccmcp` must be on `PATH`; install it as described in the
README "Install or update the CLI" section.

```bash
dccmcp install --dcc-type fpt --json
dccmcp install --dcc-type fpt --execute --json
```

Or install the published wheel directly into the environment that will own the
standalone service, then inspect with the read-only diagnostics using the same
interpreter:

```bash
<target-python> -m pip install "dcc-mcp-fpt<1.0.0"
<target-python> -m dcc_mcp_fpt doctor --json
<target-python> -m dcc_mcp_fpt status --json
```

`doctor` and `status` are strictly read-only, including the pinned cache. They
report binary provenance, checksum state, Core and `fpt` versions,
configuration and credential-presence booleans, the effective permission
ceiling, and machine-executable `next_steps`. For a pinned cache entry the
version is known from the immutable pin; only an operator-managed executable is
checked with `fpt --version`. Neither `doctor` nor `status` ever runs
`fpt auth test` or probes the live ShotGrid endpoint, so
`verify.directly_usable` remains `false` with
`outcome: "preflight_passed"` and a `verify_usable_state` next step.

The result follows Install SOP schema version `1` with the required
`schema_version`, `status`, `dcc_type`, `adapter_version`, `core_version`,
`steps`, `next_steps`, `receipt_path` (`null` for these read-only checks),
and `verify` fields. After configuring credentials, run the usable-state
check:

```bash
dcc-mcp-fpt verify --json
```

After configuring credentials, use the same interpreter for the usable-state
check:

```bash
<target-python> -m dcc_mcp_fpt verify --json
```

`verify` may populate or repair only the immutable pinned `fpt` cache. It
downloads the exact release asset and checks its SHA-256 against the digest
pinned in the adapter before extraction, stages the executable and its
`<executable>.sha256` record in the same directory, and atomically replaces the
cache entry. It never provisions an explicit `DCC_MCP_FPT_CLI_PATH` override.

Stable exit codes (shared with the Core Install SOP contract):

| Code | Meaning |
| ---: | --- |
| `0` | Plan or operation passed; `directly_usable: true` only for `verify` (`doctor`/`status` report `preflight_passed` and `directly_usable: false`) |
| `10` | Preflight failed: platform, binary, checksum, version, configuration, or permission |
| `20` | Reserved for artifact acquisition failure |
| `30` | Reserved for installation failure |
| `40` | Preflight passed but the bounded authentication/connectivity check failed |
| `50` | Reserved for restart-required deferred cleanup |

Exit `50` is never fabricated by this standalone adapter. The JSON output
never returns credential values or raw child-process output.

## Manual path

Prefer a secure local profile because `fpt` stores its secret in the operating
system credential store:

```bash
fpt auth login --profile example-profile \
  --site https://example.shotgrid.autodesk.com \
  --auth-mode user-password \
  --username artist@example.com \
  --open-browser
```

Configure only the profile reference and bounded policy in the adapter process:

```bash
export SHOTGRID_URL="https://example.shotgrid.autodesk.com"
export SHOTGRID_FPT_PROFILE="example-profile"
export SHOTGRID_PERMISSION_LEVEL="read"
dcc-mcp-fpt verify --json
```

On Windows PowerShell, use `$env:NAME = "value"` and invoke the module with the
target interpreter (for example `python -m dcc_mcp_fpt verify --json`).
Diagnostics and the service read `os.environ` only: editing `.env` alone does
not load those values into either process. Export them in the shell before
running diagnostics or service startup, or load the file explicitly:

- macOS/Linux (bash/zsh): `set -a; . ./.env; set +a`
- Windows PowerShell: `Get-Content .env | Where-Object { $_ -match '^[^#]' } | ForEach-Object { $k, $v = $_ -split '=', 2; $env:$k = $v.Trim('"') }`
- Windows cmd.exe: `for /f "usebackq tokens=1,* delims==" %A in (".env") do set "%A=%B"`
- Docker: `--env-file .env` loads the file into the container environment.

A script-user deployment can instead set `SHOTGRID_SCRIPT_NAME` and
`SHOTGRID_SCRIPT_KEY`; user/password and session-token modes use the variables
documented in the main README. Diagnostics report only whether the required
values are present.

An operator-managed binary is an explicit trust boundary:

```bash
export DCC_MCP_FPT_CLI_PATH="/opt/studio/bin/fpt"
dcc-mcp-fpt verify --json
```

The JSON report marks this provenance as `explicit_override` and does not claim
the adapter verified its checksum. The executable must still satisfy the `fpt`
version floor and the typed authentication check.

## Run modes

Start the default HTTP service and local gateway:

```bash
dcc-mcp-fpt http
```

Run without gateway registration or use stdio:

```bash
dcc-mcp-fpt http --no-gateway
dcc-mcp-fpt stdio --no-gateway
```

ASGI remains available for an operator-managed process server:

```bash
uvicorn dcc_mcp_fpt.asgi:app --host 127.0.0.1 --port 8000
```

For Docker, build the repository image and inject configuration at runtime:

```bash
docker build -t dcc-mcp-fpt .
docker run --rm -p 9765:9765 --env-file .env dcc-mcp-fpt
```

Do not bake secrets into an image. Mount credential/profile stores using the
platform's secret mechanism when profile authentication is required.

The adapter invokes `fpt` as a bounded synchronous child for one typed command
at a time. It does not own a resident binary daemon, generic child supervisor,
thread pump, or job registry. Core sidecar launch/wait helpers therefore do not
match this process lifetime; the MCP server and gateway continue to use Core's
public lifecycle.

## Verify

Run the read-only summary and the usable-state check after installation or
configuration changes:

```bash
dcc-mcp-fpt status --json
dcc-mcp-fpt verify --json
```

`status --json` performs the same bounded prerequisite checks as `doctor`
without launching `fpt` or touching the cache. `verify --json` proves the
version floor for an operator-managed binary, may repair only the immutable
pinned cache, and additionally runs a bounded `fpt auth test` call. All three
emit `steps[]`, `next_steps[]`, `failure_stage`, `failure_reason`, and
`verify.directly_usable`, and return stable exit codes. `directly_usable: true`
is reserved for `verify`; `doctor` and `status` exit `0` with
`outcome: "preflight_passed"` and a `verify_usable_state` next step.
`receipt_path` is always `null` because these checks are read-only; when the
wheel was installed through the universal Core command, `dccmcp` owns its
install receipt.

The `dcc-mcp-fpt doctor --json`, `dcc-mcp-fpt status --json`, and
`dcc-mcp-fpt verify --json` forms used elsewhere in this runbook assume the
`<target-python>` environment is active on `PATH`; substitute
`<target-python> -m dcc_mcp_fpt` if it is not.

`directly_usable: true` requires all of the following:

1. Compatible Core and `fpt` versions.
2. A present executable with acceptable provenance; pinned cache entries must
   match their local digest record.
3. An endpoint and complete selected credential mode.
4. A valid permission ceiling.
5. A successful bounded `fpt auth test --output json` call.

No real ShotGrid CRUD is performed by doctor or verify.

## Cache and integrity

Pinned entries use these per-user roots:

- Windows: `%LOCALAPPDATA%\dcc-mcp-fpt\fpt\0.2.25\<asset>\`
- Linux/macOS: `${XDG_CACHE_HOME:-~/.cache}/dcc-mcp-fpt/fpt/0.2.25/<asset>/`

The executable is accompanied by `<executable>.sha256`. A missing or mismatched
record makes the cache unusable. `verify` re-downloads only the fixed versioned
asset and checks its SHA-256 against the release digest pinned in the adapter
before replacement. Checksum mismatch, untrusted asset, download failure, and
unsupported platform all fail closed; no unverified payload is executed.

## Upgrade

Stop the adapter process, upgrade the wheel, and verify again:

```bash
python -m pip install --upgrade "dcc-mcp-fpt"
dcc-mcp-fpt verify --json
```

An adapter release changes `FPT_VERSION` only alongside reviewed asset names and
their pinned SHA-256 digests. A new pin uses a new version directory;
it never overwrites the previous version with a mutable CDN or "latest" URL.
After successful verification, old version directories may be removed manually.

## Uninstall and cleanup

Stop all `dcc-mcp-fpt` processes before cleanup. Remove the Python wheel:

```bash
python -m pip uninstall dcc-mcp-fpt
```

The `fpt` cache is adapter-owned and contains executables, not credentials. To
reclaim space, delete the exact version directory shown above, or the enclosing
`dcc-mcp-fpt/fpt` directory after confirming no installed adapter uses it.

Credential profiles are separate. Remove one explicitly through the OS-backed
credential command before deleting local profile metadata:

```bash
fpt auth logout --profile example-profile
```

Uninstall never scans for or deletes unrelated Python environments, credential
stores, Docker volumes, or operator-managed binaries.

## Troubleshooting

### Exit 10: binary missing or checksum failed

- If `provenance` is `explicit_override`, confirm the configured file exists
  and is executable, or unset `DCC_MCP_FPT_CLI_PATH`.
- For `pinned_cache`, run `verify` to perform a fixed-version, checksum-verified
  repair. If the cache remains invalid, remove only the reported version
  directory and retry.
- A checksum mismatch is not a reason to disable validation or fetch "latest".

### Exit 10: version floor failed

Upgrade the wheel/Core environment. For an operator-managed `fpt`, install a
compatible release and rerun `doctor`. The report includes detected and minimum
versions without including local secrets.

### Exit 10: configuration or permission failed

These are the dominant local failure modes and always fail closed without
printing secrets:

- Confirm `SHOTGRID_URL` and every variable required by the selected auth mode;
  check the `configuration` presence booleans and follow the `configure_shotgrid`
  `file_edit` next step.
- Set `SHOTGRID_PERMISSION_LEVEL` to `read`, `write`, or `admin`; begin with
  `read`. If unset, the server defaults to `admin`; to block mutations regardless
  of level, also set `SHOTGRID_READ_ONLY=true`. A permission hint may reduce this
  ceiling but cannot elevate it.

### Exit 40: authentication or connectivity failed

- Refresh a profile with `fpt auth login --profile <name>` and complete any
  browser/PAT step as the human operator.
- Confirm DNS, TLS, proxy/firewall policy, and endpoint reachability.
- Confirm the FPT account is active and has permission for the target project.
- Run `fpt auth test --output json` locally. Do not paste its raw output into a
  public issue if it contains endpoint, identity, or credential details.

No live service verification is performed in CI because credentials and an FPT
tenant are not available there. CI uses deterministic process-boundary fakes to
prove schema, exit codes, checksum/cache integrity, and secret redaction.

## Catalog handoff

`install.md` is the canonical runbook and declares
`<!-- install-sop-version: 1 -->` in its header. The Core catalog
(`dcc-mcp/dcc-mcp-core`, `dcc-mcp-catalog.yml`) currently pins the `0.1.9`
entry's `instructions_url` to the raw `install.md` at commit
`39174590c788234cba21bd982a71d11f42955444`, which does **not** declare
Install SOP v1:

```text
https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-fpt/39174590c788234cba21bd982a71d11f42955444/install.md
```

Updating that catalog entry to a release commit containing this runbook is owned
by the Core repository and is not claimed by this adapter change.
