# Chrome Native Messaging Extension
## Extension
 - see [[NativeMessagingAPI]] for extension<->host communication protocol
 - MUST have user consent before sending any personal information to 3rd party sites
 - SHOULD be able to adjust the behaviour of the backend via options page 

## Overview 
![Overview](http://i.imgur.com/V1IwP64.png)
- A website is *supposed to* (but not forced to) use the interface provided by the extension via [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki). 
- web-accessible interface of the extension is specified independently of native messaging interface
- native messaging interface is specified independently
- GUI and token interface is platform-dependant

## Requirements for native components
- GUI:
  - Linux/GTK+
  - Windows/XXX (CryptUIDlgSelectCertificateW?)
  - OSX/Cocoa
- Backends:
  - PKCS#11 (OSX, Linux, Windows)
  - CNG (Windows) - Possible to use SHA224, only Minidriver's and CNG Key Storage Provider's
  - CAPI (Windows) - Most foreign drivers are CAPI modules and can also use Minidriver's
- Tested tokens:
  - Estonian, Finnish ID-cards
  - Latvian, Lithuanian ID-cards
  - Belgian, Portuguese, Spanish ID-cards? See https://github.com/open-eid/js-token-signing/wiki#deliverable-3---sample-applications
  - Aladdin eToken (PKCS#11/CNG?)?
- 32bit, 64bit support
- pinpad support
- HTTPS access enforced for sensitive data
- logging. PIN must not be logged.
- Support for iframes
- Technical:
  - native component(s) buildable separately of extension
  - coverity analysis enabled
  - self-contained build
  - packaging separate from building (signing of extension)



#### TBS
- Show only the certificates in cert selection dialog that belong to the token that is inserted? - YES
- Show only certificates in cert selection dialog that are valid (according to user's computer time)? - YES

## N/A
- Compatibility with [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki) (Not a directional dependency, interface must be separated)
- Special edition for enterprise users without https check (if anything an option to disable)
- Possibility to enable NPAPI with extension? (no)
- Distribution: Chrome store + manual download
- minimize dependencies from other external components (e.g. tokensigning.js, old idCard.js, anything else?) (standard design constraint)