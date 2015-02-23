# Chrome Native Messaging Extension
## Extension
 - see [[NativeMessagingAPI]] for extension<->host communication protocol

## Requirements for native components
- GUI:
  - Linux/GTK+
  - Windows/XXX
  - OSX/XXX
- Backends:
  - PKCS#11 (OSX, Linux, Windows)
  - CNG/minidriver (Windows)
  - CAPI support (Windows)?
- Tested tokens:
  - Estonian, Finnish ID-cards
  - Latvian, Lithuanian ID-cards
  - Belgian, Portuguese, Spanish ID-cards? See https://github.com/open-eid/js-token-signing/wiki#deliverable-3---sample-applications
  - Support for Aladdin eToken (PKCS#11/CNG?)? - YES
- 32bit, 64bit support
- HTTPS access for sensitive data
- logging. PIN must not be logged.
- coverity analysis to detect memory leaks etc. 
- Support for iframes


#### TBS
- Exception handling - error messages, translations etc
- Show only the certificates in cert selection dialog that belong to the token that is inserted?
- Show only certificates in cert selection dialog that are valid (according to user's computer time)?

## N/A
- Compatibility with [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki) (Not a directional dependency, interface must be separated)
- Special edition for enterprise users without https check (option)
- Possibility to enable NPAPI with extension? (no)
- Distribution: Chrome store
- minimize dependencies from other external components (e.g. tokensigning.js, old idCard.js, anything else?) (standard design constraint)