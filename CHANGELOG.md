# Changelog

## [0.5.0](https://github.com/unfunco/meta/compare/v0.4.2...v0.5.0) (2027-01-01)


### 🎉 New features

* Add reusable default ruleset ([#43](https://github.com/unfunco/meta/issues/43)) ([15e4278](https://github.com/unfunco/meta/commit/15e42785afee41b0336a0b27bde95f73676cf0b2))


### ⚙️ Continuous integration

* Standardise Dependabot configuration ([#45](https://github.com/unfunco/meta/issues/45)) ([3dd57f1](https://github.com/unfunco/meta/commit/3dd57f1d8645bb0e991e7872d837cb42a9f464b1))

## [0.4.2](https://github.com/unfunco/meta/compare/v0.4.1...v0.4.2) (2026-12-29)


### ⚙️ Continuous integration

* Label PRs on pull_request instead of pull_request_target ([#37](https://github.com/unfunco/meta/issues/37)) ([ead47f1](https://github.com/unfunco/meta/commit/ead47f105d6197be4145a0cea2e9ccf16b778c4c))


### 🧹 Miscellaneous

* Bump actions/setup-go from 7.0.0 to 7.1.0 ([#35](https://github.com/unfunco/meta/issues/35)) ([f7fc3e7](https://github.com/unfunco/meta/commit/f7fc3e7fabfe11cae2dfc1aa482efad3a6dae09e))
* Bump aws-actions/configure-aws-credentials from 6.3.0 to 6.3.1 ([#36](https://github.com/unfunco/meta/issues/36)) ([0210470](https://github.com/unfunco/meta/commit/02104709074b8c91c9bafba509ea16ae2f097ee9))
* Bump aws-actions/configure-aws-credentials from 6.3.1 to 6.3.2 ([#38](https://github.com/unfunco/meta/issues/38)) ([c098772](https://github.com/unfunco/meta/commit/c09877207188ea764566e833dd33819c54521cba))
* Bump aws-actions/configure-aws-credentials from 6.3.2 to 6.3.3 ([#40](https://github.com/unfunco/meta/issues/40)) ([6efaddf](https://github.com/unfunco/meta/commit/6efaddfdb9be7e6e055d3069a5366a4b0e94477d))
* Bump golangci/golangci-lint-action from 9.3.0 to 10.0.0 ([#41](https://github.com/unfunco/meta/issues/41)) ([f39fe9e](https://github.com/unfunco/meta/commit/f39fe9e2d2e744431a3e6f8e953c3a12f00e8692))
* Bump googleapis/release-please-action from 5.0.0 to 5.0.2 ([#39](https://github.com/unfunco/meta/issues/39)) ([cd12c8d](https://github.com/unfunco/meta/commit/cd12c8df379c60b1b6893af1bc9508bbaa99da2e))
* Bump googleapis/release-please-action from 5.0.2 to 5.0.4 ([#42](https://github.com/unfunco/meta/issues/42)) ([ee939ae](https://github.com/unfunco/meta/commit/ee939aecd003a280e6d1c54644f21354501f3ccd))
* Standardise changelog emoji sections ([#33](https://github.com/unfunco/meta/issues/33)) ([eaf2215](https://github.com/unfunco/meta/commit/eaf2215f4860d4b187449bb6b03d2744c58fd163))

## [0.4.1](https://github.com/unfunco/meta/compare/v0.4.0...v0.4.1) (2026-11-08)


### 🐛 Bug fixes

* Match existing labels case-insensitively ([#31](https://github.com/unfunco/meta/issues/31)) ([f36743b](https://github.com/unfunco/meta/commit/f36743b5967617c21b83172df78c530db43c50b1))

## [0.4.0](https://github.com/unfunco/meta/compare/v0.3.0...v0.4.0) (2026-11-08)


### 🎉 New features

* Add a reusable workflow for labelling PRs ([#28](https://github.com/unfunco/meta/issues/28)) ([497bb10](https://github.com/unfunco/meta/commit/497bb10691e0de275bea32c01be8371edadee840))
* Default Lambda builds to no RPC ([#25](https://github.com/unfunco/meta/issues/25)) ([00248d9](https://github.com/unfunco/meta/commit/00248d90a595d83d2e97ae72f5ea8089e570a101))


### 🧹 Miscellaneous

* Bump actions/download-artifact from 8.0.1 to 8.0.2 ([#29](https://github.com/unfunco/meta/issues/29)) ([928086d](https://github.com/unfunco/meta/commit/928086d93e43cd743eb8cd3b5b2de8b4e45e44e6))
* Bump actions/upload-artifact from 7.0.1 to 7.0.2 ([#30](https://github.com/unfunco/meta/issues/30)) ([f570458](https://github.com/unfunco/meta/commit/f5704587e568155d9b3090319011bb2084c4b388))

## [0.3.0](https://github.com/unfunco/meta/compare/v0.2.0...v0.3.0) (2026-09-27)


### 🎉 New features

* Add build ref input and release version output ([#24](https://github.com/unfunco/meta/issues/24)) ([b039b07](https://github.com/unfunco/meta/commit/b039b07965984ad44d18bbd6fca28f399065be2a))
* Add reusable Go Lambda release workflows ([#21](https://github.com/unfunco/meta/issues/21)) ([191db36](https://github.com/unfunco/meta/commit/191db362161c64b36274e668b4322d95b2674dac))


### 🧹 Miscellaneous

* Simplify reusable workflow check names ([#23](https://github.com/unfunco/meta/issues/23)) ([4740d54](https://github.com/unfunco/meta/commit/4740d54c62458f9277198681faf594a738e151c3))

## [0.2.0](https://github.com/unfunco/meta/compare/v0.1.0...v0.2.0) (2026-09-26)


### 🎉 New features

* Add reusable Go build workflow ([#20](https://github.com/unfunco/meta/issues/20)) ([e1dc62f](https://github.com/unfunco/meta/commit/e1dc62f98e1814906af3692d9758e660c6b2525d))
* Configure the Go linter version ([#17](https://github.com/unfunco/meta/issues/17)) ([87dd180](https://github.com/unfunco/meta/commit/87dd180d49ce3eb61596a276dda7c7ca6968a81c))


### 🐛 Bug fixes

* Restrict pull request labelling permissions ([#19](https://github.com/unfunco/meta/issues/19)) ([96d7c2a](https://github.com/unfunco/meta/commit/96d7c2a4d399d3106d2e845906fe2fff9f69cf19))


### 🧹 Miscellaneous

* Correct release workflow naming ([#15](https://github.com/unfunco/meta/issues/15)) ([3ebdbc7](https://github.com/unfunco/meta/commit/3ebdbc710fd2235585d2293447cec54f13d8f307))
* Distinguish release job name ([#16](https://github.com/unfunco/meta/issues/16)) ([a753d23](https://github.com/unfunco/meta/commit/a753d231d8b338a7ed69a5097c45d2bf017ba0dd))
* Lint GitHub Actions workflows ([#18](https://github.com/unfunco/meta/issues/18)) ([a730987](https://github.com/unfunco/meta/commit/a73098721ef68fbaf050182a3e85121fa8a58807))
* Prefix self-managed workflows ([#14](https://github.com/unfunco/meta/issues/14)) ([f139e37](https://github.com/unfunco/meta/commit/f139e379a3e26e153e8ce2c38cafeda9a7805da0))
* Reuse release workflow ([#12](https://github.com/unfunco/meta/issues/12)) ([983d43b](https://github.com/unfunco/meta/commit/983d43b25a00fdd14bd2d8abfd8af57be16c79ca))

## 0.1.0 (2026-09-24)


### 🎉 New features

* Add a workflow to verify Go applications ([#4](https://github.com/unfunco/meta/issues/4)) ([6584508](https://github.com/unfunco/meta/commit/65845084af142c8ba192fcd2e90bc651fd4347bc))
* Add optional Terraform tests ([#9](https://github.com/unfunco/meta/issues/9)) ([80154ea](https://github.com/unfunco/meta/commit/80154eaeae1d18131405850847f76b27490a68f0))
* Default the Terraform version file in verification ([#8](https://github.com/unfunco/meta/issues/8)) ([f3a3baa](https://github.com/unfunco/meta/commit/f3a3baafdbfd41ca8eb9682c9649334eb3f8a510))
* Expand Go verification checks ([#10](https://github.com/unfunco/meta/issues/10)) ([bdb4008](https://github.com/unfunco/meta/commit/bdb4008b3eb556c67679daa1608cffdd9bc38556))


### 🐛 Bug fixes

* Correct the Terraform verification workflow ([#5](https://github.com/unfunco/meta/issues/5)) ([3178561](https://github.com/unfunco/meta/commit/3178561caaae775d90cb71ec6223beeda021f0e2))


### 🧹 Miscellaneous

* Add a workflow for Terraform verification ([#1](https://github.com/unfunco/meta/issues/1)) ([42df375](https://github.com/unfunco/meta/commit/42df375cc1c471d79f3ba7bb8f436e0ca7bfb634))
* Add a workflow to label pull requests ([#3](https://github.com/unfunco/meta/issues/3)) ([8833c4e](https://github.com/unfunco/meta/commit/8833c4eaf7fee7ce44c2d57247288b66670eba5e))
* Add some repository boilerplate ([ac2ec4a](https://github.com/unfunco/meta/commit/ac2ec4a8a75a50d30a8738b9ee2e2a899d8d1446))
* Apply the MIT License ([#2](https://github.com/unfunco/meta/issues/2)) ([389bd69](https://github.com/unfunco/meta/commit/389bd695fd2732fbd4fef69af4f848ec2aee0e3e))
* Automate releases and semantic versioning ([#6](https://github.com/unfunco/meta/issues/6)) ([dc15f9a](https://github.com/unfunco/meta/commit/dc15f9a32fe01b1b7cc44e095ab9e9bdd98bb0b7))
* Initialise the repository ([bcf575d](https://github.com/unfunco/meta/commit/bcf575d375267139504affccf60634c209df0d46))
