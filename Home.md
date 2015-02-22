# NativeMessagingAPI
For [extension-host](https://developer.chrome.com/extensions/nativeMessaging#native-messaging-host-protocol) interface

## Messages
Are all JSON. MUST contain a `session` identifier
### VERSION
### CERTIFICATE
### SIGN


----

## Requirements
- Drivers:
	- esteid-pkcs11 in Mac
	- CNG/minidriver in Win 
	- CAPI support (Windows)?
	- opensc-pkcs11 in Linux
- Compatibility with tokensigning.js
- Co-existence with NPAPI plugin: in case of tokensigning.js, the NM extension must be loaded. In case of old synchronous idCard.js, NPAPI plug-in must be loaded in browser.  -> define new MIME type?
- Support for iframes
- 32bit, 64bit support
- HTTPS access for sensitive data
- logging. PIN must not be logged.
- exception handling (TBS) - error messages etc
- minimize dependencies from other external components (e.g. tokensigning.js, old idCard.js, anything else?)
- coverity analysis to detect memory leaks etc. 

