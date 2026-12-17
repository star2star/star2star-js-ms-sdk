# Micro Service SDK

## Requirements

- Node.js 18 or later. The package is published as CommonJS (`lib/`), so it can be loaded with either `require` or `import`.

## Installation

```bash
npm install star2star-js-ms-sdk --save
```

## Usage

```javascript
import s2sMS from "star2star-js-ms-sdk";

//To receive your CPAAS_OAUTH_TOKEN, username and password, please register here:
// https://star2star-communications.cloud.tyk.io/portal/register/

// These are the endpoint for development
s2sMS.setMsHost("https://cpaas.star2starglobal.net");
s2sMS.setMSVersion("v1");
s2sMS.setMsAuthHost("https://auth.star2starglobal.net");

s2sMS.Oauth.getAccessToken(
  creds.CPAAS_OAUTH_TOKEN,
  email,
  password
).then(data => {
    //ok got data do something cool here
  })
  .catch(error => {
    // houston we have an issue
  });
```

### Path parameters

Pass IDs and other path values (user UUIDs, account UUIDs, phone numbers, names, etc.) as raw strings. The SDK URL-encodes every value it places in a request URL, so values that are already encoded will be encoded twice.

```javascript
// correct
s2sMS.Providers.getProviderUserProfiles(accessToken, userUUID);

// incorrect - the SDK encodes for you
s2sMS.Providers.getProviderUserProfiles(accessToken, encodeURIComponent(userUUID));
```

## Logging

You can specify the log level and pretty print using environment variables. This works for node and browsers.
This needs to be specified prior to using the logger service since these are set when first instantiated.

```javascript
s2sMS.Util.getGlobalThis().MS_LOGLEVEL = "info" // emerg, alert, crit, error, warning, notice, info (default), debug
s2sMS.Util.getGlobalThis().MS_LOGPRETTY = true // defaults to false
```

Debug mode adds a `debug` header to every microservice request and logs each request at `alert` level, so it is printed regardless of `MS_LOGLEVEL`:

```javascript
s2sMS.Util.setMsDebug(true);
```

Request logs never include credentials. The `Authorization`, `Cookie` and `X-Api-Key` header values are replaced with `[REDACTED]`. Use `s2sMS.Util.redactHeaders(headers)` if you need to log request headers in your own code.

## Development

```bash
npm install
npm test        # unit and integration tests against the built-in mock microservices
npm run build   # compiles src/ to lib/ and regenerates the documentation pages
```

`npm run test:live` runs the tests against real microservices using the `appDev` environment in `.env-cmdrc`. That file holds credentials, so it is excluded from git and from the published package; never commit it.

## Methods

[Please click here for our documentation pages.](https://star2star.github.io/star2star-js-ms-sdk/ "Star2Star Micro Service SDK Documentation")

## Changelog

### 4.18.4

**Breaking for callers that relied on default scopes:**

- `Oauth.getAccessToken` and `Oauth.getClientToken` no longer send `scope=default` when you omit the `scope` argument. No scope is sent, and the oauth service applies its own default. Pass a scope explicitly if you need one.
- `Oauth.scopeClientApp` no longer defaults to `["default"]`. The `scope` argument is required and must be a non-empty array of scope names; otherwise it throws a 400 error without sending a request.

Other changes:

- Security: every value interpolated into a request URL is now URL-encoded, so caller-supplied IDs cannot change which endpoint a request reaches. See [Path parameters](#path-parameters).
- Security: bearer and basic tokens are no longer written to logs or included in polling timeout errors. Added `Util.redactHeaders`.
- Security: removed console output that printed request options, email contents and user UUIDs.
- `Util.findAndReplaceString` now matches `oldValue` literally instead of treating it as a regular expression.
- Dependencies: `core-js-pure` 3.51.0, `form-data` 4.0.7, `uuid` 11.1.1, Babel 8.1.x, `rimraf` 6.1.5. `uuid` remains on 11.x because later versions are ESM-only. Resolved the `cross-spawn`, `semver`, `serialize-javascript` and `uuid` audit advisories; the published package has no known vulnerabilities.
