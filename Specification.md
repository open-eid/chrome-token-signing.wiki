## Specification of native components
- GUI
  - Linux/Qt
  - Windows/MFC
  - OSX/Cocoa
- Backends
  - PKCS#11 (OSX, Linux, Windows)
  - CNG (Windows) - Possible to use SHA224, only Minidriver's and CNG Key Storage Provider's
  - CAPI (Windows) - Most foreign drivers are CAPI modules and can also use Minidriver's
- 32bit, 64bit support
- pinpad support
- No personal information is sent to 3rd party sites without user consent
- Always shows user the certificate selection before sending a certificate to a 3rd party web site
- Has an extension options page to adjust the behaviour of the backend
- HTTPS access is enforced for sensitive data
- Logging (see [[Developer tips|DeveloperTips]]). PIN codes are never logged.
- Technical
  - PKCS1 padding is added by Hardware Token
  - DigestMethod OID is added by Hardware Driver (Some cases maybe by Token)
  - Windows CAPI drivers produce little endian signatures, they are converted to big endian "reverse"
- Technical (maintainability)
  - Supported by Coverity builds
  - native components are built separately from the extension
  - packaging is separate from building (signing of extension)

### Specification of the native API

- The component:
  - Runs in loop, because
    - it maintains certificate selection binding (only user-confirmed certificate can be used for signing)
    - it checks for the same `origin` in all the messages after the first technically valid `CERT` request containing `origin` was sent
  - Uses `origin` for checking that the [origin is secure](http://www.chromium.org/Home/chromium-security/prefer-secure-origins-for-powerful-new-features)
    - at least `https:` and `file:`
  - Shows only the certificates in cert selection dialog that belong to the token(s) that is/are inserted and usable (private key exists)
  - Shows only the certificates in the cert selection dialog that are valid (not expired)
  - Rejects technically incorrect requests with technically correct JSON response indicating `result: 'invalid_argument'` together with API version and quits the process. 
  - Supports messages up to 8192 bytes and rejects messages above this size *on technical level*
  - Supports GUI languages as [ISO 639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code and supports at least `et`, `en` and `ru`. This is available only on OSX and Linux as Windows uses CAPI/CNG with language selected by the operating system.
  - Defaults to `en` if language not set or not recognized