<!--
Copyright 2026 Snowflake Inc.
SPDX-License-Identifier: Apache-2.0

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

# Changelog

## Unreleased

## 0.3.0

### Changed

- The SDK now depends on `undici` 6.29.2 instead of 6.29.1. The release fixes a crash in the HTTP/1.1
  client: a server that closed the connection while a response body was waiting on backpressure could
  end the process with an `AssertionError`, and this affected the SDK's `fetch` calls. It also fixes
  proxy handling in `EnvHttpProxyAgent`, which the SDK uses for its HTTP requests. The SDK passes no
  TLS or header options to it and rejects redirects, so the other fixes in the release don't change
  its behavior.

### Fixed

- **Breaking:** the options `fromPlatform()` returns, and `fromDefault()` when it reads the platform
  token, no longer include a `username` copied from `SNOWFLAKE_USER`, `SNOWFLAKE_USERNAME`, or
  `SNOWFLAKE_LOGIN_NAME`, so code that reads `username` from them gets `undefined`. The platform
  token already identifies the user, and the server rejects a login whose username differs from the
  token's user (error 390309). That happened in a Workspaces preview for a user whose Snowflake name
  differs from their login name, such as an SSO or SCIM user, and for every caller's-rights query in
  an app that set one of these variables itself. If you need the name, read the environment variable
  yourself or run `SELECT CURRENT_USER()`. Profiles read by `fromToml()` keep their `user`.

## 0.2.0

### Changed

- **Breaking:** `fromToml()`, and `fromDefault()` when it reads a profile, turn on the driver's
  token cache for profiles that log in with `EXTERNALBROWSER` or `OAUTH_AUTHORIZATION_CODE`
  (`clientStoreTemporaryCredential`), and its MFA token cache for `USERNAME_PASSWORD_MFA`
  (`clientRequestMFAToken`). Each owner operation opens a fresh session, so without the cache
  every query logged in again, opening a browser each time for SSO. Set
  `client_store_temporary_credential` or `client_request_mfa_token` to `false` in the profile to
  keep the old behavior.
- The SDK now depends on `snowflake-sdk` 3.4.1 instead of 3.4.0. That release changes how the
  driver handles a failed session token renewal: requests queued during the renewal fail instead
  of being sent, and reading a result on the disconnected connection reports the original error.

## 0.2.0-dev.1

Development release of the changes listed under 0.2.0.

## 0.1.0

First release. Before 1.0, a breaking change bumps the minor version, so `^0.1.0` never
installs one.

## 0.1.0-dev.1

Initial development version of the SDK.
