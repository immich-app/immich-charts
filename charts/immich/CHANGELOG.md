# Changelog

## [0.14.1](https://github.com/immich-app/immich-charts/compare/immich-0.14.0...immich-0.14.1) (2026-12-20)


### Miscellaneous

* diff manifests against the PR's base instead of main ([#439](https://github.com/immich-app/immich-charts/issues/439)) ([65198d3](https://github.com/immich-app/immich-charts/commit/65198d337f8d3dd295b2b9adda79751a533789ee))

## [0.14.0](https://github.com/immich-app/immich-charts/compare/immich-0.13.4...immich-0.14.0) (2026-12-19)


### ⚠ BREAKING CHANGES

* Immich v4.0.0 contains breaking changes, see https://immich.app/blog/v4-migration. The chart now sets IMMICH_CONFIG_MACHINE_LEARNING_URLS, which overrides machine learning URLs set in the admin UI.

### Features

* mount a cache volume on the server ([#433](https://github.com/immich-app/immich-charts/issues/433)) ([2f0523c](https://github.com/immich-app/immich-charts/commit/2f0523ce3f7dfa9b20ea3652117d53c129771b54))
* update Immich to v4.0.0 ([#436](https://github.com/immich-app/immich-charts/issues/436)) ([3a7f3db](https://github.com/immich-app/immich-charts/commit/3a7f3dba0a84022667e14f59e5e3495966105cdc))


### Bug Fixes

* bundle the common values schema into the released chart ([#432](https://github.com/immich-app/immich-charts/issues/432)) ([4e7e2b9](https://github.com/immich-app/immich-charts/commit/4e7e2b9ca8224998343af98594e69b6ef4c05103))


### Miscellaneous

* **container:** update image docker.io/valkey/valkey (9.1.2 → 9.2.2) ([#419](https://github.com/immich-app/immich-charts/issues/419)) ([afdd3df](https://github.com/immich-app/immich-charts/commit/afdd3df05fe01f59123801a01efc1d49b8a45dd4))
* fix CNPG webhook flake in Tilt tests ([#435](https://github.com/immich-app/immich-charts/issues/435)) ([95493ce](https://github.com/immich-app/immich-charts/commit/95493ce3cb01a2177595deb44902268b6d8fa4ba))
* **github-action:** update action googleapis/release-please-action (v5.0.1 → v5.0.2) ([#429](https://github.com/immich-app/immich-charts/issues/429)) ([f8869ad](https://github.com/immich-app/immich-charts/commit/f8869adbbc2259124797f9ba4b5b46e1f173a751))
* **github-action:** update github-actions ([#414](https://github.com/immich-app/immich-charts/issues/414)) ([a11d713](https://github.com/immich-app/immich-charts/commit/a11d713a3aa5628f5714f5bdc626fa73da333418))
* **helm:** update chart common (5.2.1 → 5.4.0) ([#418](https://github.com/immich-app/immich-charts/issues/418)) ([55ee16f](https://github.com/immich-app/immich-charts/commit/55ee16f7cc4a42950a9eb857c0e1d5b14ae0cc30))
* install mdq via mise github backend ([#425](https://github.com/immich-app/immich-charts/issues/425)) ([a3d67b0](https://github.com/immich-app/immich-charts/commit/a3d67b091061b5bd9fe904cb62c2a1235b631518))
* **mise:** update tool cosign (3.1.3 → 3.1.6) ([#415](https://github.com/immich-app/immich-charts/issues/415)) ([1b6101a](https://github.com/immich-app/immich-charts/commit/1b6101a46e957bf6c0998f8b65850ded3581c29f))
* **mise:** update tool helm (4.3.0 → 4.3.3) ([#416](https://github.com/immich-app/immich-charts/issues/416)) ([0020ec5](https://github.com/immich-app/immich-charts/commit/0020ec53d05caabed1e0f1c09059d204d6f65d43))
* **mise:** update tool kubectl (1.37.1 → 1.37.4) ([#420](https://github.com/immich-app/immich-charts/issues/420)) ([78f4c41](https://github.com/immich-app/immich-charts/commit/78f4c415c3993db0a95194a17d07f4b14dcb77b2))
* **mise:** update tool oras (1.3.4 → 1.4.0) ([#417](https://github.com/immich-app/immich-charts/issues/417)) ([4d5e12f](https://github.com/immich-app/immich-charts/commit/4d5e12f961b5836aa60a5d8903de2d134d9a2077))
* **mise:** update tool tilt (0.37.8 → 0.38.0) ([#430](https://github.com/immich-app/immich-charts/issues/430)) ([5363e46](https://github.com/immich-app/immich-charts/commit/5363e46ee2bf811f885c7481a9b4fe43f6640508))
* **mise:** update tool yq (4.54.1 → 4.55.1) ([#424](https://github.com/immich-app/immich-charts/issues/424)) ([3b8228c](https://github.com/immich-app/immich-charts/commit/3b8228ce31db434372f39f434233b1b6d1e09e2e))
* use Postgres 19 and pgsty's vchord image for CloudNativePG ([#434](https://github.com/immich-app/immich-charts/issues/434)) ([c5bd60c](https://github.com/immich-app/immich-charts/commit/c5bd60ca11982a642fe0c38e694c803666b815f4))

## [0.13.4](https://github.com/immich-app/immich-charts/compare/immich-0.13.3...immich-0.13.4) (2026-10-07)


### Bug Fixes

* don't template-evaluate immich.configuration ([#411](https://github.com/immich-app/immich-charts/issues/411)) ([62d8050](https://github.com/immich-app/immich-charts/commit/62d8050539a96c02df9e2567ae3341114f4888fc))
* fully specify image tags ([#412](https://github.com/immich-app/immich-charts/issues/412)) ([7d055bd](https://github.com/immich-app/immich-charts/commit/7d055bdc862bd00c1af5297aa4100b41b8430209))

## [0.13.3](https://github.com/immich-app/immich-charts/compare/immich-0.13.2...immich-0.13.3) (2026-10-06)


### Miscellaneous

* **deps:** update dependency helm to v4.3.0 ([#403](https://github.com/immich-app/immich-charts/issues/403)) ([899cb9b](https://github.com/immich-app/immich-charts/commit/899cb9ba5488913fa2e43633b40f254c47a7d6d9))
* **deps:** update dependency yq to v4.54.1 ([#408](https://github.com/immich-app/immich-charts/issues/408)) ([1b31b7e](https://github.com/immich-app/immich-charts/commit/1b31b7eaf47cf6feae0fbccf96c773d79df6865d))
* **deps:** update docker.io/valkey/valkey docker tag to v9.2 ([#406](https://github.com/immich-app/immich-charts/issues/406)) ([42d73e2](https://github.com/immich-app/immich-charts/commit/42d73e2be9d051c6601215a4f60bc0bd9e90c2b1))
* **deps:** update helm release common to v5.2.1 ([#407](https://github.com/immich-app/immich-charts/issues/407)) ([602430f](https://github.com/immich-app/immich-charts/commit/602430ffbf4dcef4060841299f1c72ffdba25dc7))
* **deps:** update testing dependencies ([#404](https://github.com/immich-app/immich-charts/issues/404)) ([9c6094f](https://github.com/immich-app/immich-charts/commit/9c6094f2f3e830ea25d5b3df9f116861e5a78f5c))

## [0.13.2](https://github.com/immich-app/immich-charts/compare/immich-0.13.1...immich-0.13.2) (2026-09-10)


### Miscellaneous

* bump create-workflow-token action to v3 ([#385](https://github.com/immich-app/immich-charts/issues/385)) ([52aceac](https://github.com/immich-app/immich-charts/commit/52aceac9bf0941cd00cbfa219d3ce7369a6de5f4))
* **deps:** bump Immich version to v3.2.0 ([#401](https://github.com/immich-app/immich-charts/issues/401)) ([e7245d2](https://github.com/immich-app/immich-charts/commit/e7245d2e074b9d4086a49e4674f67775b002ee9d))
* **deps:** update dependency cosign to v3.1.3 ([#395](https://github.com/immich-app/immich-charts/issues/395)) ([943babf](https://github.com/immich-app/immich-charts/commit/943babfea7f04d3616facbd85b77db4b5462fe1b))
* **deps:** update dependency helm to v4.2.4 ([#393](https://github.com/immich-app/immich-charts/issues/393)) ([b675a56](https://github.com/immich-app/immich-charts/commit/b675a56a49fadd85a3e6ebd8db66756d10576fc7))
* **deps:** update dependency kind to v0.33.0 ([#399](https://github.com/immich-app/immich-charts/issues/399)) ([65a6eea](https://github.com/immich-app/immich-charts/commit/65a6eeaff1076df32c447c0d29b5857af0c8c5a3))
* **deps:** update dependency oras to v1.3.4 ([#394](https://github.com/immich-app/immich-charts/issues/394)) ([b962ad7](https://github.com/immich-app/immich-charts/commit/b962ad7f5658e3032cfce07ae0c322f8407fcac7))
* **deps:** update dependency yq to v4.53.6 ([#398](https://github.com/immich-app/immich-charts/issues/398)) ([91621f3](https://github.com/immich-app/immich-charts/commit/91621f3f73a3837c0c9ef786bd8c99208023d514))
* **deps:** update github-actions ([#391](https://github.com/immich-app/immich-charts/issues/391)) ([9006196](https://github.com/immich-app/immich-charts/commit/90061966d4ab50840915b53ed72ef9841bf3b542))
* **deps:** update helm release common to v5.1.0 ([#400](https://github.com/immich-app/immich-charts/issues/400)) ([23c2cf3](https://github.com/immich-app/immich-charts/commit/23c2cf37700ddc2086dd3b69a408b74fef96d3f1))
* **deps:** update testing dependencies ([#390](https://github.com/immich-app/immich-charts/issues/390)) ([d38a2cd](https://github.com/immich-app/immich-charts/commit/d38a2cdaf4c0852e158da2246811c733a9a27b13))

## [0.13.1](https://github.com/immich-app/immich-charts/compare/immich-0.13.0...immich-0.13.1) (2026-07-03)


### Bug Fixes

* quote changelog entries in artifacthub.io/changes annotation ([#383](https://github.com/immich-app/immich-charts/issues/383)) ([4f12c03](https://github.com/immich-app/immich-charts/commit/4f12c032b230ac21b0c5f0d56e2205f444facff8))

## [0.13.0](https://github.com/immich-app/immich-charts/compare/immich-0.12.1...immich-0.13.0) (2026-07-03)


### ⚠ BREAKING CHANGES

* values schema ([#382](https://github.com/immich-app/immich-charts/issues/382))
* publish via release-please to OCI ([#377](https://github.com/immich-app/immich-charts/issues/377))

### Features

* package README and changelog into the chart for ArtifactHub ([#379](https://github.com/immich-app/immich-charts/issues/379)) ([a3026b4](https://github.com/immich-app/immich-charts/commit/a3026b4220e257cebf2e09c261945e934fd2e256))
* publish via release-please to OCI ([#377](https://github.com/immich-app/immich-charts/issues/377)) ([917a511](https://github.com/immich-app/immich-charts/commit/917a511b01ba4c27a7adeefe614199ba460f179e))
* sign Helm chart with cosign on release ([#332](https://github.com/immich-app/immich-charts/issues/332)) ([7c2e8d9](https://github.com/immich-app/immich-charts/commit/7c2e8d96fb30af144bfd8d1854a07e65e97814db))
* values schema ([#382](https://github.com/immich-app/immich-charts/issues/382)) ([bd370d7](https://github.com/immich-app/immich-charts/commit/bd370d7e114fde17a367ae79e410fd6ef36588db))


### Bug Fixes

* **ci:** scope release-please to the whole repo ([#378](https://github.com/immich-app/immich-charts/issues/378)) ([4c76eb4](https://github.com/immich-app/immich-charts/commit/4c76eb4c0bcf5670749f12086091dda869258a62))


### Miscellaneous

* update http-repo deprecation notice ([#381](https://github.com/immich-app/immich-charts/issues/381)) ([0b9f910](https://github.com/immich-app/immich-charts/commit/0b9f91003f353ef303461e929565d253c081f6b0))
