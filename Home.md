# NativeMessagingAPI
For [extension-host](https://developer.chrome.com/extensions/nativeMessaging#native-messaging-host-protocol) interface. Internal to chrome-token-signing. See [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki) for web developer interface. Are all JSON.

## v0.0.0 messages
### VERSION
- Request: `{type: "VERSION"}`
- Response: `{version: "x.x.x"}`

### CERTIFICATE
- Request: `{type: "CERT", lang: "eng", protocol: "https:"}`
- Response: `{"CN":"PALJAK,MARTIN,38207162722","cert":"30..XX","certificateAsHex":"30..A0","id":"DD5ABFFE37FD6A7478DAEB20632F8E62","issuerCN":"ESTEID-SK 2011","keyUsage":"Non-Repudiation","type":"ESTEID","validFrom":"09.05.2013","validTo":"23.11.2017"}`

### SIGN
- Request: `{type: "SIGN", lang: "eng", hash: "0102030405060708090a0b0c0d0e0f01020304", protocol: "https:"}`
- Response: ` {"signature":"00...XX"}`

### Reject response
- `{message: "Signing was cancelled", returnCode: 1}`

## v0.1.0 messages
- MUST NOT contain compatibility-glue better solved with [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki/hwcrypto.js) (`cert` duplicated as `certificateAsHex` etc) 
- MUST contain `api` version (this specification, echoed in response)
- MUST contain `nonce` (echoed in response)
- MUST contain `origin` (used in GUI and checked to start with https for `CERTIFICATE` and `SIGN`)
- MUST contain GUI language `lang` as [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code

## v0.2.0 messages
- Backend selection (for PKCS#11 on Windows)
- GUI strings

----

## Requirements
- Drivers:
	- esteid-pkcs11 in Mac
	- CNG/minidriver in Win 
	- CAPI support (Windows)?
	- opensc-pkcs11 in Linux
- Supported tokens:
	- Estonian, Finnish ID-cards
	- Latvian, Lithuanian ID-cards
	- Belgian, Portuguese, Spanish ID-cards? See https://github.com/open-eid/js-token-signing/wiki#deliverable-3---sample-applications
- Compatibility with [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki)
- Co-existence with NPAPI plugin: in case of hwcrypto.js, the NM extension must be loaded. In case of old synchronous idCard.js, NPAPI plug-in must be loaded in browser.  -> define new MIME type?
- 32bit, 64bit support
- HTTPS access for sensitive data
- logging. PIN must not be logged.
- minimize dependencies from other external components (e.g. tokensigning.js, old idCard.js, anything else?)
- coverity analysis to detect memory leaks etc. 
- Support for iframes

#### TBS
- Exception handling - error messages, translations etc
- Distribution - analyze Chrome store possibilities
- Support for Aladdin eToken? 
- Show only the certificates in cert selection dialog that belong to the token that is inserted?
- Special edition for enterprise users without https check?
- Show only certificates in cert selection dialog that are valid (according to user's computer time)?
- Possibility to enable NPAPI with extension?