# International support

This section focuses mostly on Windows as the most popular operating system. OSX and Linux support will be added later when there are more users.

## General installation instructions

- Install your country specific eID driver software.
- Install Chrome Token Signing Software for giving eSignatures in Google Chrome.
- Restart Chrome
- Try testing at https://open-eid.github.io/hwcrypto.js/sign.html

## Lithuania

- Install CryptoTech Software (can be found at http://www.nsc.vrm.lt/downloads.htm)
- Install Chrome Token Signing Software
- Restart Chrome
- Insert smart card to the reader
- Try signing. Everything should work out of the box.
    - You can test at https://open-eid.github.io/hwcrypto.js/sign.html

**If signing fails, then make sure your certificates have been loaded to the Windows Certificate Store**
- If you try signing and it fails with the error: no_certificates
- Open Windows Certificate Store (certmgr.msc)
- See if your certificates have been loaded under the Personal certificates section
- If your certificates are not loaded then restart CryptoCard Monitor
- You should see the following message: "A new smart card has been detected. Certificates from the card have been registered to Windows Certificate Store"

## Latvia

- Install Latvian eID middleware (https://www.eparaksts.lv/en/eid-card/downloads/eid-card-middleware)
- Install Chrome Token Signing Software
- Restart Chrome
- Configure Chrome Token Signing extension to use Latvian PKCS#11 driver
    - Open Chrome extensions page at chrome://extensions/
    - Open Token Signing options page
    - Tick "Force Pkcs11 backend on Windows"
    - Find Latvian PKCS#11 driver file OTLvP11.dll (most likely here C:\Windows\SysWOW64\OTLvP11.dll)
    - Copy the full path of the driver file to the extension's input field "PKCS#11 module path on windows" (for example: C:\Windows\SysWOW64\OTLvP11.dll)
- Try signing. Everything should work
    - You can test at https://open-eid.github.io/hwcrypto.js/sign.html

## Finland

- Install Finnish eID Card Reader Software (https://eevertti.vrk.fi/Default.aspx?id=307)
- Install Chrome Token Signing Software
- Restart Chrome
- Try signing. Everything should work
    - You can test at https://open-eid.github.io/hwcrypto.js/sign.html
