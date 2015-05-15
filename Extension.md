- Available for Chrome 40+
  - As specified in the [extension manifest](https://developer.chrome.com/extensions/manifest)
- Core functionality:
  - [Native messaging](https://developer.chrome.com/extensions/nativeMessaging) to [[NativeMessagingAPI]]-compatible executables
    - ~~Provided by the [non-persistent background page](https://developer.chrome.com/extensions/event_pages)~~
    - Due to technical reasons uses the [long-running background page](https://developer.chrome.com/extensions/background_pages)
  - Exposing a [hwcrypto.js](https://github.com/open-eid/js-token-signing/wiki/hwcrypto.js)-ish interface to websites
    - Implemented by [content script](https://developer.chrome.com/extensions/content_scripts) that makes  support code available to websites
 
In progress:

- Has a [page action](https://developer.chrome.com/extensions/pageAction) when website makes use of the functionality
 - To allow disabling access to smart cards permanently for a site
- Has [options](https://developer.chrome.com/extensions/optionsV2) for advanced behaviour settings
 - Backend selection (PKCS#11, with module path or CAPI)
 - Exposing to websites

## Distribution
- Distributed via [Chrome Web Store](https://chrome.google.com/webstore/category/extensions) from [group account](https://support.google.com/chrome_webstore/answer/3052863)
- Native component installers set up [automatic extension installation](https://developer.chrome.com/extensions/external_extensions) from the store by installing either a JSON file or by changing the registry and allow access only from this extension by installing the [native messaging host manifest](https://developer.chrome.com/extensions/nativeMessaging#native-messaging-host-location).
- Corporate settings might also consider force-installing the extension with policy. See <http://dev.chromium.org/administrators/policy-list-3#ExtensionInstallForcelist>
- Installing extension checks for the presence of native host component and directs user to installation page if missing.

## Security considerations
- Generic [`postMessage()` security](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage#Security_concerns)

## Development
See [[DeveloperTips]]

## API
The extension API is very similar to the [hwcrypto.js API](https://github.com/open-eid/hwcrypto.js/wiki/ModernAPI). See the details over there. See also the [Native Messaging API](NativeMessagingAPI) for more detailed description.

#### VERSION message
- `getVersion()`
- Returns "_extension version_/_native host version_": 
 - Example: `"0.0.20/1.0.0.0"` where 
  - `0.0.20` is  the extension version
  - `1.0.0.0` is the native host version

#### CERT message
- `getCertificate(options)` with parameters
 - `options.lang` language
- Returns a JSON object with `hex` parameter containing the certificate
 - Example: `{"hex": "308204FD308203E5...CDF738"}`

#### SIGN message
- `sign(cert, hash, options)` with parameters:
 - `cert.hex` Certificate in HEX
 - `hash.hex` Hash in HEX
 - `hash.type` Hash type
 - `options.lang` language 
- Returns a JSON object with `hex` parameter containing the signature
 - Example: `{"hex": "562112EB88E9513...E497313A8546"}`