# Kinopub WebOS

A Kinopub client for LG Smart TVs with WebOS - using EnactJS, Moonstone

## Requirements

- LG Smart TV with WebOS v3+
- [WebOS CLI](https://webostv.developer.lge.com/sdk/installation/)

or

- Smart TV with Media Station X

## Installation

### Install the latest release with the webOS CLI

Connect the computer and TV to the same network. Open **Developer Mode** on the TV and sign in.
Enable **Dev Mode Status**. After the TV restarts, reopen the app and enable **Key Server**.
[LG setup guide](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app) · [Инструкция на русском](https://bit.ly/3uyLWkl)

Run these commands once in a terminal outside the project. Replace `<TV-IP>` with the TV's IP address.
Enter the passphrase from the TV when the CLI asks for it.

```bash
npm install -g @webos-tools/cli
ares-setup-device -a tv -i 'host=<TV-IP>' -i 'port=9922' -i 'username=prisoner'
ares-novacom -d tv -k
```

Download the standard `kinopub.webos_vX.Y.Z.ipk` from the [latest release](https://github.com/alexeyeryshev/kinopub.webos/releases/latest).
For each install or update, run these commands in the download folder. Replace `X.Y.Z` with the release version.

```bash
ares-install -d tv kinopub.webos_vX.Y.Z.ipk
ares-install -d tv -l | grep kinopub.webos
```

### Media Station X

[Следуйте этой инструкции](https://bit.ly/3s4YoYg) чтобы установить через Media Station X

## Development

```bash
yarn install
yarn start
```

`.nvmrc` pins Node 14 (`lts/fermium`). On newer Node the build fails with `ERR_OSSL_EVP_UNSUPPORTED`
(webpack 4 against OpenSSL 3) and, on Node 18+, with a `lib/mappings.wasm` error from the source-map
package. Either use the pinned version, or prefix the commands:

```bash
GENERATE_SOURCEMAP=false NODE_OPTIONS=--openssl-legacy-provider yarn build
```

### Installing on a TV

`yarn deploy` installs the app onto a TV over the network - the scripted equivalent of dropping an
`.ipk` onto webOS Dev Manager.

```bash
yarn build && yarn package && yarn deploy
```

Or install a published release without building anything:

```bash
yarn deploy --release
```

| Flag                  | Description                                                                                                          |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `--target <id>`       | Variant to install: `rakuten` (alias for `ui30`), `netflix`, `amazon`, `ivi`, `youtube`. Defaults to the main app id |
| `--release [tag]`     | Install a published release instead of a local build. Without a tag, the latest one                                  |
| `--repo <owner/name>` | Repository to take releases from. Defaults to the remote of the current branch                                       |
| `--device <name>`     | TV to install on. Defaults to the device marked as default                                                           |
| `--launch`            | Launch the app on the TV after installing                                                                            |

`--target rakuten` builds and installs under the `ui30` app id, which is Rakuten TV - installing over
it binds the app to the Rakuten button on the remote.

Without `--release`, the `.ipk` is chosen by the version in `package.json`, so run `yarn package`
again after bumping it.

Installing uses `@webos-tools/cli` (LG's TV CLI) rather than the `@webosose/ares-cli` that builds the
package. The OSE build expects a different permission layout and fails on a retail TV with
`rm: can't remove '/media/developer/temp': Permission denied`. Both packages install identically
named `ares-*` binaries, so the script calls the TV CLI by full path.

Use the [webOS CLI instructions](#install-the-latest-release-with-the-webos-cli) to register the TV.
Pass `--device tv` to `yarn deploy` to select it.

## Screenshots

Checkout [screenshots here](./SCREENSHOTS.md)
