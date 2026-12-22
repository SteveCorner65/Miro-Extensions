# Miro Extensions

Independent extension repository for Yugen and compatible Mihon-style readers.

## Repository URL

`https://raw.githubusercontent.com/SteveCorner65/Miro-Extensions/main`

Add this base URL in Yugen's external extension repositories setting.

## Published extensions

| Extension | Language | Content classification | Status |
|---|---|---|---|
| Mangalek (مانجا ليك) | Arabic | SAFE | First source; build workflow is prepared |

Only extensions explicitly classified as SAFE in their upstream source metadata are eligible. The build checks this classification again and stops if it changes.

## One-time signing setup

The Mangalek APK is built with the Miro signing key. Android requires the same key for every future update, so keep a secure backup of the keystore.

On Android, use Termux and install an OpenJDK package that includes `keytool`:

```sh
pkg update
pkg search openjdk
pkg install openjdk-21
```

Then create the keystore:

```sh
keytool -genkeypair -v -storetype JKS -keystore miro-signing.jks -alias miro -keyalg RSA -keysize 4096 -validity 10000
```

Choose a strong password. When asked for the key password, press Enter to use the same password as the keystore password. Keep the `miro-signing.jks` file and password in a safe backup.

Encode the keystore:

```sh
base64 -w 0 miro-signing.jks
```

Copy the full output and add these four repository secrets in GitHub:
**Settings → Secrets and variables → Actions → New repository secret**

| Secret name | Value |
|---|---|
| `SIGNING_KEY` | Full base64 output |
| `ALIAS` | `miro` |
| `KEY_STORE_PASSWORD` | Keystore password |
| `KEY_PASSWORD` | Same password, if you used the Enter option |

Never commit the keystore or passwords, and never send them in chat.

## Build and publish

Open **Actions → Build Mangalek → Run workflow**. The workflow builds only the reviewed Mangalek module, verifies that the APK signature matches the Miro key, confirms the source is still marked SAFE, then publishes the APK and updates the Yugen catalog.

Mangalek source code is maintained by the Keiyoushi contributors and is used under the license in the upstream `keiyoushi/extensions-source` repository. Miro builds the source and does not claim authorship of the original extension.

Miro Extensions is an independent project and is not affiliated with Keiyoushi or the Mangalek website.
