- Windows:
 - bug: kui pin läheb lukku, tagastatakse "technical error", ei anta kasutajale teadet - ticket olemas IB-3836
 - bug/ux PIN dialoog jääb ette kui PIN on lukustunud (Edasi võib piiramatult PIN-i sisestada, kuigi PIN juba blokeerunud). Ainus viis seda eest ära saada on cancel. - ei suuda korrata autentimise kasutusloos
 - bug/ux kui sisestatud vale pin on vähem kui 3 märki siis näitab et katseid on 3 jäänud (ka pärast kaardi blokeerumist) - ticket IB-3837
 - bug/ux: kui PIN juba on lukus, tuleb ikkagi PIN sisestuse aken ette. Ainus viis seda eest ära saada on cancel - teadaolevalt ei saa seda osa mõjutada, vana ticket IB-2069
 - bug: OK 3821 PIN dialoog kargab ette aga sureb kohe samas maha (vale parameeter pakun) ja tagastab "technical_error" - ei suuda korrata
 - wishlist: PIN dialoogi akna ikoon ? - teadaolevalt ei saa muuta Windowsi dialoogi
 - with CNG/CAPI interface language selection from https://github.com/open-eid/hwcrypto.js does not affect language on those interface PIN dialogs, instead is language what is defined in crypto service provider (IB-2532)
 - PKCS#11 language selection support in addition to English

Wishlist: (PKCS#11)
 - pin_blocked ei kuvata dialoogi (ux?)
 - gui (OSX): dialoogil võiks see vale PIN koht olemata olla ja pin sisestuse ning nuppude vahel vah olla
 (OSX UI-l sellist head lahendust pole, tuleb teha veel 2 PIN dialogi või kaaluda äkki midagi sellist
https://github.com/depth42/AutolayoutExtensions)

Extension:
- paigaldamise ja võimaliku eemaldamise eripärade teema dokumenteerida
- ikoonid ja pildid korda
- peale auto-installi ei avata Windowsil vähemalt koheselt "tervitusleht" (aga tuli järgmisel brauseri käivitusel)
- sertifikaadi kontroll extensionisse + sign() invalid_argument vale serdi korral.

General wishlist
- IFrames
- Manifest file (and native messaging host) name `ee.ria.esteid.json` to be changed to `token.signing.json`
- The `origin` of the request MUST be made visible to the user in all GUI windows of the native host (rationale: the window is disconnected from the related browser window)
- Non-critical (SHOULD/MAY) informational dialog windows SHOULD be omitted if `"quiet": true` is in the request
- If there is just a single suitable certificate, a "nice" window with information should be used instead of the list.
- Requests SHOULD include localized GUI strings 
- Certificate selection filtering (key usage/EKU (non-repudiation, digital signature, ...), issuer, xxx)