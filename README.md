# Keycloak TOTP API Extension

> **Fork notice**: This repository is a fork of the original [medihause/keycloak-totp-api](https://github.com/medihause/keycloak-totp-api) project. Updates made in 2026 and beyond are mostly produced with Claude-assisted code.

This Keycloak extension enables generating, registering, and verifying TOTP (Time-Based One-Time Password) credentials via API. It provides a set of endpoints to manage TOTP credentials for users programmatically.

## Features

- Generate TOTP secrets and QR codes
- Register TOTP credentials for users
- Verify TOTP codes

## Compatibility

**Supported: Keycloak 26.x only** (built and tested against `26.8.2`). Jars from `1.3.0` on are **not** ABI-compatible with Keycloak 26.2 and older (`BruteForceProtector`, `AuthResult` and `TotpUtils` signatures changed) and jars up to `1.2.0` break `/verify` on 26.8: swap the jar at the same time as the Keycloak image.

Older majors (≤ 25) are no longer supported — Jakarta / SPI changes between majors are intrusive enough that we don't maintain compatibility shims. If you need an older target, fork from a previous tag.

Requires **JDK 21+** at runtime, Gradle **9.1+** to build.

The targeted Keycloak SPI version lives in [`gradle.properties`](./gradle.properties) (`keycloakVersion`). It can be bumped to a later 26.x release with `./gradlew shadowJar -PkeycloakVersion=26.Y.Z`; the produced jar version stays `1.3.0-kc26`.

## Building the Project

This project uses Gradle for building. To build the project, follow these steps:

1. Clone this repository:
   ```
   git clone https://github.com/vdeville/keycloak-totp-api.git
   cd keycloak-totp-api
   ```
2. Build the project using the `shadowJar` task:
   ```
   ./gradlew shadowJar
   ```

This will create a JAR file in the `build/libs` directory.

## Installation

### Downloading the Extension

1. Go to the [Releases](https://github.com/vdeville/keycloak-totp-api/releases) page of this repository.
2. Download the JAR of the latest release (e.g., `keycloak-totp-api-1.3.0-kc26.jar`); it already bundles its only runtime dependency (Kotlin stdlib). Check the [compatibility](#compatibility) note first: the jar must match your Keycloak version.

### Installing the Extension

#### Standalone (without container)

1. Copy the downloaded JAR file to the `providers` folder in your Keycloak installation directory.
2. Run the following command to build Keycloak with the new extension:

   ```bash
   ${KEYCLOAK_HOME}/bin/kc.sh build
   ```

#### Docker

When using Docker, you need to make the extension available to the Keycloak container. You can do this by:

1. Mounting the JAR file into the container:
   
   Add this volume mount to your Docker run command or docker-compose file:
   ```
   -v /path/to/keycloak-totp-api-1.3.0-kc26.jar:/opt/keycloak/providers/keycloak-totp-api-1.3.0-kc26.jar
   ```

   OR

2. Copying the JAR file into a custom Docker image:
   
   If you're building a custom Keycloak image, add this line to your Dockerfile:
   ```
   COPY keycloak-totp-api-1.3.0-kc26.jar /opt/keycloak/providers/
   ```

After adding the extension, make sure to build the Keycloak image if you're using a custom Dockerfile.

### Expected boot warning

On startup Keycloak logs:

```
WARN  [org.key.services] (build-7) KC-SERVICES0047: totp-api
(id.medihause.keycloak.totp.api.TOTPApiRealmResourceProviderFactory) is
implementing the internal SPI realm-restapi-extension. This SPI is internal
and may change without notice
```

This is emitted for **every** custom `RealmResourceProviderFactory` — it is
the only public way to expose custom REST endpoints on a realm in Keycloak.
The SPI has been stable across the entire 26.x line; the warning is purely
informational and can be ignored.

## Local development

A `compose.yaml` is provided to run Keycloak with the freshly built `.jar` mounted as a provider, a seeded realm, and a JVM debug socket exposed.

### 1. Build the extension

```bash
./gradlew clean shadowJar
```

The compose file mounts the **whole `build/libs/` directory** into `/opt/keycloak/providers/` (read-only). Keycloak loads every `*.jar` it finds there, so always prefix with `clean` to avoid leaving stale versions alongside the fresh one. After rebuilding, `docker compose restart keycloak` reloads the extension.

The output filename embeds the version: `build/libs/keycloak-totp-api-<version>.jar` (e.g. `keycloak-totp-api-1.3.0-kc26.jar`). That is the file attached to GitHub releases by the CI.

### 2. Start Keycloak

```bash
docker compose up
```

What you get:

| Endpoint                  | URL                                              |
|---------------------------|--------------------------------------------------|
| Admin console             | http://localhost:8080 (`admin` / `admin`)        |
| Imported test realm       | `totp-test` (seeded from `dev/realm/`)           |
| JDWP debug socket         | `localhost:8787` (`suspend=n`)                   |

The seeded realm contains:

- realm role `manage-totp`
- service-account client `totp-api-admin` (`client_credentials`, secret `totp-api-admin-secret`) granted the `manage-totp` role
- a test user `alice` (password `alice`) with a stable UUID `11111111-1111-1111-1111-111111111111`

### 3. Attach a debugger to the running JVM

The container starts Keycloak with `-agentlib:jdwp=...,address=*:8787`, so any JDWP client can attach without restarting Keycloak.

- **IntelliJ IDEA**: `Run → Edit Configurations → + → Remote JVM Debug`, host `localhost`, port `8787`, module classpath = this project. Set breakpoints in the Kotlin sources under `src/main/kotlin/...` and hit one of the API endpoints to trigger them.
- **VS Code**: install the "Debugger for Java" extension and add a launch entry with `"type": "java", "request": "attach", "hostName": "localhost", "port": 8787`.

Because the .jar is rebuilt as `shadowJar`, source line numbers are preserved — breakpoints map directly back to the Kotlin files.

### 4. Exercise the API with Bruno

A [Bruno](https://www.usebruno.com/) collection lives under `dev/bruno/`. Open Bruno, "Open Collection", point it at `dev/bruno/`, then select the `Local` environment.

Recommended run order:

1. **01 - Get service account token** — performs `client_credentials` against `totp-test`, stashes `access_token` in the env.
2. **02 - Generate TOTP** — calls `/generate`, stashes `encoded_secret`. To turn that into a current 6-digit code you have three options:
   - scan the returned QR code (base64 in `qrCode`) with any Authenticator app,
   - paste `encoded_secret` into <https://totp.danhersam.com/> (handy for quick manual tests — no app install needed),
   - or run `oathtool --totp -b "$encoded_secret"` locally.
3. **03 - Register TOTP** — `initialCode` is computed automatically from `encoded_secret` by the collection pre-request script (`dev/bruno/collection.bru`); run within 5 minutes (TTL of the pending secret). The options of step 2 remain usable for manual tests.
4. **04 - Verify TOTP** — `code` is computed automatically too (code of the next 30 s window, since Keycloak rejects a code already consumed by step 3).
5. **05 - List user credentials** — hits Keycloak's Admin REST API (`/admin/realms/.../users/{id}/credentials`), stashes the OTP credential id into `otp_credential_id`.
6. **06 - Delete TOTP credential** — `DELETE` on the same endpoint using the stashed id. Requires `realm-management/manage-users`, already granted to `totp-api-admin` in the seeded realm.

## API Endpoints

### Generate TOTP Secret

Generates a new TOTP secret and QR code for a user.

- **Method**: GET
- **URL**: `{{BASE_URL}}/realms/{{REALM}}/totp-api/{{USER_ID}}/generate`
- **Response**:
  ```json
  {
    "encodedSecret": "OFIWESBQGBLFG432HB5G6TTLIVIEGU2O",
    "qrCode": "iVBO...."
  }
  ```
  The `qrCode` is a base64-encoded image.

### Register TOTP Credential

Registers a TOTP credential for a user. **The `encodedSecret` must match a secret previously issued by `/generate` for the same user within the last 5 minutes.** Arbitrary secrets are rejected to prevent an authorized caller from injecting a pre-known seed.

- **Method**: POST
- **URL**: `{{BASE_URL}}/realms/{{REALM}}/totp-api/{{USER_ID}}/register`
- **Request Body**:
  ```json
  {
    "deviceName": "DeviceOne",
    "encodedSecret": "OFIWESBQGBLFG432HB5G6TTLIVIEGU2O",
    "initialCode": "128356",
    "overwrite": true
  }
  ```
  Set `overwrite` to `true` to replace an existing TOTP credential.
  Constraints:
  - `deviceName`: 1–128 chars, `[\w.\- ]` only
  - `initialCode`: digits-only, length must match the realm OTP policy `digits` setting
- **Response**: `201 Created`
  ```json
  {
    "message": "TOTP credential registered"
  }
  ```
- **Errors**:
  - `400` invalid input or no matching pending secret (call `/generate` first)
  - `409` credential already exists and `overwrite=false`

### Verify TOTP Code

Verifies a TOTP code for a user. The endpoint is wired to Keycloak's `BruteForceProtector`: repeated failures will temporarily lock the target user (per realm policy).

- **Method**: POST
- **URL**: `{{BASE_URL}}/realms/{{REALM}}/totp-api/{{USER_ID}}/verify`
- **Request Body**:
  ```json
  {
    "deviceName": "DeviceOne",
    "code": "866359"
  }
  ```
- **Response**:
  ```json
  {
    "message": "TOTP code is valid"
  }
  ```
- **Errors**:
  - `401` invalid TOTP code
  - `404` no matching credential
  - `429` user temporarily locked by brute-force protection

### Deleting a TOTP credential

This extension does **not** expose a delete endpoint on purpose — Keycloak already ships one in the Admin REST API:

```http
GET    {{BASE_URL}}/admin/realms/{{REALM}}/users/{{USER_ID}}/credentials
DELETE {{BASE_URL}}/admin/realms/{{REALM}}/users/{{USER_ID}}/credentials/{{CREDENTIAL_ID}}
```

Use the first call to list credentials and pick the `id` of the OTP entry (filter on `type == "otp"`), then `DELETE` it. Since Keycloak 26.8 the Admin REST API also requires the `kc-admin-api` client scope on the calling client (default or requested with `scope=kc-admin-api`), otherwise it answers `401`. The caller needs the `manage-users` client role on the `realm-management` client (not `manage-totp`, which only governs this extension). In the seeded `totp-test` realm, `totp-api-admin` already gets `realm-management/manage-users` and `view-users` so requests 05/06 in the Bruno collection work out of the box — when wiring this against a real environment, grant those client roles explicitly to whichever service account needs to delete credentials.

## Authentication

All API requests must be authenticated. The requester must:

1. Be authenticated and provide a valid bearer token.
2. Be a service account.
3. Have the `manage-totp` realm role.

## Auditing

All operations emit Keycloak events (`UPDATE_TOTP` / `LOGIN` with `device` detail), surfacing through any configured event listener (jboss-logging, email, custom SPI).
