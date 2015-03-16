For [extension-host](https://developer.chrome.com/extensions/nativeMessaging#native-messaging-host-protocol) JSON interface. This is internal for chrome-token-signing. See [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki) for web developer interface.

See [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) for MUST/SHOULD/MAY etc

## v0.1.0 messages and native component
- The component:
  - MUST run in loop, because
    - MUST maintain certificate selection binding (only user-confirmed certificate can be used for signing)
    - MUST check for same `origin` in all messages after first technically valid `CERT` request containing `origin`
  - MUST use `origin` for checking that the [origin is secure](http://www.chromium.org/Home/chromium-security/prefer-secure-origins-for-powerful-new-features)
    - at least `https:` and `file:`
  - MUST show only the certificates in cert selection dialog that belong to the token(s) that is/are inserted and usable (private key exists)
  - MUST only show certificates in cert selection dialog that are valid (not expired)
  - MUST reject technically incorrect requests with technically correct JSON response indicating `result: 'invalid_argument'` together with API version and MUST quit the process. 
  - MUST support messages up to 8192 bytes and SHOULD reject messages above this size *on technical level*
  - MUST support GUI languages as [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code and MUST support at least `et`, `en` and `ru`
  - MUST default to `en` if language not set or not recognized
- The request:
  - MUST contain `type`
  - MUST contain `nonce`
  - MUST contain `origin`
  - MAY include other fields, not specified here
- The response:
  - MUST answer to technically correct JSON request with technically correct JSON response
  - MUST have a `result` field (See: error handling)
  - MUST contain `nonce` (value from request echoed in response) if request contains it
  - SHOULD contain `api` version (this specification, echoed in response)
  - MAY include other fields, not specified here
- The logic:
  - VERSION message MUST be always available without secure `origin` checks
  - Missing PKCS#11 module (or failure to C_Initialize) specified one MUST result in `"no_implementation"` error for operations that require PKCS#11 (`SIGN` and `CERT`)
  - Both PKCS#11 and GUI MUST be initialized on demand (`VERSION` command MUST succeed in headless mode and PKCS#11 module should not be listed before `CERT` command is received)

### `VERSION` message
- Request
 - MUST have `type` == `"VERSION"` (and `origin` and `nonce`)
- Response
 - MUST have `version` (string in x.y.z format)

### `CERT` message
- Request
 - MUST have `type` == `"CERT"` (and `origin` and `nonce`)
 - MUST have `lang`
- Response
 - MUST have `cert` (DER encoded certificate as hex string)

## `SIGN` message
- Request
 - MUST have `type` == `"SIGN"` (and `origin` and `nonce`)
 - MUST have `cert` (DER encoded certificate as hex string)
 - MUST have `hash` (plain SHA1/SHA-2 hash as hex string)
 - MUST have `lang`
- Response
 - MUST have `signature` (resulting signature as hex string)


### Error handling
- Every response MUST have a `result` field. `"ok"` is returned with successful responses and a relevant error code string otherwise.
- Error codes (string mnemonics) MUST be chosen from the ones listed at <https://github.com/open-eid/js-token-signing/wiki/hwcrypto.js#error-handling>
- Additional informational message SHOULD be included with `"message"` field if result is not `"ok"`


## GUI requirements/considerations
- The `origin` of the request MUST be made visible to the user in all GUI windows of the native host (rationale: the window is disconnected from the related browser window)
- If there are no suitable certificates (because there is no card or reader attached), a GUI window SHOULD NOT be opened and `"no_certificates"` status SHOULD be returned at once.
- If there is an "inserted card" (definition depends on backend implementation) but all certificates have expired (notAfter is in past), a GUI dialog with message "card/certificate is expired" MAY be shown and after clicking OK `"no_certificates"` MUST be returned
- Non-critical (SHOULD/MAY) informational dialog windows SHOULD be omitted if `"quiet": true` is in the request
- All responses MUST be sent to the application after the GUI has been closed (no informative "fire and forget" messages, single serialized interaction)
- Incorrect PIN shall result in a repeat PIN dialog until `"ok"`, `"pin_blocked"` or `"user_cancel"` ?
- Of the language is unknown, the component MUST default to 'en'

## Development and testing
Assumes the presence of Git and Python (Windows note: install both with "add executable to Path" option!)
- Windows (use "Visual Studio Command Prompt")
 - check out: `git checkout --recursive ...`
 - build: `nmake`
 - test: `nmake test`
- Linux/OSX (use normal terminal)
 - check out: `git checkout --recursive ...`
 - build: `make`
 - test: `make test`

# v0.2.0 TODO
- If there is just a single suitable certificate, a "nice" window with information should be used instead of the list.
- Requests SHOULD include localized GUI strings 
- Certificate selection filtering (key usage/EKU (non-repudiation, digital signature, ...), issuer, xxx)
- MUST support backend selection (for PKCS#11 vs CAPI on Windows)
- MUST support PKCS#11 on all platforms
