# Changelog

## [0.15.4](https://github.com/jpe-ansible/ansible-cicd/compare/v0.15.3...v0.15.4) (2027-01-02)


### Bug Fixes

* **site:** check the scale set role arguments only in runs that select it ([#88](https://github.com/jpe-ansible/ansible-cicd/issues/88)) ([e122644](https://github.com/jpe-ansible/ansible-cicd/commit/e1226445e4e377d61f980506d3c931ee9c3b92a6))
* **site:** include the scale set role so its argument check follows the tags ([e122644](https://github.com/jpe-ansible/ansible-cicd/commit/e1226445e4e377d61f980506d3c931ee9c3b92a6))

## [0.15.3](https://github.com/jpe-ansible/ansible-cicd/compare/v0.15.2...v0.15.3) (2027-01-02)


### Bug Fixes

* **deps:** update the actions-runner image digest ([#86](https://github.com/jpe-ansible/ansible-cicd/issues/86)) ([cf332c3](https://github.com/jpe-ansible/ansible-cicd/commit/cf332c3c638d321426c8270c072329c1bcea5df2))

## [0.15.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.15.1...v0.15.2) (2027-01-02)


### Performance Improvements

* **deps:** pin the community collections by commit ([#84](https://github.com/jpe-ansible/ansible-cicd/issues/84)) ([fa7dfaa](https://github.com/jpe-ansible/ansible-cicd/commit/fa7dfaab2fc9cfa2dc6668a05ef0898573d27dff))

## [0.15.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.15.0...v0.15.1) (2027-01-02)


### Performance Improvements

* **inventory:** group the scale set hosts while loading ([#82](https://github.com/jpe-ansible/ansible-cicd/issues/82)) ([00c1abc](https://github.com/jpe-ansible/ansible-cicd/commit/00c1abcc4e9223a212683dc45e47142ab4401f42))

## [0.15.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.14.3...v0.15.0) (2027-01-02)


### Features

* **runner:** give the end-to-end tests their search token ([#57](https://github.com/jpe-ansible/ansible-cicd/issues/57)) ([22cdc0e](https://github.com/jpe-ansible/ansible-cicd/commit/22cdc0eb0479f46bace92210ba2dee379d232340))

## [0.14.3](https://github.com/jpe-ansible/ansible-cicd/compare/v0.14.2...v0.14.3) (2027-01-02)


### Bug Fixes

* **nexus:** take the release that the download server accepts ([#77](https://github.com/jpe-ansible/ansible-cicd/issues/77)) ([067f50d](https://github.com/jpe-ansible/ansible-cicd/commit/067f50df7520c5f426531ccb6efd7570a660426d))

## [0.14.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.14.1...v0.14.2) (2027-01-02)


### Bug Fixes

* **deps:** update the CI collection to v0.34.2 ([#78](https://github.com/jpe-ansible/ansible-cicd/issues/78)) ([ddd562b](https://github.com/jpe-ansible/ansible-cicd/commit/ddd562bbde13cc573c7e224d3561882b3e3a0f3d))

## [0.14.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.14.0...v0.14.1) (2027-01-01)


### Bug Fixes

* **pr-reconcile:** get the token in a check run too ([#75](https://github.com/jpe-ansible/ansible-cicd/issues/75)) ([7eb619e](https://github.com/jpe-ansible/ansible-cicd/commit/7eb619e66ff023672ddbe249a52c5503b39b5a3d))

## [0.14.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.13.0...v0.14.0) (2027-01-01)


### Features

* **pr-reconcile:** start the pull-request reconciliation workflow from here ([#73](https://github.com/jpe-ansible/ansible-cicd/issues/73)) ([5bd36e7](https://github.com/jpe-ansible/ansible-cicd/commit/5bd36e76888347d5fc4b860c870b4cd062014479))

## [0.13.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.12.4...v0.13.0) (2026-12-31)


### Features

* **baseline:** cover the runner and automation machines ([#60](https://github.com/jpe-ansible/ansible-cicd/issues/60)) ([cf7df8a](https://github.com/jpe-ansible/ansible-cicd/commit/cf7df8a731af2a65940dc5f086a6978e8ccefe3a))

## [0.12.4](https://github.com/jpe-ansible/ansible-cicd/compare/v0.12.3...v0.12.4) (2026-12-31)


### Bug Fixes

* **ansible:** read host facts in every run ([#70](https://github.com/jpe-ansible/ansible-cicd/issues/70)) ([8a70863](https://github.com/jpe-ansible/ansible-cicd/commit/8a70863fc4c9b7f14b91ae883bc2031c6290fd62))

## [0.12.3](https://github.com/jpe-ansible/ansible-cicd/compare/v0.12.2...v0.12.3) (2026-12-31)


### Bug Fixes

* **git_mirror:** take release 0.31.0 of the CI collection ([#68](https://github.com/jpe-ansible/ansible-cicd/issues/68)) ([a9599c8](https://github.com/jpe-ansible/ansible-cicd/commit/a9599c87c9964be235fc6424442ff02a4672b05e))

## [0.12.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.12.1...v0.12.2) (2026-12-31)


### Bug Fixes

* **nexus:** read the generated admin password ([#50](https://github.com/jpe-ansible/ansible-cicd/issues/50)) ([4b51672](https://github.com/jpe-ansible/ansible-cicd/commit/4b516724547df0e78773494b02561b0141ee73b4))

## [0.12.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.12.0...v0.12.1) (2026-12-31)


### Bug Fixes

* **git_mirror:** take release 0.30.1 of the CI collection ([#65](https://github.com/jpe-ansible/ansible-cicd/issues/65)) ([54100d9](https://github.com/jpe-ansible/ansible-cicd/commit/54100d9571d30f9971b801916ee10722a8e5ffa4))

## [0.12.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.11.2...v0.12.0) (2026-12-31)


### Features

* **git_mirror:** mirror the public repositories of all our accounts ([#61](https://github.com/jpe-ansible/ansible-cicd/issues/61)) ([f6f57af](https://github.com/jpe-ansible/ansible-cicd/commit/f6f57afafac837b62674bb1f5c73f606c963548b))

## [0.11.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.11.1...v0.11.2) (2026-12-30)


### Bug Fixes

* **package_caches:** run the PyPI and npm caches on the first cache host only ([#62](https://github.com/jpe-ansible/ansible-cicd/issues/62)) ([d924ed7](https://github.com/jpe-ansible/ansible-cicd/commit/d924ed78e68481cc27bc3133b46ed99e10f504ca))

## [0.11.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.11.0...v0.11.1) (2026-12-30)


### Bug Fixes

* **deps:** take ansible.utils from its git source ([#58](https://github.com/jpe-ansible/ansible-cicd/issues/58)) ([fdac09e](https://github.com/jpe-ansible/ansible-cicd/commit/fdac09ebfbd5d80c7b32a92ef265a71921f2ee9a))

## [0.11.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.10.3...v0.11.0) (2026-12-29)


### Features

* upgrade the packages of our guests with their own playbook ([#55](https://github.com/jpe-ansible/ansible-cicd/issues/55)) ([c20ff28](https://github.com/jpe-ansible/ansible-cicd/commit/c20ff285304dd4371ef70db78e81e2afb082a153))

## [0.10.3](https://github.com/jpe-ansible/ansible-cicd/compare/v0.10.2...v0.10.3) (2026-12-28)


### Bug Fixes

* **deps:** take release 0.27.3 of the CI collection ([#53](https://github.com/jpe-ansible/ansible-cicd/issues/53)) ([9ece78d](https://github.com/jpe-ansible/ansible-cicd/commit/9ece78d5de8e58ed612d0d1eaa8bd1bcf84f5898))

## [0.10.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.10.1...v0.10.2) (2026-12-28)


### Bug Fixes

* **deps:** take release 0.27.0 of the CI collection ([#51](https://github.com/jpe-ansible/ansible-cicd/issues/51)) ([65a7545](https://github.com/jpe-ansible/ansible-cicd/commit/65a7545781ffa0f4ddaee80b70b1e70f72375758))

## [0.10.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.10.0...v0.10.1) (2026-12-28)


### Bug Fixes

* **nexus:** give the Nexus deploy play its own tag ([#48](https://github.com/jpe-ansible/ansible-cicd/issues/48)) ([d4eb8e2](https://github.com/jpe-ansible/ansible-cicd/commit/d4eb8e2b7e8790402bffa47b02b9b8a5e4437718))

## [0.10.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.9.4...v0.10.0) (2026-12-28)


### Features

* **nexus:** deploy the package cache guest ([#45](https://github.com/jpe-ansible/ansible-cicd/issues/45)) ([a303b0e](https://github.com/jpe-ansible/ansible-cicd/commit/a303b0e0e46101c4a35110a97311955e834ba5c2))

## [0.9.4](https://github.com/jpe-ansible/ansible-cicd/compare/v0.9.3...v0.9.4) (2026-12-27)


### Bug Fixes

* **deps:** take release 0.24.1 of the CI collection ([#43](https://github.com/jpe-ansible/ansible-cicd/issues/43)) ([966e454](https://github.com/jpe-ansible/ansible-cicd/commit/966e45461441224c1ea28e9535bc01bfcea1083e))

## [0.9.3](https://github.com/jpe-ansible/ansible-cicd/compare/v0.9.2...v0.9.3) (2026-12-27)


### Bug Fixes

* **inventory:** ask only for the container groups that are published ([#41](https://github.com/jpe-ansible/ansible-cicd/issues/41)) ([58c5de6](https://github.com/jpe-ansible/ansible-cicd/commit/58c5de69448b3ab89976e900f3aaeb639d643154))

## [0.9.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.9.1...v0.9.2) (2026-12-27)


### Bug Fixes

* **runners:** allow more file watch instances on the scale set hosts ([#39](https://github.com/jpe-ansible/ansible-cicd/issues/39)) ([51cbb33](https://github.com/jpe-ansible/ansible-cicd/commit/51cbb330247921c56ecb1a84e078757ceefe68f4))

## [0.9.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.9.0...v0.9.1) (2026-12-27)


### Bug Fixes

* **docker_vms:** stop reading the e2e test path ([#37](https://github.com/jpe-ansible/ansible-cicd/issues/37)) ([c7507c7](https://github.com/jpe-ansible/ansible-cicd/commit/c7507c76fe7c3ea85c800479a15805c53ec4dfdf))

## [0.9.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.8.1...v0.9.0) (2026-12-27)


### Features

* install Nexus package cache service ([#29](https://github.com/jpe-ansible/ansible-cicd/issues/29)) ([b860a35](https://github.com/jpe-ansible/ansible-cicd/commit/b860a355b86730379fdcd79fe9cf1f6eed910a7d))

## [0.8.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.8.0...v0.8.1) (2026-12-26)


### Bug Fixes

* **deps:** take release 0.22.6 of the CI collection ([#32](https://github.com/jpe-ansible/ansible-cicd/issues/32)) ([6583d1b](https://github.com/jpe-ansible/ansible-cicd/commit/6583d1bfa69827496cc39d3cc6386fd6e2c9ffa2))

## [0.8.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.7.2...v0.8.0) (2026-12-26)


### Features

* **runners:** give private repositories two more places ([#30](https://github.com/jpe-ansible/ansible-cicd/issues/30)) ([bb99cda](https://github.com/jpe-ansible/ansible-cicd/commit/bb99cdae30daa2b2a1ccae2a0a0969b871b84166))

## [0.7.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.7.1...v0.7.2) (2026-12-26)


### Bug Fixes

* **git_mirror:** probe a repository that the mirror holds ([#27](https://github.com/jpe-ansible/ansible-cicd/issues/27)) ([032aef5](https://github.com/jpe-ansible/ansible-cicd/commit/032aef55961e35ec486015c0cbcd4b88d30f4896))

## [0.7.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.7.0...v0.7.1) (2026-12-26)


### Bug Fixes

* **git_mirror:** leave the firewall to the network ([#25](https://github.com/jpe-ansible/ansible-cicd/issues/25)) ([bb45857](https://github.com/jpe-ansible/ansible-cicd/commit/bb458573c3e4bdeb325e2e0f44f03ef7f981eca9))

## [0.7.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.6.1...v0.7.0) (2026-12-26)


### Features

* **git_mirror:** deploy the Git mirror and the gate for finished commits ([#23](https://github.com/jpe-ansible/ansible-cicd/issues/23)) ([a87c3fc](https://github.com/jpe-ansible/ansible-cicd/commit/a87c3fc49a9483dec4a620159d9cd5bf086a0b7d))

## [0.6.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.6.0...v0.6.1) (2026-12-26)


### Bug Fixes

* **package-cache:** restart the cache web server on failure ([#21](https://github.com/jpe-ansible/ansible-cicd/issues/21)) ([da2ec87](https://github.com/jpe-ansible/ansible-cicd/commit/da2ec87f523c86a7116edbc71abdca6781760da0))

## [0.6.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.5.1...v0.6.0) (2026-12-25)


### Features

* **opentofu_cli:** install the OpenTofu tools from this repository ([#18](https://github.com/jpe-ansible/ansible-cicd/issues/18)) ([70bc2f4](https://github.com/jpe-ansible/ansible-cicd/commit/70bc2f46750d5312ffa08afd584d48da8775012d))

## [0.5.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.5.0...v0.5.1) (2026-12-24)


### Bug Fixes

* **inventory:** take the Git mirror play out until its guest exists ([#16](https://github.com/jpe-ansible/ansible-cicd/issues/16)) ([69a2134](https://github.com/jpe-ansible/ansible-cicd/commit/69a213403ed157a57125e167871b4b81c5999677))

## [0.5.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.4.0...v0.5.0) (2026-12-24)


### Features

* **git_mirror:** deploy the read-only Git mirror ([#14](https://github.com/jpe-ansible/ansible-cicd/issues/14)) ([d3f0123](https://github.com/jpe-ansible/ansible-cicd/commit/d3f0123dcc038b942fc190d272b5f1ec96546e30))

## [0.4.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.3.0...v0.4.0) (2026-12-24)


### Features

* deploy the image registry and the package caches ([#12](https://github.com/jpe-ansible/ansible-cicd/issues/12)) ([725cb03](https://github.com/jpe-ansible/ansible-cicd/commit/725cb03cb4b47906815ff2db07e7769fa37d091f))

## [0.3.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.2.0...v0.3.0) (2026-12-24)


### Features

* **runners:** set the values that come from the inventory here ([#9](https://github.com/jpe-ansible/ansible-cicd/issues/9)) ([9b2a572](https://github.com/jpe-ansible/ansible-cicd/commit/9b2a572cd793e2d0e09b58168bc013c33a4983cd))

## [0.2.0](https://github.com/jpe-ansible/ansible-cicd/compare/v0.1.2...v0.2.0) (2026-12-24)


### Features

* **agent:** qwen-code-local run j-858675ead9819cf8 ([c24eb5a](https://github.com/jpe-ansible/ansible-cicd/commit/c24eb5a965db98d9cc5de8d97835d39cb5ace1d8))
* **runners:** set the login, paths and image of the runners here ([#7](https://github.com/jpe-ansible/ansible-cicd/issues/7)) ([c24eb5a](https://github.com/jpe-ansible/ansible-cicd/commit/c24eb5a965db98d9cc5de8d97835d39cb5ace1d8))

## [0.1.2](https://github.com/jpe-ansible/ansible-cicd/compare/v0.1.1...v0.1.2) (2026-12-24)


### Bug Fixes

* give the scale sets the image cache address ([#5](https://github.com/jpe-ansible/ansible-cicd/issues/5)) ([abcdd6c](https://github.com/jpe-ansible/ansible-cicd/commit/abcdd6ce7cc4355582ca3321409c90699c01acf5))

## [0.1.1](https://github.com/jpe-ansible/ansible-cicd/compare/v0.1.0...v0.1.1) (2026-12-24)


### Bug Fixes

* find the k3s role where Semaphore installs it ([#3](https://github.com/jpe-ansible/ansible-cicd/issues/3)) ([b12dae1](https://github.com/jpe-ansible/ansible-cicd/commit/b12dae104b5c64eeaf5939e9b393e6dd355db673))

## 0.1.0 (2026-12-24)


### Features

* deploy the runner hosts from this repository ([#1](https://github.com/jpe-ansible/ansible-cicd/issues/1)) ([1aaafa9](https://github.com/jpe-ansible/ansible-cicd/commit/1aaafa9eb1f2bb9ed97007c2a877b1d6d446365b))
