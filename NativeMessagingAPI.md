For [extension-host](https://developer.chrome.com/extensions/nativeMessaging#native-messaging-host-protocol) JSON interface. This is internal for chrome-token-signing. See [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki) for web developer interface.

## v0.0.0 messages
As currently implemented by released version of `chrome-token-signing`
### VERSION
- Request: `{type: "VERSION"}`
- Response: `{version: "x.x.x"}`

### CERTIFICATE
- Request: `{type: "CERT", lang: "eng", protocol: "https:"}`
- Response success: `{"CN":"PALJAK,MARTIN,38207162722","cert":"30..XX","certificateAsHex":"30..A0","id":"DD5ABFFE37FD6A7478DAEB20632F8E62","issuerCN":"ESTEID-SK 2011","keyUsage":"Non-Repudiation","type":"ESTEID","validFrom":"09.05.2013","validTo":"23.11.2017"}`
- Response cancel: `{message: "Cancelled", returnCode: 1}`

### SIGN
- Request: `{type: "SIGN", lang: "eng", hash: "0102030405060708090a0b0c0d0e0f01020304", protocol: "https:"}`
- Response success: `{signature: "00...XX"}`
- Response wrong cert ID: `{returnCode: 2, message: "Cert not found"}`
- Response cancel: `{message: "Signing was cancelled", returnCode: 1}`

## v0.1.0 messages and native component
(amending v0.0.0, as shall be released in next version of `chrome-token-signing`)
- MUST run in loop
- MUST answer to technically correct JSON request with technically correct JSON response
- VERSION message MUST be always available without further checks
- MUST maintain certificate selection binding (only user-confirmed certificate can be used for signing)
- Responses MUST contain `nonce` (value from request echoed in response)
- MUST NOT contain compatibility-glue better solved with [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki/hwcrypto.js) (`cert` duplicated as `certificateAsHex` etc)
- MUST use `origin` for checking that the [origin is secure](http://www.chromium.org/Home/chromium-security/prefer-secure-origins-for-powerful-new-features)
- MUST contain GUI language `lang` as [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code
  - MUST support `et`, `en` and `ru`
- MUST show only the certificates in cert selection dialog that belong to the token(s) that is/are inserted and usable
- MUST only certificates in cert selection dialog that are valid 
- SHOULD contain `api` version (this specification, echoed in response)
- Response MAY include other fields, not specified here

Maybe not in this version
- MUST support backend selection (for PKCS#11 vs CAPI on Windows)
- MUST support PKCS#11 on all platforms
 - Missing PKCS#11 module or failure to load specified one MUST result in `"no_implementation"` error for operations that require PKCS#11 (`SIGN` and `CERT`)

### VERSION
- Request
 - MUST have `type` == `"VERSION"`
- Response
 - MUST have `version` (string in x.y.z format)


### CERT
- Request
 - MUST have `type` == `"CERT"`
- Response
 - MUST have `cert` (DER encoded certificate as hex string)

## SIGN
- Request
 - MUST have `type` == `"SIGN"`
 - MUST have `cert` (DER encoded certificate as hex string)
 - MUST have `hash` (plain SHA1/SHA-2 hash as hex string)
- Response
 - MUST have `signature` (resulting signature as hex string)


### Error handling
- Every reponse MUST have a `result` field. `"ok"` is returned with successful responses and a relevant error code string otherwise.
- Error codes (string mnemonics) MUST be chosen from the ones listed at <https://github.com/open-eid/js-token-signing/wiki/hwcrypto.js#error-handling>
- Additional informational message MAY be included with `"message"` field if result is not `"ok"`

## v0.2.0 messages
- SHOULD include localized GUI strings 
- Certificate selection filtering (key usage/EKU (non-repudiation, digital signature, ...), issuer, xxx)


# GUI requirements
- If there are no suitable certificates (because there is no card or reader attached), a GUI window SHOULD NOT be opened and `"no_certificates"` status returned at once.
- If there is an "inserted card" (definition depends on backend implementation) but all certificates have expired (notAfter is in past), a GUI dialog with message "card/certificate is expired" should be shown and after clicking OK `"no_certificates"` should be returned
- All responses are sent to the application after the GUI has been closed (no informative "fire and forget" messages, single serialized interaction)
- Incorrect PIN shall result in a repeat PIN dialog until `"ok"`, `"pin_blocked"` or `"user_cancel"` ?

Later:
- If there is just a single suitable certificate, a "nice" window with information should be used instead of the list.

# Development and testing
Assumes the presence of Git and Python (Windows note: install both with "add executable to Path" option!)
- Windows (use "Visual Studio Command Prompt")
 - check out: `git checkout --recursive ...`
 - build: `nmake`
 - test: `nmake test`
- Linux/OSX (use normal terminal)
 - check out: `git checkout --recursive ...`
 - build: `make`
 - test: `make test`