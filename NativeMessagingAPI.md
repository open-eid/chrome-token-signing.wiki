Native Messaging API describes the [extension-host](https://developer.chrome.com/extensions/nativeMessaging#native-messaging-host-protocol) JSON interface that the Chrome extension uses to communicate with the native host. This is internal for chrome-token-signing native host. See [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki) for web developer interface.

See [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) for MUST/SHOULD/MAY etc

## API Interface
- The native component:
  - Runs in loop, because
    - it maintains certificate selection binding (only user-confirmed certificate can be used for signing)
    - it checks for the same `origin` in all the messages after the first technically valid `CERT` request containing `origin` was sent
  - Uses `origin` for checking that the [origin is secure](http://www.chromium.org/Home/chromium-security/prefer-secure-origins-for-powerful-new-features)
    - at least `https:` and `file:`
  - Rejects technically incorrect requests with technically correct JSON response indicating `result: 'invalid_argument'` together with API version and quits the process. 
  - Supports messages up to 8192 bytes and rejects messages above this size *on technical level*
  - Supports GUI languages (at least `et`, `en` and `ru`). Defaults to `en` if language not set or not recognized
  - Supports backend selection on signing process on Windows (PKCS#11 vs CAPI) with `forcePkcs11` and `pkcs11ModulePath` options.
- The request:
  - MUST contain `type`
  - MUST contain `nonce`
  - MUST contain `origin`
  - MAY include other fields, not specified here
- The response:
  - Has a `result` field (See: error handling)
  - Contains `nonce` (value from request echoed in response) if request contains it
  - Contains `api` version (this specification, echoed in response)
- The logic:
  - VERSION message is always available without secure `origin` checks
  - Missing PKCS#11 module (or failure to C_Initialize) specified one results in `"technical_error"` error for operations that require PKCS#11 (`SIGN` and `CERT`)
  - Both PKCS#11 and GUI are initialized on demand (`VERSION` command succeeds in headless mode and PKCS#11 module is not listed before `CERT` command is received)

### `VERSION` message
- Request
 - MUST have `type` == `"VERSION"` (and `origin` and `nonce`)
- Response
 - Has `version` (string in x.y.z format)

### `CERT` message
- Request
 - MUST have `type` == `"CERT"` (and `origin` and `nonce`)
 - MUST have `lang`
- Response
 - Has `cert` (DER encoded certificate as hex string)

## `SIGN` message
- Request
 - MUST have `type` == `"SIGN"` (and `origin` and `nonce`)
 - MUST have `cert` (DER encoded certificate as hex string)
 - MUST have `hash` (plain SHA1/SHA-2 hash as hex string)
 - MUST have `lang`
 - MAY have `"forcePkcs11":true` to use PKCS#11 on Windows
 - MAY have `pkcs11ModulePath` to specify PKCS#11 module path on Windows if `"forcePkcs11":true`. May be full path or module file name. Defaults to `opensc-pkcs11.dll`.
- Response
 - Has `signature` (resulting signature as hex string)


### Error handling
- Every response has a `result` field. `"ok"` is returned with successful responses and a relevant error code string otherwise.
- Additional informational message is included with the `"message"` field if the result is not `"ok"`


## GUI requirements/considerations
- If there are no suitable certificates (because there is no card or reader attached), a GUI window is not opened and `"no_certificates"` status is returned.
- If there is an "inserted card" (definition depends on backend implementation) but all certificates have expired (notAfter is in past) `"no_certificates"` is returned.
- All responses are sent back to the application after the GUI has been closed (no informative "fire and forget" messages, single serialized interaction)
- Incorrect PIN results in a repeat PIN dialog until correct pin is entered (`"ok"`), `"pin_blocked"` or `"user_cancel"` has happened.

## Development and testing
See [[DeveloperTips]]
