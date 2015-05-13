# Signing with eID and Chrome
This extension gives authorized websites access to your eID smart card so that you could sign documents on the web.

## Features
- RSA 1024/2048
- SHA 1/224/256/384/512
- PKCS1 padding, RSASSA-PKCS1-v1_5 algorithm described in RFC 2437

### Limitations
- EstEID RSA 1024 first generation cards support only SHA1 and SHA2
- Lithuania first generation cards support only SHA1

## Extension
 - See [[NativeMessagingAPI]] for extension <-> host communication protocol
 - See [[Extension]] for extension development documentation

## Overview 
![Overview](http://i.imgur.com/69rrxeN.png)
- A website is *supposed to* (but not forced to) use the interface provided by the extension via [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki). 
- web-accessible interface of the extension is specified independently of native messaging interface
- native messaging interface is specified independently
- GUI and token interface is platform-dependant

## Requirements for native components
- GUI:
  - Linux/GTK+
  - Windows/MFC
  - OSX/Cocoa
- Backends:
  - PKCS#11 (OSX, Linux, Windows)
  - CNG (Windows) - Possible to use SHA224, only Minidriver's and CNG Key Storage Provider's
  - CAPI (Windows) - Most foreign drivers are CAPI modules and can also use Minidriver's
- Tested tokens:
  - Estonian, Finnish ID-cards
  - Latvian (works with pkcs11 only), Lithuanian ID-cards (Lithuanian old pre 2012 card with works with Gemalto Classic Client 4.4.06)
  - Belgian, Portuguese, Spanish ID-cards? See https://github.com/open-eid/js-token-signing/wiki#deliverable-3---sample-applications
  - Aladdin eToken with CAPI
- 32bit, 64bit support
- pinpad support
- MUST have user consent before sending any personal information to 3rd party sites
- SHOULD be able to adjust the behaviour of the backend via options page 
- HTTPS access enforced for sensitive data
- logging. PIN must not be logged.
- Support for iframes
- Technical (maintainability):
  - native component(s) buildable separately of extension
  - packaging separate from building (signing of extension)
- Technical (code quality)
  - coverity
  - compiler warnings
  - formatting
  - valgrind
