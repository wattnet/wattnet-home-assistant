# Changelog

## [1.0.0](https://github.com/wattnet/wattnet-home-assistant/compare/v1.0.0...v1.0.0) (2026-12-14)


### Features

* show in Repairs when the access level cuts the history imported ([#34](https://github.com/wattnet/wattnet-home-assistant/issues/34)) ([d127a0d](https://github.com/wattnet/wattnet-home-assistant/commit/d127a0d96a51ad842a124b3834be6708cb84a0ba))


### Bug Fixes

* say water consumption instead of water use ([#33](https://github.com/wattnet/wattnet-home-assistant/issues/33)) ([647a93c](https://github.com/wattnet/wattnet-home-assistant/commit/647a93cf5f9b8a18bc23544ba34b79525b4ac7fa))


### Documentation

* describe the Marketplace installation steps in the README ([#29](https://github.com/wattnet/wattnet-home-assistant/issues/29)) ([0508620](https://github.com/wattnet/wattnet-home-assistant/commit/0508620ed879a892e503eb2bfe8ab1956dba86c6))
* install from the Marketplace catalog and note how the dashboard hooks into Lovelace ([#31](https://github.com/wattnet/wattnet-home-assistant/issues/31)) ([7e6db22](https://github.com/wattnet/wattnet-home-assistant/commit/7e6db22497c79ffe2ae9fe7f786c7d31e3e289e8))


### Build System

* **deps:** bump the dev-dependencies group with 2 updates ([#35](https://github.com/wattnet/wattnet-home-assistant/issues/35)) ([2bde0d8](https://github.com/wattnet/wattnet-home-assistant/commit/2bde0d83ec142451d9d8e3951271ca0be1e1e756))
* **deps:** update tox requirement ([#32](https://github.com/wattnet/wattnet-home-assistant/issues/32)) ([947388e](https://github.com/wattnet/wattnet-home-assistant/commit/947388e35954501f66c862c415a562b958843419))

## 1.0.0 (2026-11-26)


### Features

* add the Wattnet brand images of the integration ([4b029f1](https://github.com/wattnet/wattnet-home-assistant/commit/4b029f1a53d05680eab0a87c06b25f14e318d116))
* add the Wattnet dashboard ([83240ef](https://github.com/wattnet/wattnet-home-assistant/commit/83240eff402218b701f2b2134ad74259e6cea67a))
* add the Wattnet integration with sensors and corrected statistics ([f7e3044](https://github.com/wattnet/wattnet-home-assistant/commit/f7e304445d6cb1b3f59b6ff83a0fed8562f963fb))
* authenticate with client_id and client_secret instead of email and password ([7e7aa00](https://github.com/wattnet/wattnet-home-assistant/commit/7e7aa00f4173db313725466dd67c503c81dcad74))
* authenticate with client_id and client_secret instead of email and password ([84fdb50](https://github.com/wattnet/wattnet-home-assistant/commit/84fdb506280949d3c39f224a4dec6768587d1ee3))
* read the points of the API ([#20](https://github.com/wattnet/wattnet-home-assistant/issues/20)) ([8f56b5f](https://github.com/wattnet/wattnet-home-assistant/commit/8f56b5f9fa03a5846dd4246a230e7506283d31b3))


### Bug Fixes

* keep a Free credential within its history and never ask to sign in again for an access limit ([#23](https://github.com/wattnet/wattnet-home-assistant/issues/23)) ([1897d41](https://github.com/wattnet/wattnet-home-assistant/commit/1897d41bf5e70e695dda6093fb30ec91f9558d0f))
* keep redrawing the Wattnet logo and stop browsers caching its sc… ([e2fac58](https://github.com/wattnet/wattnet-home-assistant/commit/e2fac5860b40a639b551025180ee63d0933e248e))
* keep redrawing the Wattnet logo and stop browsers caching its script ([da9f0d3](https://github.com/wattnet/wattnet-home-assistant/commit/da9f0d32b988d183c5ae9f9c5f293121bfa106b7))
* redraw the Wattnet logo when it was drawn before the icon set ([56b3776](https://github.com/wattnet/wattnet-home-assistant/commit/56b3776546fea56212bcae84b116883ca42906e3))
* satisfy the Hassfest validation ([faf6871](https://github.com/wattnet/wattnet-home-assistant/commit/faf68715100a7089d42db2dcec691f72517bb103))
* satisfy the Hassfest validation ([981e457](https://github.com/wattnet/wattnet-home-assistant/commit/981e45779a560661308edec93fb09c744bac969d))


### Documentation

* add latest release badge ([d2a7396](https://github.com/wattnet/wattnet-home-assistant/commit/d2a73962e8a0253c78da0f32cec71c95794839b9))
* add latest release badge ([70eb3af](https://github.com/wattnet/wattnet-home-assistant/commit/70eb3af44bf18274ec22eab1fc9c33d5b0f888e5))
* add the copyright line to the README ([3be1618](https://github.com/wattnet/wattnet-home-assistant/commit/3be1618a1041f0f2d8ba85f23b5e6e3e0856adaf))
* add the copyright line to the README ([b64de8d](https://github.com/wattnet/wattnet-home-assistant/commit/b64de8db52066cc9faedb8b8dab50704c3fe4351))
* add the README and the contributing guide ([dfa4231](https://github.com/wattnet/wattnet-home-assistant/commit/dfa4231dcebb496ff36b33f2b853b8c071c938f0))
* align the README and community files with the repository reference ([11f87ef](https://github.com/wattnet/wattnet-home-assistant/commit/11f87ef92d55f796a2d98e2ad924cdcdb84209ab))
* point to developers.wattnet.eu and mention the free account ([#17](https://github.com/wattnet/wattnet-home-assistant/issues/17)) ([816612b](https://github.com/wattnet/wattnet-home-assistant/commit/816612bc55c30a448eb1e0c6b94d16ac5d853cc6))
* rename HACS to Home Assistant Marketplace in the README ([#15](https://github.com/wattnet/wattnet-home-assistant/issues/15)) ([226ce08](https://github.com/wattnet/wattnet-home-assistant/commit/226ce08790c4037ea6a7c5a7941b8701e99a63bc))


### Build System

* add a Docker development environment ([7da9598](https://github.com/wattnet/wattnet-home-assistant/commit/7da9598fbd8e7dbfad68f1a12d28618afe7fcc2c))
* add project tooling, CI and release configuration ([6ee5dee](https://github.com/wattnet/wattnet-home-assistant/commit/6ee5deef90bcc7236f699d5e314f4d9afde6f5e8))
* **deps:** bump the dev-dependencies group with 10 updates ([99ec016](https://github.com/wattnet/wattnet-home-assistant/commit/99ec016d3424b9bfdb30e591f233bc2f9bd8d8a1))
* **deps:** bump the dev-dependencies group with 10 updates ([2e00ebe](https://github.com/wattnet/wattnet-home-assistant/commit/2e00ebeca69acc6abaacbd510d23cf6b2d8423eb))
* **deps:** bump the dev-dependencies group with 2 updates ([4582235](https://github.com/wattnet/wattnet-home-assistant/commit/458223506eb147bbd346311e7934b2858127448e))
* **deps:** bump the dev-dependencies group with 2 updates ([e3ca085](https://github.com/wattnet/wattnet-home-assistant/commit/e3ca08548be6b773839a91cbfb3bd4ddad67b12a))
* **deps:** bump the dev-dependencies group with 2 updates ([69848a5](https://github.com/wattnet/wattnet-home-assistant/commit/69848a50598263426b4a6121503b5287ccf8010e))
* **deps:** bump the dev-dependencies group with 2 updates ([0a365bf](https://github.com/wattnet/wattnet-home-assistant/commit/0a365bf9f38a01f537df20096bc9c9a0b495b93a))
* **deps:** bump the dev-dependencies group with 2 updates ([#18](https://github.com/wattnet/wattnet-home-assistant/issues/18)) ([9b1da14](https://github.com/wattnet/wattnet-home-assistant/commit/9b1da145393a73db8f67fb01a2de376a2ca8c4b1))
* **deps:** bump the dev-dependencies group with 2 updates ([#22](https://github.com/wattnet/wattnet-home-assistant/issues/22)) ([ab6c703](https://github.com/wattnet/wattnet-home-assistant/commit/ab6c70310d3a51a9bb4b9fb49802832b810f2e1f))
* **deps:** bump the dev-dependencies group with 3 updates ([#16](https://github.com/wattnet/wattnet-home-assistant/issues/16)) ([5f639f8](https://github.com/wattnet/wattnet-home-assistant/commit/5f639f8ba9ee95aa79be47e1da542045447414ed))
* **deps:** update ruff requirement ([#19](https://github.com/wattnet/wattnet-home-assistant/issues/19)) ([f1c4fba](https://github.com/wattnet/wattnet-home-assistant/commit/f1c4fba4ea2ebe2e1efd7f8f3bc2eadae7519654))
* **deps:** update tox requirement ([a56018c](https://github.com/wattnet/wattnet-home-assistant/commit/a56018c7c16b93b49754a96746572546ca129e9f))
* **deps:** update tox requirement from &gt;=4.66.0 to &gt;=4.67.1 in the dev-dependencies group ([4099861](https://github.com/wattnet/wattnet-home-assistant/commit/4099861298f744426f6a35c424b260af93922e6c))
* do not install the project in the tox environments ([54d4470](https://github.com/wattnet/wattnet-home-assistant/commit/54d447044b7fe9b6de0fee955ed70bcdbbd8d5e4))
* install the client from PyPI in the tests ([#28](https://github.com/wattnet/wattnet-home-assistant/issues/28)) ([41a8240](https://github.com/wattnet/wattnet-home-assistant/commit/41a824090d06a62f288eb5f3f355a9becc2d8518))
* make the first release 1.0.0 ([435ed14](https://github.com/wattnet/wattnet-home-assistant/commit/435ed146cac43c6dc659a2f10959ffbd6e43077f))
* migrate linting and formatting to Ruff ([ac3c425](https://github.com/wattnet/wattnet-home-assistant/commit/ac3c425060325b7a06b6146318088574ed9c4cfa))
* migrate to Ruff and refresh README badges ([6f2e978](https://github.com/wattnet/wattnet-home-assistant/commit/6f2e97868a909cbba5f7a015d633e20d43b06b52))
* require full line and branch coverage ([84f3a73](https://github.com/wattnet/wattnet-home-assistant/commit/84f3a732393c7c4703fe503f7fceefccb25152eb))
* require wattnet-client 1.0.0 ([8741ae0](https://github.com/wattnet/wattnet-home-assistant/commit/8741ae0a60079e8aed25c965b61ef0980d282b0e))
