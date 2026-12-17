# Changelog

## [1.2.2](https://github.com/rhysmcneill/helm-semver/compare/v1.2.1...v1.2.2) (2026-12-17)


### Bug Fixes

* **git:** pick the latest release tag by version, not tag text ([#89](https://github.com/rhysmcneill/helm-semver/issues/89)) ([4a7c698](https://github.com/rhysmcneill/helm-semver/commit/4a7c6986f88d3b8d9be77164521f2723e1212c6a))

## [1.2.1](https://github.com/rhysmcneill/helm-semver/compare/v1.2.0...v1.2.1) (2026-11-26)


### Bug Fixes

* **release:** label artifacts with the tag and fix the ldflags module path ([#82](https://github.com/rhysmcneill/helm-semver/issues/82)) ([1d0e4ea](https://github.com/rhysmcneill/helm-semver/commit/1d0e4ea6a8ac73843dd944803b2a47ba97a48472))

## [1.2.0](https://github.com/rhysmcneill/helm-semver/compare/v1.1.0...v1.2.0) (2026-10-13)


### Features

* **registry:** add --registry-plain-http for OCI pushes over plain HTTP ([#75](https://github.com/rhysmcneill/helm-semver/issues/75)) ([9e4e5d3](https://github.com/rhysmcneill/helm-semver/commit/9e4e5d308226ed1670c81793d1229af05176d398))

## [1.1.0](https://github.com/rhysmcneill/helm-semver/compare/v1.0.7...v1.1.0) (2026-06-24)


### Features

* **changelog:** update the changelog structure that is produced by helm-semver to include pr links and release-please style logging ([#44](https://github.com/rhysmcneill/helm-semver/issues/44)) ([1fc0524](https://github.com/rhysmcneill/helm-semver/commit/1fc0524ab6cbb7664f067093e1d29d7a5bfab2ce))


### Bug Fixes

* **ci:** add helm-semver bot for release automation ([#46](https://github.com/rhysmcneill/helm-semver/issues/46)) ([a015173](https://github.com/rhysmcneill/helm-semver/commit/a0151733336f1bab0de56d4f32dbf8f3c54037aa))

## [1.0.7](https://github.com/rhysmcneill/helm-semver/compare/v1.0.6...v1.0.7) (2026-06-22)


### Bug Fixes

* **project:** changed rmcneill to rhysmcneill across the project ([#37](https://github.com/rhysmcneill/helm-semver/issues/37)) ([54412cd](https://github.com/rhysmcneill/helm-semver/commit/54412cd69b34b6bf42c6df438e1cc16a9fe69319))

## [1.0.6](https://github.com/rhysmcneill/helm-semver/compare/v1.0.5...v1.0.6) (2026-06-17)


### Bug Fixes

* **git:** add current time to all git-push related commands  ([#23](https://github.com/rhysmcneill/helm-semver/issues/23)) ([52ae320](https://github.com/rhysmcneill/helm-semver/commit/52ae320dccdf8dda6fce68bf75b8b6dc63efe8ef))

## [1.0.5](https://github.com/rhysmcneill/helm-semver/compare/v1.0.4...v1.0.5) (2026-06-17)


### Bug Fixes

* **git:** authenticate git push with GitHub token ([#20](https://github.com/rhysmcneill/helm-semver/issues/20)) ([ff3147a](https://github.com/rhysmcneill/helm-semver/commit/ff3147a1afd8f1abf4704d849c6dc043c9ef5227))

## [1.0.4](https://github.com/rhysmcneill/helm-semver/compare/v1.0.3...v1.0.4) (2026-06-16)


### Bug Fixes

* **release,docker:** resolve tag-major and Docker QEMU build issues ([#17](https://github.com/rhysmcneill/helm-semver/issues/17)) ([2da3c3e](https://github.com/rhysmcneill/helm-semver/commit/2da3c3e4d3785cd7ed4c039c6973539e956374d0))

## [1.0.3](https://github.com/rhysmcneill/helm-semver/compare/v1.0.2...v1.0.3) (2026-06-16)


### Bug Fixes

* **docker:** update builder to Go 1.26 and use composite action for correct workspace permissions ([#15](https://github.com/rhysmcneill/helm-semver/issues/15)) ([b7353e5](https://github.com/rhysmcneill/helm-semver/commit/b7353e5881075e388db31617cdff382c4ba1c29a))

## [1.0.2](https://github.com/rhysmcneill/helm-semver/compare/v1.0.1...v1.0.2) (2026-06-16)


### Bug Fixes

* **action:** add composition to gh action ci ([#13](https://github.com/rhysmcneill/helm-semver/issues/13)) ([46af7ed](https://github.com/rhysmcneill/helm-semver/commit/46af7ed38fbf70e101c5daf823db2f5e095f0c30))

## [1.0.1](https://github.com/rhysmcneill/helm-semver/compare/v1.0.0...v1.0.1) (2026-06-16)


### Bug Fixes

* **action:** solve docker suffix issue in action.yml to make helm-semver discoverable ([#11](https://github.com/rhysmcneill/helm-semver/issues/11)) ([9e23868](https://github.com/rhysmcneill/helm-semver/commit/9e238684e8dd7f537eb8311efebad7bf1d9c9071))

## 1.0.0 (2026-06-13)


### Features

* initial release ([#1](https://github.com/rhysmcneill/helm-semver/issues/1)) ([e9bdc02](https://github.com/rhysmcneill/helm-semver/commit/e9bdc02a0ab5e728dc27bad640e430b5b52e5b9f))

---

All notable changes to helm-semver will be documented in this file.

Releases are managed automatically by [release-please](https://github.com/googleapis/release-please) from conventional commits on `main`.

<!-- releases below this line are managed automatically -->
