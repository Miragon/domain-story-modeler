# Changelog

## [0.4.0](https://github.com/Miragon/domain-story-modeler/compare/v0.3.0...v0.4.0) (2026-12-29)


### ⚠ BREAKING CHANGES

* **modeler:** migrate to egon-core 0.2.0 and EGN v4 ([#5](https://github.com/Miragon/domain-story-modeler/issues/5))

### 🎉 New Features

* **architecture:** enforce boundaries and validate packaged editor ([#34](https://github.com/Miragon/domain-story-modeler/issues/34)) ([9517fba](https://github.com/Miragon/domain-story-modeler/commit/9517fba90e2c4e9b98a731cc5bdf480081cf59e8))
* **modeler:** migrate to egon-core 0.2.0 and EGN v4 ([#5](https://github.com/Miragon/domain-story-modeler/issues/5)) ([4feee0a](https://github.com/Miragon/domain-story-modeler/commit/4feee0a39b92aec56c7ffe27b2275a8270dd5350))


### 🐞 Bug Fixes

* **deps:** drop @azure/msal-node resolution now that @azure/identity requires msal-node ^7.1.0 ([#45](https://github.com/Miragon/domain-story-modeler/issues/45)) ([2f4ccfd](https://github.com/Miragon/domain-story-modeler/commit/2f4ccfd0951732da138572ccff5161faf3fdfd82))
* **deps:** drop form-data resolution now that the lockfile resolves a patched version through jsdom ([#46](https://github.com/Miragon/domain-story-modeler/issues/46)) ([2c94c68](https://github.com/Miragon/domain-story-modeler/commit/2c94c685fcb40a9743fa02c9bdbf73e28d40b005))
* **deps:** drop shell-quote resolution now that the lockfile resolves a patched version through npm-run-all ([#47](https://github.com/Miragon/domain-story-modeler/issues/47)) ([5313dd1](https://github.com/Miragon/domain-story-modeler/commit/5313dd1bb2b805e51efdc4c1b2fd69d91b2db729))
* **deps:** drop tar resolution by refreshing node-gyp to a release that depends on tar 8 ([#48](https://github.com/Miragon/domain-story-modeler/issues/48)) ([3ce9d2b](https://github.com/Miragon/domain-story-modeler/commit/3ce9d2b078558316efa26e6e527c4e310a7ee6e4))
* **deps:** raise dompurify resolution to 3.5.0 to clear GHSA-hrxw-jjj6-2g2j and GHSA-qm7q-q8h9-jg8q ([#49](https://github.com/Miragon/domain-story-modeler/issues/49)) ([43e0f35](https://github.com/Miragon/domain-story-modeler/commit/43e0f3576bfe41b651533aa16af7261aa3f8c712))
* **editor:** flush canvas changes before saving ([#31](https://github.com/Miragon/domain-story-modeler/issues/31)) ([f115110](https://github.com/Miragon/domain-story-modeler/commit/f11511072bc18541f4efb3bba2ea088091bb8de8))
* **icons:** sync custom icons in open buffers ([#32](https://github.com/Miragon/domain-story-modeler/issues/32)) ([41f025e](https://github.com/Miragon/domain-story-modeler/commit/41f025e057f2b5e01b1556396e5e16dddfa66ef9))
* **modeler:** make document synchronization session-safe ([#26](https://github.com/Miragon/domain-story-modeler/issues/26)) ([a50d723](https://github.com/Miragon/domain-story-modeler/commit/a50d7231da2f64ab250927a39270d0f6447061b5))
* **webview:** make lifecycle recovery reliable ([#28](https://github.com/Miragon/domain-story-modeler/issues/28)) ([7db7139](https://github.com/Miragon/domain-story-modeler/commit/7db71399e8f1eee3457bb61486375069fbf30f9c))


### 🔨 Refactoring

* **modeler:** establish flat core and workspace structure ([#22](https://github.com/Miragon/domain-story-modeler/issues/22)) ([2b87472](https://github.com/Miragon/domain-story-modeler/commit/2b8747269aae6355cd666ac5645063fba352d812))
* **plugin:** replace runtime DI with explicit composition ([#23](https://github.com/Miragon/domain-story-modeler/issues/23)) ([b9077fc](https://github.com/Miragon/domain-story-modeler/commit/b9077fcbf6d4fec44a2203dcce5bb04dd9535015))
* **protocol:** introduce stable typed host messages ([#25](https://github.com/Miragon/domain-story-modeler/issues/25)) ([957189e](https://github.com/Miragon/domain-story-modeler/commit/957189ee67801e775aad2d26659bac9b0f78008c))


### 📔 Documentation

* merge the agent instructions into AGENTS.md ([#71](https://github.com/Miragon/domain-story-modeler/issues/71)) ([b04419a](https://github.com/Miragon/domain-story-modeler/commit/b04419aeda7d92832921291f21b900e39963e54d))
* note that external pull requests are not accepted ([#29](https://github.com/Miragon/domain-story-modeler/issues/29)) ([9786679](https://github.com/Miragon/domain-story-modeler/commit/9786679f581bd7cc8482e2aa7f3958dd627eab83))


### 🛠️ Misc

* add CODEOWNERS ([#35](https://github.com/Miragon/domain-story-modeler/issues/35)) ([2d4ddd4](https://github.com/Miragon/domain-story-modeler/commit/2d4ddd4b1975b32132d39ec5ee511efd549a6705))
* add conductor settings ([4f80a5e](https://github.com/Miragon/domain-story-modeler/commit/4f80a5e547a6f9219352b2962f585e1ac57b259c))
* **ci:** align Miragon automation and add Release Please ([#1](https://github.com/Miragon/domain-story-modeler/issues/1)) ([d0999f8](https://github.com/Miragon/domain-story-modeler/commit/d0999f8eec394252101f5781db022e79228d0ee1))
* **ci:** auto-merge dependabot pull requests ([#30](https://github.com/Miragon/domain-story-modeler/issues/30)) ([54f6ba3](https://github.com/Miragon/domain-story-modeler/commit/54f6ba3603ef2179fd688aeccc3789bd4670842f))
* **deps-dev:** bump vite from 6.4.5 to 6.4.6 ([#51](https://github.com/Miragon/domain-story-modeler/issues/51)) ([49e226b](https://github.com/Miragon/domain-story-modeler/commit/49e226bf8be5850afdb8a44c0bd928c113a66f56))
* **deps:** bump @humanfs/node from 0.16.6 to 0.16.8 ([#54](https://github.com/Miragon/domain-story-modeler/issues/54)) ([a0bc756](https://github.com/Miragon/domain-story-modeler/commit/a0bc7565879676ddb86c3cb5ab58a694ee95fa2d))
* **deps:** bump @tootallnate/once from 2.0.0 to 2.0.1 ([#57](https://github.com/Miragon/domain-story-modeler/issues/57)) ([f801153](https://github.com/Miragon/domain-story-modeler/commit/f801153fc47751cac323ae13f6afce15fdd16b2f))
* **deps:** bump brace-expansion from 1.1.11 to 1.1.22 ([#52](https://github.com/Miragon/domain-story-modeler/issues/52)) ([b9abb15](https://github.com/Miragon/domain-story-modeler/commit/b9abb156c9341dff884b5fb13dcb2139a5f1e9a0))
* **deps:** bump fast-uri from 3.0.6 to 3.1.9 ([#53](https://github.com/Miragon/domain-story-modeler/issues/53)) ([9024e82](https://github.com/Miragon/domain-story-modeler/commit/9024e8224725cb725b600d1dc1c0380ca0715733))
* **deps:** bump flatted from 3.3.2 to 3.6.1 ([#59](https://github.com/Miragon/domain-story-modeler/issues/59)) ([6c49d85](https://github.com/Miragon/domain-story-modeler/commit/6c49d85aadf5bdb2cb9786bb0d9755d4ae048e62))
* **deps:** bump js-yaml from 4.1.0 to 4.3.3 ([#55](https://github.com/Miragon/domain-story-modeler/issues/55)) ([b0d59d5](https://github.com/Miragon/domain-story-modeler/commit/b0d59d5eda3d6d1d5437fc7871b3f280085903f0))
* **deps:** bump source-map-js from 1.2.1 to 1.3.0 ([#50](https://github.com/Miragon/domain-story-modeler/issues/50)) ([d01ac15](https://github.com/Miragon/domain-story-modeler/commit/d01ac15dfc75a5bd1a0a4f564050b01da14d1e40))
* **deps:** bump terser from 5.39.0 to 5.51.4 ([#43](https://github.com/Miragon/domain-story-modeler/issues/43)) ([867da83](https://github.com/Miragon/domain-story-modeler/commit/867da8395c1021248136ffb35d3f8ec77011a42c))
* **deps:** bump the github-actions-all group across 1 directory with 2 updates ([#27](https://github.com/Miragon/domain-story-modeler/issues/27)) ([e9b76c8](https://github.com/Miragon/domain-story-modeler/commit/e9b76c8d398b4efde557c162f05daf4ba777419e))
* **deps:** bump the github-actions-all group across 1 directory with 6 updates ([#61](https://github.com/Miragon/domain-story-modeler/issues/61)) ([719c738](https://github.com/Miragon/domain-story-modeler/commit/719c738f420320c964063fe7d159f858fd885d22))
* **deps:** bump the github-actions-all group with 2 updates ([#63](https://github.com/Miragon/domain-story-modeler/issues/63)) ([e21fd4f](https://github.com/Miragon/domain-story-modeler/commit/e21fd4f80163eac72ee834791ea0882619486845))
* **deps:** bump the github-actions-all group with 2 updates ([#70](https://github.com/Miragon/domain-story-modeler/issues/70)) ([4f744ce](https://github.com/Miragon/domain-story-modeler/commit/4f744ced4f8eb34488c6eed56b725fcb1da41bba))
* **deps:** bump the npm-minor-patch group across 1 directory with 10 updates ([#24](https://github.com/Miragon/domain-story-modeler/issues/24)) ([7306b9f](https://github.com/Miragon/domain-story-modeler/commit/7306b9ff34e4c081640ec34ab7a787400a3b8dea))
* **deps:** bump validator from 13.12.0 to 13.15.35 ([#56](https://github.com/Miragon/domain-story-modeler/issues/56)) ([fee09af](https://github.com/Miragon/domain-story-modeler/commit/fee09afcd1669061d59f3b50257421308aa1bfde))
* **deps:** bump vite from 8.3.0 to 8.4.4 ([#62](https://github.com/Miragon/domain-story-modeler/issues/62)) ([e9fa2cf](https://github.com/Miragon/domain-story-modeler/commit/e9fa2cf16d098d61ead4cb826e205deec9427d3d))
* **deps:** bump ws from 8.18.0 to 8.23.2 ([#58](https://github.com/Miragon/domain-story-modeler/issues/58)) ([fbf5182](https://github.com/Miragon/domain-story-modeler/commit/fbf5182af6d9b3506e7f12c74b36d70a635da68a))
* **plugin:** add GitHub Sponsors link to the extension manifest ([#60](https://github.com/Miragon/domain-story-modeler/issues/60)) ([2528ad2](https://github.com/Miragon/domain-story-modeler/commit/2528ad231eecb9b74280100428ed2cbf9d3baeee))
* **release:** publish the extension with trusted publishing on both marketplaces ([#38](https://github.com/Miragon/domain-story-modeler/issues/38)) ([c9b3fb1](https://github.com/Miragon/domain-story-modeler/commit/c9b3fb156d1bf878c60f3b26f0dd34c94c3b7189))
* remove conductor config ([#67](https://github.com/Miragon/domain-story-modeler/issues/67)) ([09d6032](https://github.com/Miragon/domain-story-modeler/commit/09d603229ab387ab524f8455c75a56a2ed0e6620))

## Changelog

All notable changes to the Domain Story Modeler are documented here by Release Please.
