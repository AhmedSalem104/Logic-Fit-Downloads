# Logic Fit Downloads

Official distribution repository for approved Logic Fit Windows installers and signed update packages. Application source code is maintained separately in private repositories.

- [Release files](https://github.com/AhmedSalem104/Logic-Fit-Downloads/releases)
- [Administration and delivery](https://logicfit-licensing-staging-git-s-decff6-ahmedsalem104s-projects.vercel.app/downloads)

## Current availability

Only explicitly labelled Beta / TEST packages are currently approved for isolated testing. No production-signed commercial installer is available yet. The current controlled Staging pilot harness requires its isolated test launch environment; it is not an ordinary customer installation.

The current isolated test release is [1.0.81+20261217](https://github.com/AhmedSalem104/Logic-Fit-Downloads/releases/tag/1.0.81%2B20261217). Its [TEST installer EXE](https://github.com/AhmedSalem104/Logic-Fit-Downloads/releases/download/1.0.81%2B20261217/LogicFit-Test-Setup-1.0.81-x64.exe) is separate from the signed update package. It must not be delivered as an ordinary commercial customer installer.

The [fixed latest Stable installer endpoint](https://logicfit-licensing-staging-git-s-decff6-ahmedsalem104s-projects.vercel.app/api/v1/downloads/installer/latest) selects only an approved, available Stable release. Until one exists it deliberately returns 404; it never substitutes Beta. Portal emergency suspension controls official download and update-feed routes, but cannot revoke already-downloaded files or raw GitHub/CDN links.

Installer EXE files and signed `.logicfit-update` packages are separate assets. Downloading public assets does not require a GitHub account. Check the published SHA-256 sidecar and use the application's existing signature verifier before accepting an update. A checksum alone does not authenticate the publisher.

Do not install test packages over a working customer installation. Production publication remains subject to the existing signing, licensing, backup and acceptance gates. Never upload customer data, credentials, private signing keys, source archives or private test reports here.

Support: Logic Fit · WhatsApp 01015819700
