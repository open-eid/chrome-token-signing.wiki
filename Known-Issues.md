## Known Issues
- Windows:
 - bug/ux: PIN dialog is still shown after PIN has been blocked (You can still enter PIN even though your PIN is blocked). The only option is pressing cancel (IB-2069).
 - with CNG/CAPI interface language selection from https://github.com/open-eid/hwcrypto.js does not affect language on those interface PIN dialogs, instead is language what is defined in crypto service provider (IB-2532)

## Resolved issues
- Windows:
 - bug: if PIN gets blocked then "technical error" is returned instead of notifying the user (IB-3836)
 - bug/ux: If a short pin, less than 4 numbers long, is entered, then the dialog shows that you still have 3 tries left even after the card has been blocked (IB-3837)

## Wishlist
- Support for IFrames
- Manifest file (and native messaging host) name `ee.ria.esteid.json` to be changed to `token.signing.json`
- The `origin` of the request MUST be made visible to the user in all GUI windows of the native host (rationale: the window is disconnected from the related browser window)
- Non-critical (SHOULD/MAY) informational dialog windows SHOULD be omitted if `"quiet": true` is in the request
- If there is just a single suitable certificate, a "nice" window with information should be used instead of the list.
- Requests SHOULD include localized GUI strings 
- Certificate selection filtering (key usage/EKU (non-repudiation, digital signature, ...), issuer, xxx)
- PIN dialog window icon. As far as we know it's not possible to change the Windows CAPI/CNG dialog icon.
- Windows PKCS#11 language selection support in addition to English

- Wishlist for PKCS#11
 - pin_blocked ei kuvata dialoogi (ux?)
 - gui (OSX): dialoogil võiks see vale PIN koht olemata olla ja pin sisestuse ning nuppude vahel vah olla
 (OSX UI-l sellist head lahendust pole, tuleb teha veel 2 PIN dialogi või kaaluda äkki midagi sellist
https://github.com/depth42/AutolayoutExtensions)

- Wishlist for Extension
 - paigaldamise ja võimaliku eemaldamise eripärade teema dokumenteerida
 - ikoonid ja pildid korda
 - peale auto-installi ei avata Windowsil vähemalt koheselt "tervitusleht" (aga tuli järgmisel brauseri käivitusel)
 - sertifikaadi kontroll extensionisse + sign() invalid_argument vale serdi korral.