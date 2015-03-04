- Available for Chrome 40+
- Core functionality: [native messaging](https://developer.chrome.com/extensions/nativeMessaging)
 - Provided by the [non-persistent background page](https://developer.chrome.com/extensions/event_pages)
- Has a [content script](https://developer.chrome.com/extensions/content_scripts) for exposing support code to websites
- Has a [page action](https://developer.chrome.com/extensions/pageAction) when website makes use of the functionality
 - To allow disabling access to smart cards permanently for a site
- Has [options](https://developer.chrome.com/extensions/optionsV2) for advanced behaviour settings
 - Backend selection (PKCS#11/CAPI)
 - Exposing to websites

## Distribution
- Native components set up [automatic extension installation](https://developer.chrome.com/extensions/external_extensions) from the Chrome Web Store
- Distributed from [group account](https://support.google.com/chrome_webstore/answer/3052863)