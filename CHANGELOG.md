# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.3](https://github.com/bedrock-python/touchmark/compare/v0.6.2...v0.6.3) (2026-12-21)


### Bug Fixes

* take Alpine's package fixes into the image ([#62](https://github.com/bedrock-python/touchmark/issues/62)) ([8d47c38](https://github.com/bedrock-python/touchmark/commit/8d47c38186c93c2e049dd8df1000f902ecff26e4))

## [0.6.2](https://github.com/bedrock-python/touchmark/compare/v0.6.1...v0.6.2) (2026-12-15)


### Bug Fixes

* build with Go 1.27.5 for the net/http and encoding/json fixes ([#57](https://github.com/bedrock-python/touchmark/issues/57)) ([8c0948c](https://github.com/bedrock-python/touchmark/commit/8c0948c2660070daee9b665c0e327aa96366d1c3))

## [0.6.1](https://github.com/bedrock-python/touchmark/compare/v0.6.0...v0.6.1) (2026-11-11)


### Bug Fixes

* **distribute:** prove a sync branch's base past a merge of an older branch ([#44](https://github.com/bedrock-python/touchmark/issues/44)) ([d17b0a5](https://github.com/bedrock-python/touchmark/commit/d17b0a519dc5ee56c7dbf605765c78d4da17b0ab))

## [0.6.0](https://github.com/bedrock-python/touchmark/compare/v0.5.0...v0.6.0) (2026-10-10)


### Features

* **bitbucket-datacenter:** deliver to Bitbucket Data Center ([#30](https://github.com/bedrock-python/touchmark/issues/30)) ([685e94c](https://github.com/bedrock-python/touchmark/commit/685e94c5fd1b8c603ccf46d482b532a5c6d6f845))


### Bug Fixes

* **setup:** protect a new GitLab hub's default branch while GitLab still protects it ([#28](https://github.com/bedrock-python/touchmark/issues/28)) ([e5739ac](https://github.com/bedrock-python/touchmark/commit/e5739ac2a90572b9f0240bec138267f71d76d45d))

## [0.5.0](https://github.com/bedrock-python/touchmark/compare/v0.4.0...v0.5.0) (2026-10-09)


### Features

* **azuredevops:** run a hub on Azure Pipelines ([#25](https://github.com/bedrock-python/touchmark/issues/25)) ([f66aeb4](https://github.com/bedrock-python/touchmark/commit/f66aeb413cdef95b70fb70206c61340b6f66a18c))
* **gitlab:** a hub inside the group of its targets (security.writer_on_hub: guard) ([#27](https://github.com/bedrock-python/touchmark/issues/27)) ([2e4805f](https://github.com/bedrock-python/touchmark/commit/2e4805f4dd1a4cd81603e8e68831de87429e3e88))

## [0.4.0](https://github.com/bedrock-python/touchmark/compare/v0.3.0...v0.4.0) (2026-10-09)


### Features

* **azuredevops:** deliver to Azure DevOps Services ([#23](https://github.com/bedrock-python/touchmark/issues/23)) ([dd4be4b](https://github.com/bedrock-python/touchmark/commit/dd4be4b8a78cbd30d068a1c7ec8705a9e6ff6bb1))
* **bitbucket:** deliver to Bitbucket Cloud ([#20](https://github.com/bedrock-python/touchmark/issues/20)) ([73200b0](https://github.com/bedrock-python/touchmark/commit/73200b04cf938b40c206d77fdd7b49c5b57a8306))
* **bitbucket:** run a hub on Bitbucket Pipelines ([#22](https://github.com/bedrock-python/touchmark/issues/22)) ([532dad8](https://github.com/bedrock-python/touchmark/commit/532dad87361bae032fc8f1c7973639d6ea7bb6d9))

## [0.3.0](https://github.com/bedrock-python/touchmark/compare/v0.2.0...v0.3.0) (2026-10-08)


### Features

* **distribute:** predict protected branches before any write on GitLab and Gitea ([#18](https://github.com/bedrock-python/touchmark/issues/18)) ([f676d34](https://github.com/bedrock-python/touchmark/commit/f676d346e999012e22d5e17e53a24ffa3a681931))
* **gitlab:** read opt-in files in batches through GraphQL ([#19](https://github.com/bedrock-python/touchmark/issues/19)) ([c512e93](https://github.com/bedrock-python/touchmark/commit/c512e93749ae3e19fda475734a2083fddda49696))
* **report:** status/v1 and check/v1 schemas; a compatibility page ([#16](https://github.com/bedrock-python/touchmark/issues/16)) ([ab71337](https://github.com/bedrock-python/touchmark/commit/ab7133778ac3e12e2a9638093b120fd00fd2a678))

## [0.2.0](https://github.com/bedrock-python/touchmark/compare/v0.1.0...v0.2.0) (2026-10-07)


### Features

* **cli:** --assume-opt-in for status and apply ([#12](https://github.com/bedrock-python/touchmark/issues/12)) ([fd79d01](https://github.com/bedrock-python/touchmark/commit/fd79d0132859d594f4bd7b2048a1051e7d0f0b81))

## 0.1.0 (2026-10-07)


### Features

* initial release ([9a9c35f](https://github.com/bedrock-python/touchmark/commit/9a9c35f41172cb187456d6e7c5dc0a232cec8bd4))
* **targets:** web URLs, hub subscriptions and glob patterns ([#6](https://github.com/bedrock-python/touchmark/issues/6)) ([02e7bca](https://github.com/bedrock-python/touchmark/commit/02e7bca88ae28c7849b318b30e79a67d28094836))
