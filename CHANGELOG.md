# Changelog

## [0.4.2](https://github.com/microtak/microtak-admin-cli/compare/v0.4.1...v0.4.2) (2026-12-21)


### Bug Fixes

* **deps:** bump crates flagged by OSV-Scanner ([1c5f60d](https://github.com/microtak/microtak-admin-cli/commit/1c5f60d2345b45fbef6cf8ad94952ccc06078b53))

## [0.4.1](https://github.com/microtak/microtak-admin-cli/compare/v0.4.0...v0.4.1) (2026-11-03)


### Bug Fixes

* **deps:** bump tokio, rustls-webpki, webpki-roots and ctutils ([#12](https://github.com/microtak/microtak-admin-cli/issues/12)) ([b0d0cc0](https://github.com/microtak/microtak-admin-cli/commit/b0d0cc029d5d86bbbe9d8c03f376203a36da8a83))
* **enroll:** write the private key owner-only ([3ab0ba5](https://github.com/microtak/microtak-admin-cli/commit/3ab0ba561383281f7b9045006f25ae79669cf474))
* **nix:** make the flake build on its own ([#11](https://github.com/microtak/microtak-admin-cli/issues/11)) ([17b4ca1](https://github.com/microtak/microtak-admin-cli/commit/17b4ca1e4c1e6e21a5f093210360e765f4b232b1))


### Documentation

* code coverage in the README ([5fc0941](https://github.com/microtak/microtak-admin-cli/commit/5fc09410e008537be5e6c06e43842ce386c012e9))
* e2e test setup and current coverage ([af22928](https://github.com/microtak/microtak-admin-cli/commit/af2292862b66ea71513b729168c002fe5c09c6b9))
* enroll writes the key owner-only ([fdec130](https://github.com/microtak/microtak-admin-cli/commit/fdec130a4f014b21827dc6b23aceddfb8392c005))
* when mission roles can be set ([c27e6a3](https://github.com/microtak/microtak-admin-cli/commit/c27e6a3b4c6081cbaff0c55d11939a6d0fab2df4))

## [0.4.0](https://github.com/microtak/microtak-admin-cli/compare/v0.3.0...v0.4.0) (2026-10-17)


### ⚠ BREAKING CHANGES

* needs microtak-server 0.9.0.

### Features

* device list, certificate revocation and identity blocks ([cc4450d](https://github.com/microtak/microtak-admin-cli/commit/cc4450d983c4c7318050ce466747ecb5ef6a1262))
* mission commands use the official mission API ([ea05bf1](https://github.com/microtak/microtak-admin-cli/commit/ea05bf12cea36af5b40192838ba99756502ad81d))


### Bug Fixes

* **deps:** build handouts with printpdf 0.12 instead of genpdf ([4a585cb](https://github.com/microtak/microtak-admin-cli/commit/4a585cbc6f0b0577544bf697cfc6a380182f11fd))
* device commands use the official certificate admin API ([1a34df7](https://github.com/microtak/microtak-admin-cli/commit/1a34df7ad3fb42a096fe743c209a9d92fdf9166f))


### Documentation

* non-affiliation notice in the README ([64e3934](https://github.com/microtak/microtak-admin-cli/commit/64e3934f84fc9f2434625934b17bbcc32526f730))
* SECURITY.md, README for the official mission API ([1dce18c](https://github.com/microtak/microtak-admin-cli/commit/1dce18c594c5a52e7c3cd1dd59842a01c69f3e2f))

## [0.3.0](https://github.com/microtak/microtak-admin-cli/compare/v0.2.0...v0.3.0) (2026-09-29)


### ⚠ BREAKING CHANGES

* **token:** QR/PDF payloads changed format; `token mint --qr/--pdf` and `token pdf` require --cn; `token pdf` takes the link flags (--enrollment-url, --streaming-port, --api-port).
* **enroll:** `enroll` requires an https:// enrollment URL; against a server using its own CA, --ca is required.

### Features

* add user subcommand, fix bare-base64 cert parsing ([cc487a3](https://github.com/microtak/microtak-admin-cli/commit/cc487a3f322995f0a47e2c2919b6fe76224566f2))
* **enroll:** enroll over HTTPS, verifying the server's CA ([#5](https://github.com/microtak/microtak-admin-cli/issues/5)) ([023575b](https://github.com/microtak/microtak-admin-cli/commit/023575b0f5c847c5d9bd366342223d14dbb9eaf1))
* generate printable enrollment handout PDFs (QR code + manual steps) ([0a1516a](https://github.com/microtak/microtak-admin-cli/commit/0a1516a8ab4bb65138f538a8f9569b8ee3e61a90))
* initial microtak-admin-cli ([099d112](https://github.com/microtak/microtak-admin-cli/commit/099d1121313a7e70d4f713485656458b892047dd))
* manage groups (channels); groups on tokens and accounts; read-only mission role ([#7](https://github.com/microtak/microtak-admin-cli/issues/7)) ([fc7842a](https://github.com/microtak/microtak-admin-cli/commit/fc7842a3bb3583f4647f2391a4dd445429142caf))
* **nix:** add flake.nix ([21ec22c](https://github.com/microtak/microtak-admin-cli/commit/21ec22c524ee9c3c47caee2b91a17d5fad23a3d9))
* **token:** standard tak:// enrollment QR codes, tokens bound to a device ([#6](https://github.com/microtak/microtak-admin-cli/issues/6)) ([cd59d36](https://github.com/microtak/microtak-admin-cli/commit/cd59d361257c2a5c7b8109258a8cb7f9471c7ae4))


### Documentation

* enroll the admin device with the server's bootstrap token ([#4](https://github.com/microtak/microtak-admin-cli/issues/4)) ([f5d0fa1](https://github.com/microtak/microtak-admin-cli/commit/f5d0fa126598357cf3ff5d7e8ed576f33901cfa3))
* **readme:** update enrollment lockdown references to Auto/Open ([851516f](https://github.com/microtak/microtak-admin-cli/commit/851516fc828255313e940e1aeab8310734815b0d))

## [0.2.0](https://github.com/microtak/microtak-admin-cli/compare/v0.1.0...v0.2.0) (2026-09-24)


### Features

* add user subcommand, fix bare-base64 cert parsing ([cc487a3](https://github.com/microtak/microtak-admin-cli/commit/cc487a3f322995f0a47e2c2919b6fe76224566f2))
* generate printable enrollment handout PDFs (QR code + manual steps) ([0a1516a](https://github.com/microtak/microtak-admin-cli/commit/0a1516a8ab4bb65138f538a8f9569b8ee3e61a90))
* initial microtak-admin-cli ([099d112](https://github.com/microtak/microtak-admin-cli/commit/099d1121313a7e70d4f713485656458b892047dd))
* **nix:** add flake.nix ([21ec22c](https://github.com/microtak/microtak-admin-cli/commit/21ec22c524ee9c3c47caee2b91a17d5fad23a3d9))


### Documentation

* **readme:** update enrollment lockdown references to Auto/Open ([851516f](https://github.com/microtak/microtak-admin-cli/commit/851516fc828255313e940e1aeab8310734815b0d))
