# Installer files
The installation of the native component needs to place three components:
- Native host executable itself
- Manifest file that specifies which extensions can talk to the executable
- "Installation hint" that will initiate the extension installation from the web store

Important constants:
- Manifest file (and native messaging host) name: **`ee.ria.esteid.json`**
  - To be changed to: `token.signing.json`
- Extension ID: **`ckjefchnfjhjfedoccjbhjpbncimppeg`**

### Linux
- Executable: `/usr/bin/chrome-token-signing`

Google Chrome:
- Manifest location: `/etc/opt/chrome/native-messaging-hosts`
- Installation hint: `/opt/google/chrome/extensions/ckjefchnfjhjfedoccjbhjpbncimppeg.json`

Debian & Ubuntu Chromium:
- `/usr/share/chromium/extensions`
- `/etc/chromium/native-messaging-hosts`

### OS X:
- Executable: `/Library/Google/Chrome/NativeMessagingHosts/chrome-token-signing.app/Contents/MacOS/chrome-token-signing`
  - Inside a "user-visible" app
- Manifest location: `/Library/Google/Chrome/NativeMessagingHosts`
- Installation hint: `/Library/Application Support/Google/Chrome/External Extensions/ckjefchnfjhjfedoccjbhjpbncimppeg.json`

### Windows
- Executable: `C:\Program Files (x86)\Chrome Token Signing\host-windows.exe`
- Manifest hint: `HKLM\SOFTWARE\Google\Chrome\NativeMessagingHosts`
`HKLM\SOFTWARE\Wow6432Node\Google\Chrome\NativeMessagingHosts`
- Manifest location: `C:\Program Files (x86)\Chrome Token Signing`
- Installation hint: `HKLM\SOFTWARE\Google\Chrome\Extensions\ckjefchnfjhjfedoccjbhjpbncimppeg`
`HKLM\SOFTWARE\Wow6432Node\Google\Chrome\Extensions\ckjefchnfjhjfedoccjbhjpbncimppeg`

## Versioning
Also read:
- http://en.wikipedia.org/wiki/Software_versioning
  - http://en.wikipedia.org/wiki/Software_versioning#Date_of_release
  - http://en.wikipedia.org/wiki/Software_versioning#Degree_of_compatibility
  - http://en.wikipedia.org/wiki/Software_versioning#Change_significance

Mix of Ubuntu-style yearly releases and [Semantic Versioning](http://semver.org/).

For user-facing components (which can not be consumed by other programs):
- XX.YY.ZZ(.FFFFFF), where
  - XX MUST be a year number in century (like 15 for 2015)
  - YY SHOULD be month of anticipated release (like 3 for March) but MAY be arbitrary increasing number. Starts from 1, is NOT zero-padded.
  - ZZ MUST be a patch indicator. Starts from 0.
  - FFFF MAY be an optional build number. Source releases MUST set this number to 1 during build (if used) but all released binaries MUST have a CI build sequence greater than 1 here. 

If the software needs to include a version in its name, only XX.YY MUST be used. If the software is a patch release (ZZ > 0), XX.YY.ZZ MAY be used.

For system components and libraries:
- if the component has an interface specified by some external specification (PKCS#11, MiniDriver etc) the versioning MUST follow the convention described above, and every release must specify the set of supported upstream specification.
- if the component provides an API, semantic versioning MUST be followed.
