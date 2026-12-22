# Miro Extensions

Independent extension repository for Yugen and compatible Mihon-style readers.

## Repository URL

`https://raw.githubusercontent.com/SteveCorner65/Miro-Extensions/main`

Add this base URL in Yugen's external extension repositories setting.

## Published extensions

| Extension | Language | Content classification | Status |
|---|---|---|---|
| Mangalek (مانجا ليك) | Arabic | SAFE | First source; built and published through GitHub Actions |

Only extensions explicitly classified as SAFE in their upstream source metadata are eligible for this repository. Classification is checked again during every build; a changed or missing SAFE classification stops publication.

## Build and signing

Mangalek is built from the reviewed Keiyoushi source revision pinned in `.github/workflows/build-mangalek.yml`. The APK is signed with the Miro keystore, and the catalog publishes the matching signing fingerprint.

The workflow requires these GitHub Actions repository secrets:

- `SIGNING_KEY`: base64-encoded JKS keystore
- `ALIAS`: key alias
- `KEY_STORE_PASSWORD`: keystore password
- `KEY_PASSWORD`: private-key password

Never commit the keystore or its passwords. Keep a secure backup of the keystore: every future update must use the same key or Android will reject it as an update.

## Licensing and attribution

Mangalek source code is maintained by the Keiyoushi contributors and is used under the license in the upstream `keiyoushi/extensions-source` repository. This repository builds the source; it does not claim authorship of the original extension.

Miro Extensions is an independent project and is not affiliated with Keiyoushi or the Mangalek website.
