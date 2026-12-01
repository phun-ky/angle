# Changelog

## [1.0.71](https://github.com/phun-ky/angle/compare/1.0.70...1.0.71) (2026-12-01)

### Tasks

* 🤖 add the missing rollup android-x64 entry to the lockfile ([b02a0aa](https://github.com/phun-ky/angle/commit/b02a0aabfb46993d6e4d17df152ea5158e03973e))
* 🤖 bump the minor-and-patch group across 1 directory with 3 updates ([69ac588](https://github.com/phun-ky/angle/commit/69ac58818276b122c98d52678a0c092155b674d6))
* 🤖 bump the minor-and-patch group across 1 directory with 7 updates ([e7a4baa](https://github.com/phun-ky/angle/commit/e7a4baa7c3f5b80f6171a06cee712aab8b07ecfd))
* 🤖 bump the minor-and-patch group with 2 updates ([46bd8c8](https://github.com/phun-ky/angle/commit/46bd8c8106de800b4b9c5f4813ccf2dd7bbf2e44))
* 🤖 bump the minor-and-patch group with 2 updates ([477367c](https://github.com/phun-ky/angle/commit/477367c140784728c9af6d591a40aac6513d3ccd))
* 🤖 clear dependency advisories flagged by Scorecard ([2a14cc9](https://github.com/phun-ky/angle/commit/2a14cc9046d2f1f72768a9a126b559f1e259ca73))
* 🤖 hold Dependabot updates for two weeks ([07db6df](https://github.com/phun-ky/angle/commit/07db6df6745d2c33901db2cb147f5a763c201be3))
* 🤖 only ignore advisories present in the lockfile ([bedea91](https://github.com/phun-ky/angle/commit/bedea91355560a6a290e82f2c354683216f6ba2e))

### Documentation

* ✏️ README: drop the Ukraine note ([645f577](https://github.com/phun-ky/angle/commit/645f577919f34af531338c1076ff789f66799e3d))

### Bug

* **deps:** update cross-spawn to 7.1.2 for GHSA-ghv9-86vm-4v8m ([9ee6cb2](https://github.com/phun-ky/angle/commit/9ee6cb26e466c2f55221a6503b531a9558886214))

## [1.0.70](https://github.com/phun-ky/angle/compare/1.0.69...1.0.70) (2026-10-25)

### Tasks

* 🤖 check the format of JSON and YAML files ([35d0c00](https://github.com/phun-ky/angle/commit/35d0c001beb38558a67a726965ed3fcb1e3135bc)), closes [#143](https://github.com/phun-ky/angle/issues/143)
* 🤖 override undici under release-it ([67adf45](https://github.com/phun-ky/angle/commit/67adf45d62165b024240e921fa24ae73f33225ce)), closes [#151](https://github.com/phun-ky/angle/issues/151)

### Documentation

* ✏️ assurance case, architecture and VEX statements ([8ee6f5b](https://github.com/phun-ky/angle/commit/8ee6f5b59c7675993b759b7c33fc81c4ea45d354)), references [#149](https://github.com/phun-ky/angle/issues/149) [#113](https://github.com/phun-ky/angle/issues/113)
* ✏️ documentation site at phun-ky.net/angle ([2ce77e7](https://github.com/phun-ky/angle/commit/2ce77e722e1555c8eb83363f5e85adb759479d21)), references [#117](https://github.com/phun-ky/angle/issues/117)
* ✏️ OpenSSF Best Practices answers for silver and OSPS Baseline ([75a5c9b](https://github.com/phun-ky/angle/commit/75a5c9bc6a92b250d81bb6c98ff34498a4d921a7)), references [#113](https://github.com/phun-ky/angle/issues/113)
* ✏️ point the docs links at the documentation site ([f7c86ac](https://github.com/phun-ky/angle/commit/f7c86ac28b493b6b6506ad4b7ca881655b13f7aa)), closes [#117](https://github.com/phun-ky/angle/issues/117)
* ✏️ remove the documentation site ([26e9ebd](https://github.com/phun-ky/angle/commit/26e9ebddcbf2d3baeb27fbf0a11cffe1d0697f9f)), references [#117](https://github.com/phun-ky/angle/issues/117)

### Bug

* 🐛 keep normalized angles below 360 and never -0 ([dc32393](https://github.com/phun-ky/angle/commit/dc32393bd7d4417d2a1443a109223fb69cb3781d)), closes [#149](https://github.com/phun-ky/angle/issues/149)

## [1.0.69](https://github.com/phun-ky/angle/compare/1.0.68...1.0.69) (2026-10-23)

### Bug

* 🐛 make the browser ES module example work again ([3331a56](https://github.com/phun-ky/angle/commit/3331a563aa6cb5e5eca9f7e347e4a8625595da80)), closes [#145](https://github.com/phun-ky/angle/issues/145)

## [1.0.68](https://github.com/phun-ky/angle/compare/1.0.67...1.0.68) (2026-10-23)

### Tasks

* 🤖 sign off every commit with a DCO hook ([b372298](https://github.com/phun-ky/angle/commit/b3722984ec8e059a3ab4e130ee5bf0aadb2e6df2)), references [#111](https://github.com/phun-ky/angle/issues/111)
* 🤖 type-check in strict mode ([fe88034](https://github.com/phun-ky/angle/commit/fe880340439411e83d8903abccbf84bb0a331c52)), references [#113](https://github.com/phun-ky/angle/issues/113)

### Documentation

* ✏️ governance, roadmap and contributing guide ([b31a737](https://github.com/phun-ky/angle/commit/b31a73780e6c5198b62cbef646e842cc1413d14d)), references [#113](https://github.com/phun-ky/angle/issues/113)
* ✏️ OpenSSF Best Practices answers for the passing level ([2b98c4c](https://github.com/phun-ky/angle/commit/2b98c4c0213da822f2ec43fe35ee4dacacdfec3d)), closes [#113](https://github.com/phun-ky/angle/issues/113)
* ✏️ say that CodeQL results block merging ([e778f92](https://github.com/phun-ky/angle/commit/e778f926462f274b9adaf3d4c3fca27d3e688542)), closes [#111](https://github.com/phun-ky/angle/issues/111)
* ✏️ security policy and security insights ([59aafb2](https://github.com/phun-ky/angle/commit/59aafb207359347539a12a80ba069dadfdccec74)), closes [#112](https://github.com/phun-ky/angle/issues/112)
* ✏️ the rule against bundling runtime dependencies ([002e228](https://github.com/phun-ky/angle/commit/002e228ef9f7223204e0ce89a99e029172189bb5)), references [#139](https://github.com/phun-ky/angle/issues/139)

### Bug

* 🐛 declare @phun-ky/typeof as a runtime dependency ([fc3d9cc](https://github.com/phun-ky/angle/commit/fc3d9cc8919a608be65ab788e71f9ca54c2459f7)), closes [#139](https://github.com/phun-ky/angle/issues/139)

## [1.0.67](https://github.com/phun-ky/angle/compare/1.0.66...1.0.67) (2026-10-23)

### Tasks

* 🤖 remove unused dev dependencies and clear dev vulnerabilities ([7690172](https://github.com/phun-ky/angle/commit/769017202ea9e798febc516fe24c51ac9ec2ee77)), references [#109](https://github.com/phun-ky/angle/issues/109)
* 🤖 split Dependabot majors and add the Actions ecosystem ([8baaddf](https://github.com/phun-ky/angle/commit/8baaddfdee085b28340aa38ab2713b7b1c21a71f)), closes [#108](https://github.com/phun-ky/angle/issues/108), references [#101](https://github.com/phun-ky/angle/issues/101)

### Bug

* 🐛 drop the npm version requirement ([e8407da](https://github.com/phun-ky/angle/commit/e8407da9904c52b38a4016c309befbbac9b681f3)), closes [#109](https://github.com/phun-ky/angle/issues/109)

## [1.0.66](https://github.com/phun-ky/angle/compare/1.0.65...1.0.66) (2026-10-23)

### Documentation

* ✏️ fix the published README ([eae4a9c](https://github.com/phun-ky/angle/commit/eae4a9c41d71c8fe78a00a2f8bc3400a398e5066)), closes [#103](https://github.com/phun-ky/angle/issues/103)

## [1.0.65](https://github.com/phun-ky/angle/compare/1.0.64...1.0.65) (2026-10-23)

### Bug

* 🐛 make the package work in Node, bundlers, browsers and TypeScript ([66e799f](https://github.com/phun-ky/angle/commit/66e799f4978e1c80c1295161970857518c64b185)), closes [#102](https://github.com/phun-ky/angle/issues/102)

## [1.0.64](https://github.com/phun-ky/angle/compare/1.0.63...1.0.64) (2026-08-08)

### Tasks

* 🤖 bump the minor-and-patch group across 1 directory with 6 updates ([7e8fe92](https://github.com/phun-ky/angle/commit/7e8fe92587a1ba9d60e43e36480663a1f6f329d7))

## [1.0.63](https://github.com/phun-ky/angle/compare/1.0.62...1.0.63) (2026-07-12)

### Tasks

* 🤖 bump the minor-and-patch group across 1 directory with 8 updates ([ab552cd](https://github.com/phun-ky/angle/commit/ab552cd80922eab845ebb43498d0e7e6a08c5c5a))

## [1.0.62](https://github.com/phun-ky/angle/compare/1.0.61...1.0.62) (2026-06-04)

### Tasks

* 🤖 bump the minor-and-patch group with 7 updates ([26972a0](https://github.com/phun-ky/angle/commit/26972a0d485a9aa89fa52f5edadc1523615a09c7))

## [1.0.61](https://github.com/phun-ky/angle/compare/1.0.60...1.0.61) (2026-05-26)

### Tasks

* 🤖 bump the minor-and-patch group with 3 updates ([3d28c3c](https://github.com/phun-ky/angle/commit/3d28c3cae262e1a1a79a6512d5ca2e14695d3fbc))

## [1.0.60](https://github.com/phun-ky/angle/compare/1.0.59...1.0.60) (2026-05-19)

### Tasks

* 🤖 Audit ([d42e9f3](https://github.com/phun-ky/angle/commit/d42e9f32e3ca46c00c0392cb600a518cb21be498))
* 🤖 bump the major-updates group across 1 directory with 2 updates ([7e0044c](https://github.com/phun-ky/angle/commit/7e0044c62decfef0292313f94848e0b576658065))
* 🤖 Update eslint ([e3fc9a5](https://github.com/phun-ky/angle/commit/e3fc9a5c623596f09c1d881d3af5d152461680eb))

## [1.0.59](https://github.com/phun-ky/angle/compare/1.0.58...1.0.59) (2026-05-19)

### Tasks

* 🤖 bump the minor-and-patch group with 3 updates ([07b40e1](https://github.com/phun-ky/angle/commit/07b40e11b4772fd8b0adc35a4e672c81d5da0739))

## [1.0.58](https://github.com/phun-ky/angle/compare/1.0.57...1.0.58) (2026-05-13)

### Tasks

* 🤖 bump the minor-and-patch group across 1 directory with 5 updates ([8318cf4](https://github.com/phun-ky/angle/commit/8318cf4c098acc4564aac030cd34ed9bfb2a3744))

## [1.0.57](https://github.com/phun-ky/angle/compare/1.0.56...1.0.57) (2026-04-27)

### Tasks

* 🤖 bump the major-updates group across 1 directory with 2 updates ([fd0df89](https://github.com/phun-ky/angle/commit/fd0df8932a5f14892ff4e3cc05fd1134ac81975d))
* 🤖 Fix deps ([8e7b053](https://github.com/phun-ky/angle/commit/8e7b0539702c9d6ce712e0e833eb7e345dd7ce77))

## [1.0.56](https://github.com/phun-ky/angle/compare/1.0.55...1.0.56) (2026-03-26)

### Tasks

* 🤖 bump the minor-and-patch group with 7 updates ([148aeed](https://github.com/phun-ky/angle/commit/148aeed993ff1e4260374ebd984eb153e2ed5c9e))

## [1.0.55](https://github.com/phun-ky/angle/compare/1.0.54...1.0.55) (2026-03-17)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([8574295](https://github.com/phun-ky/angle/commit/85742957ca0530dadf6095b072643f415fe34e3e))

## [1.0.54](https://github.com/phun-ky/angle/compare/1.0.53...1.0.54) (2026-03-17)

### Tasks

* 🤖 bump the major-updates group with 2 updates ([f23258b](https://github.com/phun-ky/angle/commit/f23258b4aa38e26216928384292e2d4f18c3889e))

## [1.0.53](https://github.com/phun-ky/angle/compare/1.0.52...1.0.53) (2026-03-10)

### Tasks

* 🤖 bump @rollup/plugin-terser in the major-updates group ([aabdb6b](https://github.com/phun-ky/angle/commit/aabdb6bfdd05f51bea84476a65474f4f913577ab))

## [1.0.52](https://github.com/phun-ky/angle/compare/1.0.51...1.0.52) (2026-03-10)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([04b22fe](https://github.com/phun-ky/angle/commit/04b22fef901f13786b7349b05cb76c785443d1c9))

## [1.0.51](https://github.com/phun-ky/angle/compare/1.0.50...1.0.51) (2026-03-03)

### Tasks

* 🤖 bump the minor-and-patch group with 4 updates ([fc9afef](https://github.com/phun-ky/angle/commit/fc9afef32eb36d4e3e32d82e17535b15c8b2cad5))

## [1.0.50](https://github.com/phun-ky/angle/compare/1.0.49...1.0.50) (2026-02-24)

### Tasks

* 🤖 bump putout from 41.25.1 to 42.0.15 in the major-updates group ([b6d1464](https://github.com/phun-ky/angle/commit/b6d1464da3c5776a879e153e9823bf9be9baefd0))

## [1.0.49](https://github.com/phun-ky/angle/compare/1.0.48...1.0.49) (2026-02-24)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([ebdbfd0](https://github.com/phun-ky/angle/commit/ebdbfd08e1043a6d3459a75f133dee7766b076d4))

## [1.0.48](https://github.com/phun-ky/angle/compare/1.0.47...1.0.48) (2026-02-17)

### Tasks

* 🤖 bump the minor-and-patch group with 16 updates ([9c44e29](https://github.com/phun-ky/angle/commit/9c44e29f32db9a54ffdf2447c807a7c4e4fc3ba4))

## [1.0.47](///compare/1.0.46...1.0.47) (2026-02-12)

## [1.0.46](///compare/1.0.45...1.0.46) (2025-11-25)

## [1.0.45](///compare/1.0.44...1.0.45) (2025-11-18)

## [1.0.44](https://github.com/phun-ky/angle/compare/1.0.43...1.0.44) (2025-11-18)

### Tasks

* 🤖 bump glob from 11.0.3 to 12.0.0 in the major-updates group ([eeedeb5](https://github.com/phun-ky/angle/commit/eeedeb585bd761b942534a159f621d42b2e1759b))

## [1.0.43](https://github.com/phun-ky/angle/compare/1.0.42...1.0.43) (2025-11-13)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([312e355](https://github.com/phun-ky/angle/commit/312e3554e020a3c22a41fc4148761653fed8d0a3))

## [1.0.42](https://github.com/phun-ky/angle/compare/1.0.41...1.0.42) (2025-11-03)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([1aa51ba](https://github.com/phun-ky/angle/commit/1aa51ba9d66045621c9e179108721bc5bd6feccf))

## [1.0.41](https://github.com/phun-ky/angle/compare/1.0.40...1.0.41) (2025-10-28)

### Tasks

* 🤖 bump the minor-and-patch group with 2 updates ([e0a8985](https://github.com/phun-ky/angle/commit/e0a8985a700df1f0f2c8a93bb7a2dab7f1c13b7a))

## [1.0.40](https://github.com/phun-ky/angle/compare/1.0.39...1.0.40) (2025-10-20)

### Tasks

* 🤖 bump the minor-and-patch group with 8 updates ([77eb8a3](https://github.com/phun-ky/angle/commit/77eb8a3e78e3ca0b068e3561145b124a89ab60a5))

## [1.0.39](https://github.com/phun-ky/angle/compare/1.0.38...1.0.39) (2025-10-14)

### Tasks

* 🤖 bump the minor-and-patch group with 7 updates ([6f47aac](https://github.com/phun-ky/angle/commit/6f47aacee5a8e3fcd59e19094bfcf0713a675196))

## [1.0.38](https://github.com/phun-ky/angle/compare/1.0.37...1.0.38) (2025-10-07)

### Tasks

* 🤖 bump the minor-and-patch group with 7 updates ([9ad4b6e](https://github.com/phun-ky/angle/commit/9ad4b6eccebcc1509d98940d27cf159ce309679d))

## [1.0.37](https://github.com/phun-ky/angle/compare/1.0.36...1.0.37) (2025-09-30)

### Tasks

* 🤖 bump the minor-and-patch group across 1 directory with 5 updates ([5bc91da](https://github.com/phun-ky/angle/commit/5bc91dab0254eafda70a55a1d3d7b330e35b1eaf))

## [1.0.36](https://github.com/phun-ky/angle/compare/1.0.35...1.0.36) (2025-09-30)

### Tasks

* 🤖 bump the major-updates group with 2 updates ([a30559c](https://github.com/phun-ky/angle/commit/a30559ca1ee30baf81ee9856f0b897a2d306c425))

## [1.0.35](https://github.com/phun-ky/angle/compare/1.0.34...1.0.35) (2025-09-23)

### Tasks

* 🤖 bump the minor-and-patch group with 10 updates ([4ad380c](https://github.com/phun-ky/angle/commit/4ad380cf26f87b6ad5fc8e08665db5bed27bb586))

## [1.0.34](https://github.com/phun-ky/angle/compare/1.0.33...1.0.34) (2025-09-15)

### Tasks

* 🤖 bump the minor-and-patch group across 1 directory with 6 updates ([0a84e02](https://github.com/phun-ky/angle/commit/0a84e024faaeb9dc0e4dd006a57d3565c7ecdef1))

## [1.0.33](https://github.com/phun-ky/angle/compare/1.0.32...1.0.33) (2025-09-09)

### Tasks

* 🤖 bump @phun-ky/typeof in the major-updates group ([20521b6](https://github.com/phun-ky/angle/commit/20521b65db6495466ddf83d51d2a02bb785c89da))

## [1.0.32](https://github.com/phun-ky/angle/compare/1.0.31...1.0.32) (2025-09-02)

### Tasks

* 🤖 bump the minor-and-patch group with 6 updates ([75b4cde](https://github.com/phun-ky/angle/commit/75b4cdeb22e67912061c51d91a858c88201864c7))

## [1.0.31](https://github.com/phun-ky/angle/compare/1.0.30...1.0.31) (2025-08-26)

### Tasks

* 🤖 bump the minor-and-patch group with 9 updates ([347e83f](https://github.com/phun-ky/angle/commit/347e83f794b318583fe1bc2a460fa63df4f6b224))

## [1.0.30](https://github.com/phun-ky/angle/compare/1.0.29...1.0.30) (2025-08-19)

### Tasks

* 🤖 bump the minor-and-patch group with 9 updates ([f57dcd0](https://github.com/phun-ky/angle/commit/f57dcd052339fc6e1f56e3418dce173c9d5efdee))

## [1.0.29](https://github.com/phun-ky/angle/compare/1.0.28...1.0.29) (2025-08-12)

### Tasks

* 🤖 bump the minor-and-patch group with 7 updates ([7a3a8f4](https://github.com/phun-ky/angle/commit/7a3a8f4691d2de2eca6fd16839376a386b5e6e39))

## [1.0.28](https://github.com/phun-ky/angle/compare/1.0.27...1.0.28) (2025-08-05)

### Tasks

* 🤖 bump the minor-and-patch group with 13 updates ([862af04](https://github.com/phun-ky/angle/commit/862af04d30407024c27fa88b4a118274706fb536))

## [1.0.27](https://github.com/phun-ky/angle/compare/1.0.26...1.0.27) (2025-07-22)

### Tasks

* 🤖 bump the minor-and-patch group with 8 updates ([1a0e45e](https://github.com/phun-ky/angle/commit/1a0e45eca5dc1aaa603a754e872a6cb9a7f2b1e7))

## [1.0.26](https://github.com/phun-ky/angle/compare/1.0.25...1.0.26) (2025-07-20)

### Tasks

* 🤖 bump the minor-and-patch group across 1 directory with 10 updates ([0d516d8](https://github.com/phun-ky/angle/commit/0d516d81d56d8b1899d8a40ef5bd32288dc836f8))

## [1.0.25](https://github.com/phun-ky/angle/compare/1.0.24...1.0.25) (2025-06-24)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([13b974e](https://github.com/phun-ky/angle/commit/13b974e1d3e21516473f09d3cdb5387e9efc0f56))

## [1.0.24](https://github.com/phun-ky/angle/compare/1.0.23...1.0.24) (2025-06-24)

### Tasks

* 🤖 bump @stylistic/eslint-plugin in the major-updates group ([dfbb96c](https://github.com/phun-ky/angle/commit/dfbb96c3c7ce1615c86f53227bc8988a107320a4))

## [1.0.23](https://github.com/phun-ky/angle/compare/1.0.22...1.0.23) (2025-06-17)

### Tasks

* 🤖 bump @types/node in the major-updates group ([d2a758d](https://github.com/phun-ky/angle/commit/d2a758d149613ee7a274b084af55cb10fae9b6b0))

## [1.0.22](https://github.com/phun-ky/angle/compare/1.0.21...1.0.22) (2025-06-17)

### Tasks

* 🤖 bump the minor-and-patch group with 7 updates ([3a919af](https://github.com/phun-ky/angle/commit/3a919af2d14eadbc105a52de734b0874f0ee79e0))

## [1.0.21](https://github.com/phun-ky/angle/compare/1.0.20...1.0.21) (2025-06-09)

### Tasks

* 🤖 bump the minor-and-patch group with 3 updates ([ad90361](https://github.com/phun-ky/angle/commit/ad90361ca655579056647f6b07beea3e16a8527e))

## [1.0.20](https://github.com/phun-ky/angle/compare/1.0.19...1.0.20) (2025-06-02)

### Tasks

* 🤖 bump the minor-and-patch group with 8 updates ([e4eee25](https://github.com/phun-ky/angle/commit/e4eee25fe1e2849b3c494e77b424738d5552efdf))

## [1.0.19](https://github.com/phun-ky/angle/compare/1.0.18...1.0.19) (2025-05-27)

### Tasks

* 🤖 bump the minor-and-patch group with 2 updates ([c86f833](https://github.com/phun-ky/angle/commit/c86f83339087783b90530c44ad993520710184c4))

## [1.0.18](https://github.com/phun-ky/angle/compare/1.0.17...1.0.18) (2025-05-26)

### Tasks

* 🤖 bump the minor-and-patch group with 7 updates ([d4ea234](https://github.com/phun-ky/angle/commit/d4ea234fe00a2824fd6c2e8892352066ba85cf29))

## [1.0.17](https://github.com/phun-ky/angle/compare/1.0.16...1.0.17) (2025-05-20)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([9a67063](https://github.com/phun-ky/angle/commit/9a6706336c1f9658cbce0326af30ec7d31437f3d))

## [1.0.16](https://github.com/phun-ky/angle/compare/1.0.15...1.0.16) (2025-05-13)

### Tasks

* 🤖 bump the minor-and-patch group with 6 updates ([6d463ba](https://github.com/phun-ky/angle/commit/6d463bae143edc2015a04092b6c0c8f10b243b17))

### Bug

* 🐛 Labels ([ce64474](https://github.com/phun-ky/angle/commit/ce64474be2b1197144ff63211f45103fc6604400))

## [1.0.15](https://github.com/phun-ky/angle/compare/1.0.14...1.0.15) (2025-05-06)

### Tasks

* 🤖 Use new dep for eslint-config ([95f111f](https://github.com/phun-ky/angle/commit/95f111f15a3a5d11d5b046100d7f4c03f314d3d7))

## [1.0.14](https://github.com/phun-ky/angle/compare/1.0.13...1.0.14) (2025-05-05)

### Tasks

* 🤖 bump the minor-and-patch group with 4 updates ([536ce7b](https://github.com/phun-ky/angle/commit/536ce7bd8a730c090d2e680733fdfcbe862164b7))

## [1.0.13](https://github.com/phun-ky/angle/compare/1.0.12...1.0.13) (2025-05-04)

### Tasks

* 🤖 Add `@phun-ky/eslint-config` and redude deps ([3d70812](https://github.com/phun-ky/angle/commit/3d70812cf02afba2bb52b268ca03b5eebbe714d7))

## [1.0.12](https://github.com/phun-ky/angle/compare/1.0.11...1.0.12) (2025-05-04)

### Tasks

* 🤖 update `@phun-ky/typeof` ([42badae](https://github.com/phun-ky/angle/commit/42badae0b3856042f069cef2237e9ad8350ea0ad))

### Documentation

* ✏️ Update description ([b769c68](https://github.com/phun-ky/angle/commit/b769c68ed257d0f484845adea3d260c153b96bd1))

## [1.0.11](https://github.com/phun-ky/angle/compare/1.0.10...1.0.11) (2025-04-29)

### Tasks

* 🤖 bump typedoc-plugin-remark in the major-updates group ([bb6dfaf](https://github.com/phun-ky/angle/commit/bb6dfaf1a77b7505b9377c00260c349a3a7c7b6b))

## [1.0.10](https://github.com/phun-ky/angle/compare/1.0.9...1.0.10) (2025-04-29)

### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([d130f7c](https://github.com/phun-ky/angle/commit/d130f7c2f0ff73f85b75eb76f12c5f9f7a2d3209))

## [1.0.9](https://github.com/phun-ky/angle/compare/1.0.8...1.0.9) (2025-04-22)

### Tasks

* 🤖 bump the major-updates group with 2 updates ([05da224](https://github.com/phun-ky/angle/commit/05da224064e59383ec5607f9db973443d6f48372))

## [1.0.8](https://github.com/phun-ky/angle/compare/1.0.7...1.0.8) (2025-04-21)

### Tasks

* 🤖 bump the minor-and-patch group with 19 updates ([6078551](https://github.com/phun-ky/angle/commit/6078551f3a6b17d5577cc6e9e6d9a5083db2b877))

## [1.0.7](https://github.com/phun-ky/angle/compare/1.0.6...1.0.7) (2025-04-15)

### Tasks

* 🤖 bump the major-updates group across 1 directory with 11 updates ([b7919c7](https://github.com/phun-ky/angle/commit/b7919c79766a8f5ca192f26820f845fdc2abe1ee))

## [1.0.6](https://github.com/phun-ky/angle/compare/1.0.5...1.0.6) (2025-03-03)


### Tasks

* 🤖 bump the minor-and-patch group with 6 updates ([1318628](https://github.com/phun-ky/angle/commit/1318628ac91e1c9055d5f7b18216a636b5377b11))

## [1.0.5](https://github.com/phun-ky/angle/compare/1.0.4...1.0.5) (2025-02-26)


### Tasks

* 🤖 Fix markdown lint and format ([6cded83](https://github.com/phun-ky/angle/commit/6cded839ecc355d2f87acb8addd57694520c1bbd))
* 🤖 Use correct action version ([1d7ede4](https://github.com/phun-ky/angle/commit/1d7ede46782d38b74c1c49a743518c138404cbf5))


### Documentation

* ✏️ Add output ([929353c](https://github.com/phun-ky/angle/commit/929353c0225ff7450d39e0bd4452595ba889a019))

## [1.0.4](https://github.com/phun-ky/angle/compare/1.0.3...1.0.4) (2025-02-25)


### Tasks

* 🤖 Upgrade to `eslint@v9` ([a244e24](https://github.com/phun-ky/angle/commit/a244e2409178cabd8466ba89971ccf750c1f097e))


### Bug

* 🐛 Use correct script name. ([3ad5d69](https://github.com/phun-ky/angle/commit/3ad5d694bec5d3014ac8f6182360dfc9bf7fcd8c)), closes [#19](https://github.com/phun-ky/angle/issues/19)

## [1.0.3](https://github.com/phun-ky/angle/compare/1.0.2...1.0.3) (2025-02-18)


### Tasks

* 🤖 bump the minor-and-patch group with 5 updates ([0d7f10a](https://github.com/phun-ky/angle/commit/0d7f10a1b998301f954af8b72cd51780d6d09843))

## [1.0.2](https://github.com/phun-ky/angle/compare/1.0.1...1.0.2) (2025-02-11)


### Tasks

* 🤖 bump the minor-and-patch group across 1 directory with 12 updates ([3e9fbba](https://github.com/phun-ky/angle/commit/3e9fbba084e718e755d2db2939b93d64843c5e43))

## 1.0.1 (2024-11-22)


### Tasks

* 🤖 Initial commit ([de6e8f4](https://github.com/phun-ky/angle/commit/de6e8f433a12e9cbd04788e7f03e1ea07081e0bc))
