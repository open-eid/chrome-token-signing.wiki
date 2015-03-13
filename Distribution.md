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
- Manifest location: `/etc/opt/chrome/native-messaging-hosts`
- Installation hint: `/opt/google/chrome/extensions/ckjefchnfjhjfedoccjbhjpbncimppeg.json`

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