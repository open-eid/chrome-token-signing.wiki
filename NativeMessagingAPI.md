For [extension-host](https://developer.chrome.com/extensions/nativeMessaging#native-messaging-host-protocol) interface. Internal to chrome-token-signing. See [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki) for web developer interface. Are all JSON.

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
- MUST answer to technically correct JSON with technically correct JSON
- MUST maintain certificate selection binding 
- MUST contain `nonce` (echoed in response)
- MUST NOT contain compatibility-glue better solved with [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki/hwcrypto.js) (`cert` duplicated as `certificateAsHex` etc)
- MUST use `origin` for https checks (there is no `protocol` field in JSON request)
- MUST contain GUI language `lang` as [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code
  - MUST support `et`, `en` and `ru`
- SHOULD contain `api` version (this specification, echoed in response)
- MUST show only the certificates in cert selection dialog that belong to the token that is inserted
- MUST only certificates in cert selection dialog that are valid 
- Response MAY include other fields, not specified here

Maybe not in this version
- MUST use `origin`in GUI and checked to start with https for `CERTIFICATE` and `SIGN`
- MUST support backend selection (for PKCS#11 vs CAPI on Windows)

Example

### CERTIFICATE
- Request: `{type: "CERT", lang: "en", origin: "https://example.com/sign.html", nonce: "XX..YY"}`
- Response success: `{"cert":"30..XX", returnCode: 0}`
- Response cancel: `{message: "Cancelled", returnCode: 1}`

### Error handling
- If the operation results in non-expected behavior, error is returned
- Error codes (string mnemonics) are listed at <https://github.com/open-eid/js-token-signing/wiki/hwcrypto.js#error-handling>
- Every reponse MUST have a `result`. `"ok"` is returned with successful responses and an error string otherwise.

## v0.2.0 messages
- SHOULD include localized GUI strings 
- Certificate selection filtering (key usage/EKU (non-repudiation, digital signature, ...), issuer, xxx)


# GUI requirements
- If there are no suitable certificates, a GUI window SHOULD NOT be opened and `"no_certificates"` status returned at once.

Later:
- If there is just a single suitable certificate, a "nice" window with information should be shown instead of the list.