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
