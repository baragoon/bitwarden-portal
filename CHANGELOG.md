# Changelog

## [1.1.5](https://github.com/baragoon/bitwarden-portal/compare/v1.1.4...v1.1.5) (2027-01-02)


### Miscellaneous Chores

* **deps:** update dependency node-forge to v1.6.0 ([#52](https://github.com/baragoon/bitwarden-portal/issues/52)) ([44876d4](https://github.com/baragoon/bitwarden-portal/commit/44876d45985ef33962e86b6f462041d43016153c))

## [1.1.4](https://github.com/baragoon/bitwarden-portal/compare/v1.1.3...v1.1.4) (2026-12-28)


### Miscellaneous Chores

* **other:** pin trivy version on workflow and track with renovate ([e6ab0bc](https://github.com/baragoon/bitwarden-portal/commit/e6ab0bcd6946adba96e9b539fed065422d85c8c5))

## [1.1.3](https://github.com/baragoon/bitwarden-portal/compare/v1.1.2...v1.1.3) (2026-12-27)


### Bug Fixes

* **deps:** override vulnerable transitive npm dependencies ([bbbcb04](https://github.com/baragoon/bitwarden-portal/commit/bbbcb041419b8bad23cd99edd7c2c3bce3787069))


### Miscellaneous Chores

* **deps:** update dependency @koa/router to v16 ([#48](https://github.com/baragoon/bitwarden-portal/issues/48)) ([9136da8](https://github.com/baragoon/bitwarden-portal/commit/9136da8bf3b7c6cf590e27122dd174f3b17bb5ca))
* **deps:** update dependency node-forge to v1.5.0 ([#49](https://github.com/baragoon/bitwarden-portal/issues/49)) ([2ba0279](https://github.com/baragoon/bitwarden-portal/commit/2ba027920a5213c8c08ccb5d04d3fbcba2c20e1a))
* **deps:** update dependency papaparse to v5.7.2 ([#47](https://github.com/baragoon/bitwarden-portal/issues/47)) ([f8223a6](https://github.com/baragoon/bitwarden-portal/commit/f8223a68a3b35e11460cd735c60cbee2ab670770))

## [1.1.2](https://github.com/baragoon/bitwarden-portal/compare/v1.1.1...v1.1.2) (2026-12-27)


### Bug Fixes

* add issues:write permission to release-please workflow ([4ae29b7](https://github.com/baragoon/bitwarden-portal/commit/4ae29b7c817e2c383ff4c88033af63be22ad500d))
* add issues:write permission to tagged-release job ([9a935cf](https://github.com/baragoon/bitwarden-portal/commit/9a935cff48b4f9c837d2774e3455c606412584e9))
* allow renovate rescan to fail gracefully ([a3d2b18](https://github.com/baragoon/bitwarden-portal/commit/a3d2b18eaa09754a3ddb2dece88a322c6561595b))
* allow renovate trigger to continue on error ([21f9592](https://github.com/baragoon/bitwarden-portal/commit/21f9592e8837f2df8cade50763e0523efc4601a9))
* allow renovate trigger to continue on error ([3b8ca75](https://github.com/baragoon/bitwarden-portal/commit/3b8ca756364a3d606653d3787d5dafe60c8f0679))
* **deps:** update dependency @bitwarden/cli to v2026.11.2 ([#40](https://github.com/baragoon/bitwarden-portal/issues/40)) ([c947621](https://github.com/baragoon/bitwarden-portal/commit/c947621c73b95c1bbe33e280e1bb3722e4d5d43e))
* explicitly specify repository for app token scope ([2d7fd63](https://github.com/baragoon/bitwarden-portal/commit/2d7fd633c2230087ddb167a4e7ed5b4381cba9cf))
* rely on inherited permissions from release-please workflow ([5298df1](https://github.com/baragoon/bitwarden-portal/commit/5298df13940f423485452d34e0463f25fa398f85))
* remove problematic renovate trigger step ([3dcb25c](https://github.com/baragoon/bitwarden-portal/commit/3dcb25c97f6f7b399a717690732f367bad6185c5))
* simplify renovate trigger with better error handling ([9771f41](https://github.com/baragoon/bitwarden-portal/commit/9771f410e846b56bf5488ae61825d5000059904e))
* update release-please configuration and add manifest file ([c03c327](https://github.com/baragoon/bitwarden-portal/commit/c03c327f7a834b26ebd321332c9dbb692f4fab8f))
* upgrade Alpine packages during image build ([a507926](https://github.com/baragoon/bitwarden-portal/commit/a5079263b7f98441341a4ea069a3c992e6c39549))
* use app token for renovate rescan again ([629f2a2](https://github.com/baragoon/bitwarden-portal/commit/629f2a288c4628dd0e8374338f07045c624a6e5e))
* use github app token for renovate issue updates ([ef5b65e](https://github.com/baragoon/bitwarden-portal/commit/ef5b65e53dc1e802dd5206d788840b3a63cfa9bb))
* use GITHUB_TOKEN directly for renovate trigger ([a4619d5](https://github.com/baragoon/bitwarden-portal/commit/a4619d5cc42484ede764aa5154831dfa431b759d))
* use GITHUB_TOKEN for renovate rescan, handle errors gracefully ([d8d5548](https://github.com/baragoon/bitwarden-portal/commit/d8d5548147c0f658102becfeef7b504053c1dc49))


### Miscellaneous Chores

* add Scan Docker image with Trivy ([e4dc2c4](https://github.com/baragoon/bitwarden-portal/commit/e4dc2c40fe259e3fbd232be74836429936c08af2))
* **deps:** lock file maintenance ([#37](https://github.com/baragoon/bitwarden-portal/issues/37)) ([c96c00c](https://github.com/baragoon/bitwarden-portal/commit/c96c00c9a4b7bffac53d86b99728b14c73df502f))
* **deps:** lock file maintenance ([#44](https://github.com/baragoon/bitwarden-portal/issues/44)) ([dd00424](https://github.com/baragoon/bitwarden-portal/commit/dd004249c448273218d589ba382ba7bfd9114baf))
* **deps:** update actions/create-github-app-token action to v3.5.0 ([#41](https://github.com/baragoon/bitwarden-portal/issues/41)) ([806a732](https://github.com/baragoon/bitwarden-portal/commit/806a732254b8b6e790c67a609ab59fa434026b4c))
* **deps:** update dependency baragoon/bitwarden-portal to v1.1.1 ([faaac9b](https://github.com/baragoon/bitwarden-portal/commit/faaac9b300285e68b87f27a14dd4ca7298e1c7f2))
* **deps:** update dependency node-forge to v1.4.5 ([#38](https://github.com/baragoon/bitwarden-portal/issues/38)) ([dea80d3](https://github.com/baragoon/bitwarden-portal/commit/dea80d3b9df8a75356dceb9d2ba56ce8aad6b3ef))
* **deps:** update googleapis/release-please-action action to v5.0.4 ([#39](https://github.com/baragoon/bitwarden-portal/issues/39)) ([bffae03](https://github.com/baragoon/bitwarden-portal/commit/bffae03ddfb5629b66fe79094b384a6db2b724a8))
* **deps:** update node.js to v26.15.1-alpine3.25 ([#42](https://github.com/baragoon/bitwarden-portal/issues/42)) ([feb09ed](https://github.com/baragoon/bitwarden-portal/commit/feb09ed9874e8392e8cfc65cadca92635308df3f))
* prevent release-please duplicate runs by ignoring changelog updates ([1ae664f](https://github.com/baragoon/bitwarden-portal/commit/1ae664ffab431edb73c56187f16d771203195ce2))

## [1.1.1](https://github.com/baragoon/bitwarden-portal/compare/v1.1.0...v1.1.1) (2026-11-28)


### Bug Fixes

* **deps:** update dependency @bitwarden/cli to v2026.11.1 ([#34](https://github.com/baragoon/bitwarden-portal/issues/34)) ([5553cd2](https://github.com/baragoon/bitwarden-portal/commit/5553cd2e826866540d8fead2b9e9ac17eb238e1f))
* update syntax for accessing outputs in release workflows ([1428300](https://github.com/baragoon/bitwarden-portal/commit/1428300a49e9b1b0c24c7b326737a1ce0f43138a))

## [1.1.0](https://github.com/baragoon/bitwarden-portal/compare/v1.0.7...v1.1.0) (2026-11-23)


### Features

* Add semantic commits to Renovate configuration ([aacdc29](https://github.com/baragoon/bitwarden-portal/commit/aacdc2970a0f4fcc1311aaec473cf3e4bec6f2ad))


### Bug Fixes

* **deps:** update dependency @bitwarden/cli to v2026.11.0 ([5a4f96a](https://github.com/baragoon/bitwarden-portal/commit/5a4f96aa4ba4cd1475a907ac6627c89595c16a59))
* **deps:** update dependency @bitwarden/cli to v2026.11.0 ([325e188](https://github.com/baragoon/bitwarden-portal/commit/325e18872cfd0cc99dfa7d43fe2334fa6951a7eb))
