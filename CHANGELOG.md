## 0.44.0 (2026-12-23)

* feat: six-digit codes as an alternative to links in PublicAPI ([70ea712](https://github.com/entrecode/ec.sdk/commit/70ea712))



## 0.43.0 (2026-12-22)

* feat: check redirect URIs with the datamanager in PublicAPI ([1f0b9bb](https://github.com/entrecode/ec.sdk/commit/1f0b9bb))



## <small>0.42.2 (2026-12-10)</small>

* release version 0.42.2 ([6c25c9d](https://github.com/entrecode/ec.sdk/commit/6c25c9d))
* fix: reload root response instead of continuing cached traversal (#106) ([5e0dabd](https://github.com/entrecode/ec.sdk/commit/5e0dabd)), closes [#106](https://github.com/entrecode/ec.sdk/issues/106)
* chore: exclude babel.config.json from npm package Ref: ONE-11520 ([c555a57](https://github.com/entrecode/ec.sdk/commit/c555a57))



## <small>0.42.1 (2026-10-12)</small>

* release version 0.42.1 ([20e9ecf](https://github.com/entrecode/ec.sdk/commit/20e9ecf))
* fix(deps): update json-schema-remote to 1.7.0, drop tv4 override ([961afda](https://github.com/entrecode/ec.sdk/commit/961afda))
* build: browser bundle with Babel 7 instead of Babel 6 ([1288873](https://github.com/entrecode/ec.sdk/commit/1288873))



## 0.42.0 (2026-10-06)

* release version 0.42.0 ([e9b94ef](https://github.com/entrecode/ec.sdk/commit/e9b94ef))
* feat: getValidationToken accepts validityInMinutes ([2435d7e](https://github.com/entrecode/ec.sdk/commit/2435d7e))



## 0.41.0 (2026-08-20)

* release version 0.41.0 ([119e6df](https://github.com/entrecode/ec.sdk/commit/119e6df))
* feat: support getValidationToken without email ([dd3e2be](https://github.com/entrecode/ec.sdk/commit/dd3e2be))



## <small>0.40.2 (2026-07-22)</small>

* release version 0.40.2 ([0875811](https://github.com/entrecode/ec.sdk/commit/0875811))
* fix: allow git/remote dependency fetches via .npmrc for CI ([1d649ce](https://github.com/entrecode/ec.sdk/commit/1d649ce))



## <small>0.40.1 (2026-07-22)</small>

* release version 0.40.1 ([08c3ce1](https://github.com/entrecode/ec.sdk/commit/08c3ce1))
* fix: override tv4 to github tarball so npm ci works in CI ([a1328c1](https://github.com/entrecode/ec.sdk/commit/a1328c1))



## 0.40.0 (2026-07-22)

* release version 0.40.0 ([d469690](https://github.com/entrecode/ec.sdk/commit/d469690))
* feat: client-side expansion of template based permissions (ONE-9308) ([9306341](https://github.com/entrecode/ec.sdk/commit/9306341))



## 0.39.0 (2026-06-12)

* release version 0.39.0 ([cb7214a](https://github.com/entrecode/ec.sdk/commit/cb7214a))
* feat: add OIDC identity management to PublicAPI with new interface and endpoint ([ccc9634](https://github.com/entrecode/ec.sdk/commit/ccc9634))



## 0.38.0 (2026-04-08)

* release version 0.38.0 ([afd804f](https://github.com/entrecode/ec.sdk/commit/afd804f))
* refactor: migrate history events loading to POST /entries ([76335b6](https://github.com/entrecode/ec.sdk/commit/76335b6))



## 0.37.0 (2026-04-01)

* release version 0.37.0 ([f6a15aa](https://github.com/entrecode/ec.sdk/commit/f6a15aa))
* feat: adds fromEventNumbers support in history requests ([ce2af09](https://github.com/entrecode/ec.sdk/commit/ce2af09))



## 0.36.0 (2026-03-17)

* release version 0.36.0 ([e1373ff](https://github.com/entrecode/ec.sdk/commit/e1373ff))
* feat: support outsideConfig in deployment ([a0d82ca](https://github.com/entrecode/ec.sdk/commit/a0d82ca))



## <small>0.35.6 (2026-03-03)</small>

* release version 0.35.6 ([8bebf44](https://github.com/entrecode/ec.sdk/commit/8bebf44))
* fix: correct spelling of addOIDCIdentityToAccount and update method implementation ([9cf4377](https://github.com/entrecode/ec.sdk/commit/9cf4377))



## <small>0.35.5 (2026-02-19)</small>

* release version 0.35.5 ([25fae8b](https://github.com/entrecode/ec.sdk/commit/25fae8b))
* refactor: optimize resource handling and add continuation check ([218c146](https://github.com/entrecode/ec.sdk/commit/218c146))



## <small>0.35.4 (2026-02-12)</small>

* release version 0.35.4 ([d27ae53](https://github.com/entrecode/ec.sdk/commit/d27ae53))
* feat: add method to remove OIDC identity from account ([d05a0f3](https://github.com/entrecode/ec.sdk/commit/d05a0f3))



## <small>0.35.3 (2025-12-15)</small>

* release version 0.35.3 ([2a5db55](https://github.com/entrecode/ec.sdk/commit/2a5db55))
* feat: do not encode _search filter ([889586f](https://github.com/entrecode/ec.sdk/commit/889586f))



## <small>0.35.2 (2025-12-15)</small>

* release version 0.35.2 ([1ab157a](https://github.com/entrecode/ec.sdk/commit/1ab157a))
* chore: update npm-publish workflow to use latest actions and Node.js version ([4be869b](https://github.com/entrecode/ec.sdk/commit/4be869b))



## <small>0.35.1 (2025-11-28)</small>

* release version 0.35.1 ([6be022f](https://github.com/entrecode/ec.sdk/commit/6be022f))
* refactor: optimize error handling in superagent helper functions ([c4d3c17](https://github.com/entrecode/ec.sdk/commit/c4d3c17))



## 0.35.0 (2025-11-25)

* Fix code review feedback: correct cloning logic and use Object.keys() for loops ([6233d4e](https://github.com/entrecode/ec.sdk/commit/6233d4e))
* Initial plan ([2fadc22](https://github.com/entrecode/ec.sdk/commit/2fadc22))
* Optimize core performance: reduce JSON cloning, optimize loops, add terser ([00ae120](https://github.com/entrecode/ec.sdk/commit/00ae120))
* release version 0.35.0 ([3d7c447](https://github.com/entrecode/ec.sdk/commit/3d7c447))
* Remove redundant cloning in Resource constructor - only clone once for originalSymbol ([dfab9ef](https://github.com/entrecode/ec.sdk/commit/dfab9ef))
* Update terser configuration for better compression ([c2b7fe7](https://github.com/entrecode/ec.sdk/commit/c2b7fe7))
* chore: update version to 0.35.0-beta.0 and modify repository URL format ([0271eb1](https://github.com/entrecode/ec.sdk/commit/0271eb1))
* chore: update version to 0.35.0-beta.3 ([2dc55de](https://github.com/entrecode/ec.sdk/commit/2dc55de))
* chore: update version to 0.35.0-beta.4 ([5a2c9c9](https://github.com/entrecode/ec.sdk/commit/5a2c9c9))
* feat: cache root response request promise, remove redundant follow('self') calls ([f3b6359](https://github.com/entrecode/ec.sdk/commit/f3b6359))
* feat: update EntryResource#resolve() to mutate self ([7c829bb](https://github.com/entrecode/ec.sdk/commit/7c829bb))
* fix: handling of reload for PublicAPI#me() when newly logged in ([7983d58](https://github.com/entrecode/ec.sdk/commit/7983d58))
* fix: self link traversal in Resources ([fa79be9](https://github.com/entrecode/ec.sdk/commit/fa79be9))



## 0.34.0 (2025-10-31)

* release version 0.34.0 ([dccd3c9](https://github.com/entrecode/ec.sdk/commit/dccd3c9))
* feat: added support for _search parameter in entryList ([f73f1a6](https://github.com/entrecode/ec.sdk/commit/f73f1a6))



## 0.33.0 (2025-10-30)

* release version 0.33.0 ([b09ed85](https://github.com/entrecode/ec.sdk/commit/b09ed85))
* feat: update toOriginal to save nested entries only with ids ([1840b50](https://github.com/entrecode/ec.sdk/commit/1840b50))



## <small>0.32.1 (2025-10-17)</small>

* release version 0.32.1 ([d0f4b10](https://github.com/entrecode/ec.sdk/commit/d0f4b10))
* fix: allow user-agent "node-fetch/1.0 (+https://github.com/bitinn/node-fetch)" ([6137e57](https://github.com/entrecode/ec.sdk/commit/6137e57))



## 0.32.0 (2025-08-22)

* release version 0.32.0 ([1db4fd2](https://github.com/entrecode/ec.sdk/commit/1db4fd2))
* feat: support for multiple not filter ([90a0733](https://github.com/entrecode/ec.sdk/commit/90a0733))
* refactor: rename types FilterOptions Filter and FilterTypes for pascal case ([9db6db5](https://github.com/entrecode/ec.sdk/commit/9db6db5))


### BREAKING CHANGE

* Update your imports according to the new naming.

before:
```js
import { filterOptions, filter, filterType } from '../ListResource';
````

after:
```js
import { FilterOptions, Filter, FilterType } from '../ListResource';
```


## <small>0.31.5 (2025-07-03)</small>

* release version 0.31.5 ([9b937e5](https://github.com/entrecode/ec.sdk/commit/9b937e5))
* feat: federatedOIDC config in dm clients ([02d0526](https://github.com/entrecode/ec.sdk/commit/02d0526))



## <small>0.31.4 (2025-05-14)</small>

* release version 0.31.4 ([812dbf3](https://github.com/entrecode/ec.sdk/commit/812dbf3))
* fix: support text responses ([8d600cf](https://github.com/entrecode/ec.sdk/commit/8d600cf))
* feat: add oidc functions ([ec49195](https://github.com/entrecode/ec.sdk/commit/ec49195))



## <small>0.31.3 (2025-02-10)</small>

* release version 0.31.3 ([4dde0b6](https://github.com/entrecode/ec.sdk/commit/4dde0b6))
* fix: update original after calling Resource#resolve() ([44ccf22](https://github.com/entrecode/ec.sdk/commit/44ccf22))



## <small>0.31.2 (2025-02-10)</small>

* release version 0.31.2 ([851a7ba](https://github.com/entrecode/ec.sdk/commit/851a7ba))
* fix: do not throw in getters, weird things are happening ([8c2cde8](https://github.com/entrecode/ec.sdk/commit/8c2cde8))



## <small>0.31.1 (2025-02-05)</small>

* release version 0.31.1 ([36c5bfa](https://github.com/entrecode/ec.sdk/commit/36c5bfa))
* fix: update test spies ([50970ef](https://github.com/entrecode/ec.sdk/commit/50970ef))
* feat: throw error in getter of permissions, nativePermissions, and openID ([62cab9c](https://github.com/entrecode/ec.sdk/commit/62cab9c))
* chore: updates release script for unsigned tags ([e75aa6c](https://github.com/entrecode/ec.sdk/commit/e75aa6c))



## 0.31.0 (2025-02-04)

* release version 0.31.0 ([d077208](https://github.com/entrecode/ec.sdk/commit/d077208))
* feat: support undefined in AccountResource when loaded from Lists ([85cc61f](https://github.com/entrecode/ec.sdk/commit/85cc61f))


### BREAKING CHANGE

* Since Accountserver >= 1.5.0 accounts embedded in account list won't include `nativePermissions`, `permissions` and `openID`. When using these properties make sure to have a resolved AccountResource

before:
```js
const list = await accounts.accountList();
await list.map(async (account) => {
  account.addPermission('some:permission');
  await account.save();
});
```

after:
```js
const list = await accounts.accountList();
await list.map(async (account) => {
  await account.resolve();
  account.addPermission('some:permission');
  await account.save();
});
```


## <small>0.30.4 (2024-07-17)</small>

* release version 0.30.4 ([0d32893](https://github.com/entrecode/ec.sdk/commit/0d32893))
* feat: use template schema in GroupResource#save() ([07b241c](https://github.com/entrecode/ec.sdk/commit/07b241c))



## <small>0.30.3 (2024-07-17)</small>

* release version 0.30.3 ([bc47847](https://github.com/entrecode/ec.sdk/commit/bc47847))
* feat: do not send permissions in group edit ([496423e](https://github.com/entrecode/ec.sdk/commit/496423e))



## <small>0.30.2 (2024-07-12)</small>

* release version 0.30.2 ([e02d426](https://github.com/entrecode/ec.sdk/commit/e02d426))
* fix: do not include undefined values in toOriginal ([599ac1f](https://github.com/entrecode/ec.sdk/commit/599ac1f))



## <small>0.30.1 (2024-07-12)</small>

* release version 0.30.1 ([200f591](https://github.com/entrecode/ec.sdk/commit/200f591))
* feat: do not send permissions in account edit ([62066ab](https://github.com/entrecode/ec.sdk/commit/62066ab))
* fix: adds boolean to filter ([ae2cf01](https://github.com/entrecode/ec.sdk/commit/ae2cf01))
* doc: example for createGroup ([c2d3643](https://github.com/entrecode/ec.sdk/commit/c2d3643))
* chore: updates gh actions dependencies ([efa0025](https://github.com/entrecode/ec.sdk/commit/efa0025))



## 0.30.0 (2024-05-23)

* release version 0.30.0 ([c75d7f0](https://github.com/entrecode/ec.sdk/commit/c75d7f0))
* feat: nativePermissions support in GroupResource and AccountResource ([4f6c11d](https://github.com/entrecode/ec.sdk/commit/4f6c11d))


### BREAKING CHANGE

* This commit adds support for nativePermissions property. The setter for previously used permissions property has been removed.

before:
```js
const account = await api.account(id);
account.permissions = generateNewPermissionArray();
```

after:
```js
const account = await api.account(id);
account.nativePermissions = generateNewPermissionArray();
```


## <small>0.29.2 (2024-05-14)</small>

* fix typings for fileOptions ([b6d80b8](https://github.com/entrecode/ec.sdk/commit/b6d80b8))
* release version 0.29.2 ([a80401a](https://github.com/entrecode/ec.sdk/commit/a80401a))
* fix: typings for fileOptions #2 ([e1d890d](https://github.com/entrecode/ec.sdk/commit/e1d890d)), closes [#2](https://github.com/entrecode/ec.sdk/issues/2)
* feat: support tags in fileOptions ([68f8410](https://github.com/entrecode/ec.sdk/commit/68f8410))



## <small>0.29.1 (2024-04-26)</small>

* release version 0.29.1 ([41623a3](https://github.com/entrecode/ec.sdk/commit/41623a3))
* feat: Drop TagResource and TagList ([b8f56b2](https://github.com/entrecode/ec.sdk/commit/b8f56b2))
* doc: remove deleted resources from doc sorting ([aa19e44](https://github.com/entrecode/ec.sdk/commit/aa19e44))


### BREAKING CHANGE

* Dropps TagResource and TagList since those were only used by Legacy Assets.


## 0.29.0 (2024-04-26)

* release version 0.29.0 ([2f25a68](https://github.com/entrecode/ec.sdk/commit/2f25a68))
* feat: drop support for legacy Assets ([bdf0ace](https://github.com/entrecode/ec.sdk/commit/bdf0ace))


### BREAKING CHANGE

* This commit dropps support for legacy Assets. You must have migrated to Assets Neue by now.

The following types have been removed:
AssetList
AssetResource
DeletedAssetList
DeletedAssetResource
PublicAssetList
PublicAssetResource

Fhe following methods have been removed:
DataManager#getFileUrl
DataManager#getImageThumbUrl
DataManager#getImageUrl
DataManagerResource#asset
DataManagerResource#assetList
DataManagerResource#createAsset
DataManagerResource#createAssets
PublicAPI#asset
PublicAPI#assetList
PublicAPI#createAsset
PublicAPI#deleteAsset


## 0.28.0 (2024-04-11)

* release version 0.28.0 ([90f08f5](https://github.com/entrecode/ec.sdk/commit/90f08f5))
* chore: codeStyle ([b269ffc](https://github.com/entrecode/ec.sdk/commit/b269ffc))
* feat: added support for buffer again ([ea915fe](https://github.com/entrecode/ec.sdk/commit/ea915fe))



## <small>0.27.3 (2024-04-09)</small>

* release version 0.27.3 ([360d63d](https://github.com/entrecode/ec.sdk/commit/360d63d))
* fix: Use account template when saving account ([3fdc83c](https://github.com/entrecode/ec.sdk/commit/3fdc83c))



## <small>0.27.2 (2024-03-05)</small>

* release version 0.27.2 ([9d07bac](https://github.com/entrecode/ec.sdk/commit/9d07bac))
* fix: header handling on undefined headers ([2d3b75f](https://github.com/entrecode/ec.sdk/commit/2d3b75f))
* fix: unsafe put after safe put ([9477f62](https://github.com/entrecode/ec.sdk/commit/9477f62))



## <small>0.27.1 (2023-12-11)</small>

* release version 0.27.1 ([724de1d](https://github.com/entrecode/ec.sdk/commit/724de1d))
* fix: allow more user agent formats ([d59eed3](https://github.com/entrecode/ec.sdk/commit/d59eed3))
* fix: better user agent check ([070c9fb](https://github.com/entrecode/ec.sdk/commit/070c9fb))



## 0.27.0 (2023-11-27)

* [feat] Adds null, not, and notNull filter ([a0817be](https://github.com/entrecode/ec.sdk/commit/a0817be))
* release version 0.27.0 ([4ed6a18](https://github.com/entrecode/ec.sdk/commit/4ed6a18))
* doc: adds not, null, and notNull to doc ([6723f84](https://github.com/entrecode/ec.sdk/commit/6723f84))
* fix: null filter boolean check fixed ([44a92f6](https://github.com/entrecode/ec.sdk/commit/44a92f6))
* chore: remove expired token ([5a5aec7](https://github.com/entrecode/ec.sdk/commit/5a5aec7))



## <small>0.26.3 (2023-10-11)</small>

* release version 0.26.3 ([e2cd883](https://github.com/entrecode/ec.sdk/commit/e2cd883))
* chore: node 18 for gh action ([e49da3c](https://github.com/entrecode/ec.sdk/commit/e49da3c))



## <small>0.26.2 (2023-10-10)</small>

* new package lock ([c1f4762](https://github.com/entrecode/ec.sdk/commit/c1f4762))
* release version 0.26.2 ([656b6f7](https://github.com/entrecode/ec.sdk/commit/656b6f7))
* fix: birthday in ec.account should be string ([00fac02](https://github.com/entrecode/ec.sdk/commit/00fac02))
* fix: zoneinfo casing ([b6cd0ca](https://github.com/entrecode/ec.sdk/commit/b6cd0ca))



## <small>0.26.1 (2023-09-05)</small>

* release version 0.26.1 ([7464028](https://github.com/entrecode/ec.sdk/commit/7464028))
* feat: new fields for accounts and groups ([30252ad](https://github.com/entrecode/ec.sdk/commit/30252ad))



## 0.26.0 (2023-09-01)

* release version 0.26.0 ([6da1291](https://github.com/entrecode/ec.sdk/commit/6da1291))
* feat: account clients with new properties ([346831f](https://github.com/entrecode/ec.sdk/commit/346831f))



## <small>0.25.1 (2022-12-19)</small>

* bump superagent ([dec4506](https://github.com/entrecode/ec.sdk/commit/dec4506))
* release version 0.25.1 ([a00a19e](https://github.com/entrecode/ec.sdk/commit/a00a19e))



## 0.25.0 (2022-09-06)

* release version 0.25.0 ([40a92ef](https://github.com/entrecode/ec.sdk/commit/40a92ef))
* chore: Typescript target ES2017 ([0e15e5d](https://github.com/entrecode/ec.sdk/commit/0e15e5d))


### BREAKING CHANGE

* Typescript target was changed to support ES2017 to avoid the usage of generator functions for async-await.


## <small>0.24.6 (2022-09-02)</small>

* release version 0.24.6 ([2b98d6d](https://github.com/entrecode/ec.sdk/commit/2b98d6d))
* feat: adds email to createInvite ([fdecda2](https://github.com/entrecode/ec.sdk/commit/fdecda2))



## <small>0.24.5 (2022-09-02)</small>

* APPSITE-4227 adds lastLogin to AccountResource ([52cc0b2](https://github.com/entrecode/ec.sdk/commit/52cc0b2))
* release version 0.24.5 ([afd19a2](https://github.com/entrecode/ec.sdk/commit/afd19a2))
* release version v0.24.4 ([64655ce](https://github.com/entrecode/ec.sdk/commit/64655ce))
* feat: change dmAccount email via api ([70fd2c1](https://github.com/entrecode/ec.sdk/commit/70fd2c1))
* feat: configurableSignupEdit with validationTokenType ([62ea441](https://github.com/entrecode/ec.sdk/commit/62ea441))



## <small>0.24.4 (2022-08-24)</small>

* release version v0.24.4 ([64655ce](https://github.com/entrecode/ec.sdk/commit/64655ce))
* feat: change dmAccount email via api ([70fd2c1](https://github.com/entrecode/ec.sdk/commit/70fd2c1))
* feat: configurableSignupEdit with validationTokenType ([62ea441](https://github.com/entrecode/ec.sdk/commit/62ea441))



## <small>0.24.3 (2022-08-22)</small>

* release version 0.24.3 ([fa1336d](https://github.com/entrecode/ec.sdk/commit/fa1336d))
* feat: validation token type support ([e1a5ef7](https://github.com/entrecode/ec.sdk/commit/e1a5ef7))



## <small>0.24.2 (2022-08-16)</small>

* release version 0.24.2 ([24d3389](https://github.com/entrecode/ec.sdk/commit/24d3389))
* feat: Adds InviteResource#resendInvite ([11f7297](https://github.com/entrecode/ec.sdk/commit/11f7297))



## <small>0.24.1 (2022-08-15)</small>

* release version 0.24.1 ([354290d](https://github.com/entrecode/ec.sdk/commit/354290d))
* feat: adds expires and created date to InviteResource ([ea72960](https://github.com/entrecode/ec.sdk/commit/ea72960))
* fix: typing for tokenResponse ([fefba1c](https://github.com/entrecode/ec.sdk/commit/fefba1c))



## 0.24.0 (2022-08-12)

* release version 0.24.0 ([ab23c1c](https://github.com/entrecode/ec.sdk/commit/ab23c1c))
* feat: add customAuthDomain to GroupResource ([155b64f](https://github.com/entrecode/ec.sdk/commit/155b64f))
* feat: Adds email property to InviteRessource ([71f0807](https://github.com/entrecode/ec.sdk/commit/71f0807))


### BREAKING CHANGE

* Adds the new customAuthDomain and customAuthDomainProperty to GroupResource
* Adds the new email property to InviteRessource


## <small>0.23.9 (2022-07-12)</small>

* release version 0.23.9 ([4cdce9b](https://github.com/entrecode/ec.sdk/commit/4cdce9b))
* feat: account.createToken() ([b7a71f9](https://github.com/entrecode/ec.sdk/commit/b7a71f9))



## <small>0.23.8 (2022-06-28)</small>

* release version 0.23.8 ([4f3331f](https://github.com/entrecode/ec.sdk/commit/4f3331f))
* fix: type optional on PublicAPI#getImageUrl ([ef7759b](https://github.com/entrecode/ec.sdk/commit/ef7759b))



## <small>0.23.7 (2022-06-07)</small>

* release version 0.23.7 ([bc1b956](https://github.com/entrecode/ec.sdk/commit/bc1b956))
* chore: changed browser field in package.json ([dd18c5b](https://github.com/entrecode/ec.sdk/commit/dd18c5b))
* chore: update buildBrowser command ([3264fa9](https://github.com/entrecode/ec.sdk/commit/3264fa9))



## <small>0.23.5 (2022-05-31)</small>

* release version 0.23.5 ([29938d4](https://github.com/entrecode/ec.sdk/commit/29938d4))
* chore: dependency fix ([8b91853](https://github.com/entrecode/ec.sdk/commit/8b91853))



## <small>0.23.4 (2022-05-31)</small>

* release version 0.23.4 ([d72a410](https://github.com/entrecode/ec.sdk/commit/d72a410))
* chore: dependency fixes ([7da3225](https://github.com/entrecode/ec.sdk/commit/7da3225))



## <small>0.23.3 (2022-05-31)</small>

* release version 0.23.2 ([e334758](https://github.com/entrecode/ec.sdk/commit/e334758))
* release version 0.23.3 ([96c9736](https://github.com/entrecode/ec.sdk/commit/96c9736))
* SDK-161 type for file helper ([e55687d](https://github.com/entrecode/ec.sdk/commit/e55687d))
* fix: asset file type handling ([4a58498](https://github.com/entrecode/ec.sdk/commit/4a58498))
* fix: throw proper error in PublicAPI members when not initialized ([0749ca9](https://github.com/entrecode/ec.sdk/commit/0749ca9))
* fix: wrong throw in shortID getter ([8689e71](https://github.com/entrecode/ec.sdk/commit/8689e71))
* chore: dependency update ([87af953](https://github.com/entrecode/ec.sdk/commit/87af953))
* chore: manual fix for package-lock ([ef277d7](https://github.com/entrecode/ec.sdk/commit/ef277d7))
* chore: package-lock update ([19d217c](https://github.com/entrecode/ec.sdk/commit/19d217c))
* test: remove wrongfully committed .only ([6a5a332](https://github.com/entrecode/ec.sdk/commit/6a5a332))



## <small>0.23.2 (2022-04-20)</small>

* release version 0.23.2 ([e334758](https://github.com/entrecode/ec.sdk/commit/e334758))
* SDK-161 type for file helper ([e55687d](https://github.com/entrecode/ec.sdk/commit/e55687d))
* chore: dependency update ([87af953](https://github.com/entrecode/ec.sdk/commit/87af953))
* chore: manual fix for package-lock ([ef277d7](https://github.com/entrecode/ec.sdk/commit/ef277d7))
* chore: package-lock update ([19d217c](https://github.com/entrecode/ec.sdk/commit/19d217c))
* test: remove wrongfully committed .only ([6a5a332](https://github.com/entrecode/ec.sdk/commit/6a5a332))
* fix: throw proper error in PublicAPI members when not initialized ([0749ca9](https://github.com/entrecode/ec.sdk/commit/0749ca9))
* fix: wrong throw in shortID getter ([8689e71](https://github.com/entrecode/ec.sdk/commit/8689e71))



## <small>0.23.1 (2021-11-24)</small>

* release version 0.23.1 ([0ea0f77](https://github.com/entrecode/ec.sdk/commit/0ea0f77))
* chore: update package-lock ([3bc836e](https://github.com/entrecode/ec.sdk/commit/3bc836e))
* fix: setUserAgent false negative ([0570c9a](https://github.com/entrecode/ec.sdk/commit/0570c9a))



## 0.23.0 (2021-10-19)

* release version 0.23.0 ([fef6593](https://github.com/entrecode/ec.sdk/commit/fef6593))
* feat: add parenthesis for exact and multiple exact filter ([d7fd95c](https://github.com/entrecode/ec.sdk/commit/d7fd95c))
* freat: do not allow levels on single entry with filter requesst ([0ec61c4](https://github.com/entrecode/ec.sdk/commit/0ec61c4))



## <small>0.22.14 (2021-09-13)</small>

* release version 0.22.14 ([dc032f2](https://github.com/entrecode/ec.sdk/commit/dc032f2))
* Update npm-publish.yml ([dd708f5](https://github.com/entrecode/ec.sdk/commit/dd708f5))



## <small>0.22.13 (2021-09-13)</small>

* Create npm-publish.yml ([4b3f9b5](https://github.com/entrecode/ec.sdk/commit/4b3f9b5))
* release version 0.22.13 ([3f23934](https://github.com/entrecode/ec.sdk/commit/3f23934))
* Update README.md ([6f8aaa5](https://github.com/entrecode/ec.sdk/commit/6f8aaa5))
* updated github action ([57e9aa3](https://github.com/entrecode/ec.sdk/commit/57e9aa3))



## <small>0.22.12 (2021-09-10)</small>

* release version 0.22.12 ([364ed2f](https://github.com/entrecode/ec.sdk/commit/364ed2f))
* feat: createApiToken options ([3b20378](https://github.com/entrecode/ec.sdk/commit/3b20378))



## <small>0.22.11 (2021-05-27)</small>

* added `configurableSignup` example ([226a204](https://github.com/entrecode/ec.sdk/commit/226a204))
* release version 0.22.11 ([3fd256f](https://github.com/entrecode/ec.sdk/commit/3fd256f))
* Update package.json ([b7b5eef](https://github.com/entrecode/ec.sdk/commit/b7b5eef))
* chore: updated release.sh ([8fe141a](https://github.com/entrecode/ec.sdk/commit/8fe141a))
* feat: setter for email in DMAccountResource ([00f2c29](https://github.com/entrecode/ec.sdk/commit/00f2c29))
* fix: configurableSignupEdit pending type ([6dd8e24](https://github.com/entrecode/ec.sdk/commit/6dd8e24))



## <small>0.22.10 (2021-04-20)</small>

* release version 0.22.10 ([2e715ff](https://github.com/entrecode/ec.sdk/commit/2e715ff))
* fix: Use file.url in DMAssetResource#getFileUrl ([2685818](https://github.com/entrecode/ec.sdk/commit/2685818))



## <small>0.22.9 (2021-03-25)</small>

* release version 0.22.9 ([d026613](https://github.com/entrecode/ec.sdk/commit/d026613))
* feat: add account to group by email ([2207538](https://github.com/entrecode/ec.sdk/commit/2207538))



## <small>0.22.8 (2021-03-23)</small>

* release version 0.22.8 ([8af836d](https://github.com/entrecode/ec.sdk/commit/8af836d))
* feat: `defaultVariants` for `fileOptions` ([325f8e3](https://github.com/entrecode/ec.sdk/commit/325f8e3))



## <small>0.22.7 (2021-03-11)</small>

* release version 0.22.7 ([a1a7702](https://github.com/entrecode/ec.sdk/commit/a1a7702))
* fix: respect `fileName` in `createDMAssets` [CMS-3343] ([28f4831](https://github.com/entrecode/ec.sdk/commit/28f4831))



## <small>0.22.6 (2021-03-05)</small>

* release version 0.22.6 ([a813a89](https://github.com/entrecode/ec.sdk/commit/a813a89))
* fix: wait for request ([948e8fe](https://github.com/entrecode/ec.sdk/commit/948e8fe))



## <small>0.22.5 (2021-03-05)</small>

* release version 0.22.5 ([7c8d666](https://github.com/entrecode/ec.sdk/commit/7c8d666))
* feat: adds permission query to account and session ([0c6e58c](https://github.com/entrecode/ec.sdk/commit/0c6e58c))



## <small>0.22.4 (2021-02-03)</small>

* release version 0.22.4 ([830fff5](https://github.com/entrecode/ec.sdk/commit/830fff5))
* chore: updated documentation.js ([5ad9b20](https://github.com/entrecode/ec.sdk/commit/5ad9b20))
* chore(deps): bump highlight.js from 9.18.1 to 9.18.5 ([294f5f8](https://github.com/entrecode/ec.sdk/commit/294f5f8))
* chore(deps): bump ini from 1.3.5 to 1.3.7 ([008994a](https://github.com/entrecode/ec.sdk/commit/008994a))
* chore(deps): bump lodash from 4.17.15 to 4.17.19 ([23e55bc](https://github.com/entrecode/ec.sdk/commit/23e55bc))
* test: removed references to stash ([21ec786](https://github.com/entrecode/ec.sdk/commit/21ec786))
* doc: updated references to dm-history repository ([8cc08b7](https://github.com/entrecode/ec.sdk/commit/8cc08b7))



## <small>0.22.3 (2020-11-18)</small>

* release version 0.22.3 ([8dcaa4b](https://github.com/entrecode/ec.sdk/commit/8dcaa4b))
* remove greenkeeper badge ([004b8ba](https://github.com/entrecode/ec.sdk/commit/004b8ba))
* chore: json-schema-remote 1.6.1 ([6bbbb3a](https://github.com/entrecode/ec.sdk/commit/6bbbb3a))
* fix: remove double deduplicate :-D ([0d62d7c](https://github.com/entrecode/ec.sdk/commit/0d62d7c))



## <small>0.22.2 (2020-07-16)</small>

* fix browser build ([af434e0](https://github.com/entrecode/ec.sdk/commit/af434e0))
* release version 0.22.2 ([0bd1af4](https://github.com/entrecode/ec.sdk/commit/0bd1af4))



## <small>0.22.1 (2020-07-16)</small>

* adds missing dependency ([29c7837](https://github.com/entrecode/ec.sdk/commit/29c7837))
* release version 0.22.1 ([07b3625](https://github.com/entrecode/ec.sdk/commit/07b3625))
* remove broken dependencies ([3e271fa](https://github.com/entrecode/ec.sdk/commit/3e271fa))



## 0.22.0 (2020-06-16)

* release version 0.22.0 ([c047d37](https://github.com/entrecode/ec.sdk/commit/c047d37))
* fix: typings ([5db98c0](https://github.com/entrecode/ec.sdk/commit/5db98c0))
* tests: drop node 8 and 10, adds node 14 ([122fc75](https://github.com/entrecode/ec.sdk/commit/122fc75))
* chore: patchday ([600c592](https://github.com/entrecode/ec.sdk/commit/600c592))
* chore(package): update documentation to version 13.0.0 ([58c4866](https://github.com/entrecode/ec.sdk/commit/58c4866))
* chore(package): update lockfile package-lock.json ([74680d3](https://github.com/entrecode/ec.sdk/commit/74680d3))



## <small>0.21.24 (2020-06-03)</small>

* fix create role template ([387b2d8](https://github.com/entrecode/ec.sdk/commit/387b2d8))
* release version 0.21.24 ([15746dc](https://github.com/entrecode/ec.sdk/commit/15746dc))
* fix: schema ([83a5a05](https://github.com/entrecode/ec.sdk/commit/83a5a05))



## <small>0.21.23 (2020-01-31)</small>

* release version 0.21.23 ([c1655a5](https://github.com/entrecode/ec.sdk/commit/c1655a5))
* fix: removed dispatch in dmAccountResource.tokenList ([75e745e](https://github.com/entrecode/ec.sdk/commit/75e745e))



## <small>0.21.22 (2020-01-31)</small>

* release version 0.21.22 ([1c1c083](https://github.com/entrecode/ec.sdk/commit/1c1c083))
* fix: added config for authTokens resource in account ([b2e858f](https://github.com/entrecode/ec.sdk/commit/b2e858f))



## <small>0.21.21 (2020-01-31)</small>

* release version 0.21.21 ([17eec86](https://github.com/entrecode/ec.sdk/commit/17eec86))
* chore: added runme script for manual testing ([b6cc1f6](https://github.com/entrecode/ec.sdk/commit/b6cc1f6))
* chore(package): update lockfile package-lock.json ([5748d99](https://github.com/entrecode/ec.sdk/commit/5748d99))
* chore(package): update lockfile package-lock.json ([765db48](https://github.com/entrecode/ec.sdk/commit/765db48))
* chore(package): update mocha to version 7.0.1 ([abd156c](https://github.com/entrecode/ec.sdk/commit/abd156c))
* chore(package): update sinon to version 8.0.0 ([3fb6838](https://github.com/entrecode/ec.sdk/commit/3fb6838))
* feat: DMAuthToken API CMS-3159 / DEAL-288 ([e323ebf](https://github.com/entrecode/ec.sdk/commit/e323ebf))



## <small>0.21.20 (2020-01-09)</small>

* release version 0.21.20 ([aa1f160](https://github.com/entrecode/ec.sdk/commit/aa1f160))
* fix: adds getter for comment APPSITE-1549 ([841f482](https://github.com/entrecode/ec.sdk/commit/841f482))



## <small>0.21.19 (2020-01-09)</small>

* release version 0.21.19 ([6d8c1a7](https://github.com/entrecode/ec.sdk/commit/6d8c1a7))
* feat: adds comment to deployment and build APPSITE-1549 ([df07ebe](https://github.com/entrecode/ec.sdk/commit/df07ebe))
* fix: typo in log message ([62d6446](https://github.com/entrecode/ec.sdk/commit/62d6446))



## <small>0.21.18 (2019-11-15)</small>

* release version 0.21.18 ([8e566a7](https://github.com/entrecode/ec.sdk/commit/8e566a7))
* fix: doNotSendList ([c0ca71d](https://github.com/entrecode/ec.sdk/commit/c0ca71d))
* fix: doNotSendList now really ([c28bc75](https://github.com/entrecode/ec.sdk/commit/c28bc75))
* fix: SDK-152 ([a1c4cf4](https://github.com/entrecode/ec.sdk/commit/a1c4cf4))
* chore: bump to 21.18-beta2 ([c2cb62f](https://github.com/entrecode/ec.sdk/commit/c2cb62f))
* chore: bump to beta3 ([2040112](https://github.com/entrecode/ec.sdk/commit/2040112))
* feat: always return a list SDK-122 ([3df6361](https://github.com/entrecode/ec.sdk/commit/3df6361))



## <small>0.21.17 (2019-10-21)</small>

* release version 0.21.17 ([ae86eff](https://github.com/entrecode/ec.sdk/commit/ae86eff))
* fix: DataManager#createTemplate ([c072efe](https://github.com/entrecode/ec.sdk/commit/c072efe))



## <small>0.21.16 (2019-10-18)</small>

* release version 0.21.16 ([81da437](https://github.com/entrecode/ec.sdk/commit/81da437))
* fix: fix error in ec.errors and json-schema-remote SDK-148 ([1568d43](https://github.com/entrecode/ec.sdk/commit/1568d43))
* feat: _links enumerable in DMAssetResource for asset helper SDK-147 ([9e0c4cf](https://github.com/entrecode/ec.sdk/commit/9e0c4cf))



## <small>0.21.15 (2019-10-11)</small>

* release version 0.21.15 ([6845121](https://github.com/entrecode/ec.sdk/commit/6845121))
* fix: fix AssetGroup docs ([4145727](https://github.com/entrecode/ec.sdk/commit/4145727))
* fix: return Type on createInvite ([2be1112](https://github.com/entrecode/ec.sdk/commit/2be1112))
* doc: add notes for development ([6755c15](https://github.com/entrecode/ec.sdk/commit/6755c15))
* chore: updates package-lock ([064dcc4](https://github.com/entrecode/ec.sdk/commit/064dcc4))



## <small>0.21.14 (2019-08-29)</small>

* release version 0.21.14 ([5545325](https://github.com/entrecode/ec.sdk/commit/5545325))
* fix: create group in Accounts now supports accounts ([207acac](https://github.com/entrecode/ec.sdk/commit/207acac))



## <small>0.21.13 (2019-08-16)</small>

* release version 0.21.13 ([2695d00](https://github.com/entrecode/ec.sdk/commit/2695d00))
* feat: updates dm stats resource SDK-143 ([1d288ba](https://github.com/entrecode/ec.sdk/commit/1d288ba))



## <small>0.21.12 (2019-08-13)</small>

* release version 0.21.12 ([e793cdc](https://github.com/entrecode/ec.sdk/commit/e793cdc))
* feat: creator for Build and Deployment APPADMIN-934 ([458bcbd](https://github.com/entrecode/ec.sdk/commit/458bcbd))



## <small>0.21.11 (2019-08-01)</small>

* release version 0.21.11 ([01bb812](https://github.com/entrecode/ec.sdk/commit/01bb812))
* fix: remove title setter for plugin resources ([6bb8bb4](https://github.com/entrecode/ec.sdk/commit/6bb8bb4))



## <small>0.21.10 (2019-08-01)</small>

* release version 0.21.10 ([d6d498f](https://github.com/entrecode/ec.sdk/commit/d6d498f))
* feat: plugin type when title is empty ([4675445](https://github.com/entrecode/ec.sdk/commit/4675445))
* fix: pin to json-schema-remote 1.4.0 ([4616336](https://github.com/entrecode/ec.sdk/commit/4616336))



## <small>0.21.9 (2019-08-01)</small>

* release version 0.21.9 ([59c0316](https://github.com/entrecode/ec.sdk/commit/59c0316))
* feat: add title (from config._title) as property to plugin Resoruces ([1f4a686](https://github.com/entrecode/ec.sdk/commit/1f4a686))



## <small>0.21.8 (2019-07-15)</small>

* release version 0.21.8 ([b957f98](https://github.com/entrecode/ec.sdk/commit/b957f98))
* fix: fix loading single DMAssetResource from Group SDK-142 ([5a2b6a1](https://github.com/entrecode/ec.sdk/commit/5a2b6a1))
* fix: Resource#reset for sorted arrays SDK-141 ([b8425b7](https://github.com/entrecode/ec.sdk/commit/b8425b7))
* fix: should fix still dirty after save SDK-140 ([37a4d1c](https://github.com/entrecode/ec.sdk/commit/37a4d1c))
* feat: public validate function for Resources SDK-136 ([eb75050](https://github.com/entrecode/ec.sdk/commit/eb75050))
* feat: requst cache for getFieldConfig SDK-139 ([03150b4](https://github.com/entrecode/ec.sdk/commit/03150b4))
* test: Test for SDK-140 still dirty after save ([56c6648](https://github.com/entrecode/ec.sdk/commit/56c6648))



## <small>0.21.7 (2019-07-05)</small>

* release version 0.21.7 ([55103d3](https://github.com/entrecode/ec.sdk/commit/55103d3))
* feat: add template param to DataManagerResource ([5fdc4e5](https://github.com/entrecode/ec.sdk/commit/5fdc4e5))



## <small>0.21.6 (2019-06-14)</small>

* release version 0.21.6 ([81bce26](https://github.com/entrecode/ec.sdk/commit/81bce26))
* feat: delete Asset/Entry/Resource by id SDK-130 ([af84d14](https://github.com/entrecode/ec.sdk/commit/af84d14))
* chore: eslint fixes in test file ([f6ddfd0](https://github.com/entrecode/ec.sdk/commit/f6ddfd0))
* doc: fixed docs for createAnonymous SDK-137 ([11d94dd](https://github.com/entrecode/ec.sdk/commit/11d94dd))



## <small>0.21.5 (2019-06-13)</small>

* release version 0.21.5 ([c28313a](https://github.com/entrecode/ec.sdk/commit/c28313a))
* feat: removed mandatory logout befor new login ([c85591d](https://github.com/entrecode/ec.sdk/commit/c85591d))



## <small>0.21.4 (2019-05-22)</small>

* release version 0.21.4 ([84cb5de](https://github.com/entrecode/ec.sdk/commit/84cb5de))
* feat: chunking refCount when > 500 ids SDK-135 ([3e68a54](https://github.com/entrecode/ec.sdk/commit/3e68a54))



## <small>0.21.3 (2019-05-22)</small>

* release version 0.21.3 ([b37557b](https://github.com/entrecode/ec.sdk/commit/b37557b))
* feat: valueCount in PublicAPI for DEAL-1217 ([e11fcc7](https://github.com/entrecode/ec.sdk/commit/e11fcc7))
* fix: typings for envOrOptions in API Conector constructor ([407e2aa](https://github.com/entrecode/ec.sdk/commit/407e2aa))



## <small>0.21.2 (2019-05-17)</small>

* release version 0.21.2 ([3553b4b](https://github.com/entrecode/ec.sdk/commit/3553b4b))
* fix: invalid uri / error in traverson.from SDK-134 ([11cdd49](https://github.com/entrecode/ec.sdk/commit/11cdd49))



## <small>0.21.1 (2019-05-16)</small>

* release version 0.21.1 ([6261728](https://github.com/entrecode/ec.sdk/commit/6261728))
* fix: asset negotiation with template params ([d7797ee](https://github.com/entrecode/ec.sdk/commit/d7797ee))



## 0.21.0 (2019-05-16)

* release version 0.21.0 ([a4582e9](https://github.com/entrecode/ec.sdk/commit/a4582e9))
* feat: drop support for Buffers in createAssets SDK-133 ([d2a95c5](https://github.com/entrecode/ec.sdk/commit/d2a95c5))
* feat: dropped PublicAPI#getDataManagerResource ([c4f160b](https://github.com/entrecode/ec.sdk/commit/c4f160b))
* feat: support tags in assets as object SDK-128 ([cfec54e](https://github.com/entrecode/ec.sdk/commit/cfec54e))
* chore: changed superagent version - minimizing size with dedup ([469d983](https://github.com/entrecode/ec.sdk/commit/469d983))
* chore: optimize traverson handling in Resource SDK-131 ([808a683](https://github.com/entrecode/ec.sdk/commit/808a683))
* chore: removed lodash.isEqual SDK-129 ([3aba697](https://github.com/entrecode/ec.sdk/commit/3aba697))
* chore: removes unused validator lib ([153e64c](https://github.com/entrecode/ec.sdk/commit/153e64c))
* tests: removed only in tests ([8a2b36e](https://github.com/entrecode/ec.sdk/commit/8a2b36e))


### BREAKING CHANGE

* dopped PublicAPI#getDataManagerResource

This function is only used by ec user and they are capable of getting their DataManagerResource by their own. ;-)

Something like `await dmApi.dataManager(publicAPI.dataManagerID);` will help.
* Dropped support for asset upload via Buffer

Before 0.21.0 you could upload assets via Buffer (eg. loaded with fs.readFile or loaded by url). This was dropped because it was hardly used and assets neue are capable of uploading via url which should be sufficient.

If are using asset upload via Buffer, you should be capable of migrating by yourself. Possible solutions are saving the file to disc and upload with path string or uploading directly with an url.


## <small>0.20.11 (2019-05-03)</small>

* merge release/0.20.10 into master ([5605797](https://github.com/entrecode/ec.sdk/commit/5605797))
* release version 0.20.11 ([67b86cc](https://github.com/entrecode/ec.sdk/commit/67b86cc))
* feat: retry flag for ListResource#map/find/filter SDK-120 ([cbf6039](https://github.com/entrecode/ec.sdk/commit/cbf6039))
* doc: sort documentation SDK-127 ([725bf79](https://github.com/entrecode/ec.sdk/commit/725bf79))



## <small>0.20.10 (2019-04-26)</small>

* release version 0.20.10 ([2c201ec](https://github.com/entrecode/ec.sdk/commit/2c201ec))
* fix: invalid environment error in DataManager#getPublicAPI() SDK-121 ([0c6cced](https://github.com/entrecode/ec.sdk/commit/0c6cced))
* feat: refCount in PublicAPI SDK-126 ([852e2c6](https://github.com/entrecode/ec.sdk/commit/852e2c6))
* chore(package): update documentation to version 10.0.0 ([4d2e228](https://github.com/entrecode/ec.sdk/commit/4d2e228))
* chore(package): update lockfile package-lock.json ([2ff3994](https://github.com/entrecode/ec.sdk/commit/2ff3994))



## <small>0.20.9 (2019-04-17)</small>

* release version 0.20.9 ([ed45c9e](https://github.com/entrecode/ec.sdk/commit/ed45c9e))
* fix: only perform refresh is dispatch if token is set ([9edf52e](https://github.com/entrecode/ec.sdk/commit/9edf52e))



## <small>0.20.8 (2019-04-16)</small>

* merge release/0.20.7 into develop ([21d573c](https://github.com/entrecode/ec.sdk/commit/21d573c))
* release version 0.20.8 ([8d3738d](https://github.com/entrecode/ec.sdk/commit/8d3738d))
* fix: wrong cookie on refresh token ([4c0a2fe](https://github.com/entrecode/ec.sdk/commit/4c0a2fe))



## <small>0.20.7 (2019-04-16)</small>

* release version 0.20.7 ([28e0cdb](https://github.com/entrecode/ec.sdk/commit/28e0cdb))
* feat: add Core#get/hasRefreshToken() ([ca4f262](https://github.com/entrecode/ec.sdk/commit/ca4f262))



## <small>0.20.6 (2019-04-16)</small>

* only set clientID if not set ([a7ec5ae](https://github.com/entrecode/ec.sdk/commit/a7ec5ae))
* release version 0.20.6 ([8314873](https://github.com/entrecode/ec.sdk/commit/8314873))
* feat: overwrite clientID on PublicAPI auth api ([5b95fed](https://github.com/entrecode/ec.sdk/commit/5b95fed))
* fix: inner error typo in Core#dispatch ([468137e](https://github.com/entrecode/ec.sdk/commit/468137e))



## <small>0.20.5 (2019-04-16)</small>

* release version 0.20.5 ([44fc98d](https://github.com/entrecode/ec.sdk/commit/44fc98d))
* fix: do not save tokens in PublicAPI#loginWithToken ([4a87f3e](https://github.com/entrecode/ec.sdk/commit/4a87f3e))



## <small>0.20.4 (2019-04-15)</small>

* release version 0.20.4 ([97ef4b8](https://github.com/entrecode/ec.sdk/commit/97ef4b8))
* feat: clientID on configurableSignupEdit and loginWithToken SDK-123 ([eef12d9](https://github.com/entrecode/ec.sdk/commit/eef12d9))



## <small>0.20.3 (2019-04-15)</small>

* release version 0.20.3 ([d4ba001](https://github.com/entrecode/ec.sdk/commit/d4ba001))
* feat: changed configurableSignupEdit return signature ([bd12d1b](https://github.com/entrecode/ec.sdk/commit/bd12d1b))
* doc: fix jsdoc for loginWithToken ([16d3ec1](https://github.com/entrecode/ec.sdk/commit/16d3ec1))


### BREAKING CHANGE

* method signature changed – same as with 0.20.0


## <small>0.20.2 (2019-04-15)</small>

* release version 0.20.2 ([a9ff97d](https://github.com/entrecode/ec.sdk/commit/a9ff97d))
* feat: grantTypes in DMClientResource editable SDK-125 ([ba45bf2](https://github.com/entrecode/ec.sdk/commit/ba45bf2))



## <small>0.20.1 (2019-04-15)</small>

* release version 0.20.1 ([4db330c](https://github.com/entrecode/ec.sdk/commit/4db330c))
* feat: change error stacktrace ([f6955c6](https://github.com/entrecode/ec.sdk/commit/f6955c6))
* chore: fix typo ([2698576](https://github.com/entrecode/ec.sdk/commit/2698576))



## 0.20.0 (2019-04-11)

* release version 0.20.0 ([a1ac5ae](https://github.com/entrecode/ec.sdk/commit/a1ac5ae))
* feat: allow other clientIDs than rest SDK-123 ([d1733b8](https://github.com/entrecode/ec.sdk/commit/d1733b8))
* feat: refresh token handling in TokenStore SDK-123 ([f779764](https://github.com/entrecode/ec.sdk/commit/f779764))
* feat: refresh token on PublicAPI requests SDK-123 ([655f59f](https://github.com/entrecode/ec.sdk/commit/655f59f))


### BREAKING CHANGE

* response signature changed for PublicAPI#login and PublicAPI#signup

before:

```js
const api = new PublicAPI('beefbeef');
// same for api.signup
const token: string = await api.login(email, password);
mySecureStore.saveToken(token);
```

after:

```js
const api = new PublicAPI('beefbeef');
// same for api.signup
const tokenResponse: {
  access_token: string,
  refresh_token: string
} = await api.login(email, password);
mySecureStore.saveToken(tokenResponse.access_token);
mySecureStore.saveRefreshToken(tokenResponse.refresh_token);
```


## <small>0.19.4 (2019-04-04)</small>

* release version 0.19.4 ([9a54f45](https://github.com/entrecode/ec.sdk/commit/9a54f45))
* fix: thow on PublicAPI#me without account ([c06d1d4](https://github.com/entrecode/ec.sdk/commit/c06d1d4))
* fix(package): update superagent to version 5.0.2 ([76c073b](https://github.com/entrecode/ec.sdk/commit/76c073b))
* chore(package): update lockfile package-lock.json ([f534ec8](https://github.com/entrecode/ec.sdk/commit/f534ec8))



## <small>0.19.3 (2019-03-29)</small>

* release version 0.19.3 ([8dca5f7](https://github.com/entrecode/ec.sdk/commit/8dca5f7))
* feat: possibly more vebose 5xx errors ([3ef912c](https://github.com/entrecode/ec.sdk/commit/3ef912c))
* test: remove node 6 from travis ([f28ac94](https://github.com/entrecode/ec.sdk/commit/f28ac94))



## <small>0.19.2 (2019-03-26)</small>

* release version 0.19.2 ([a69caf6](https://github.com/entrecode/ec.sdk/commit/a69caf6))
* feat: add method and path to non json errors ([b159ae5](https://github.com/entrecode/ec.sdk/commit/b159ae5))
* feat: update ec.errors with new error 002 ([f077970](https://github.com/entrecode/ec.sdk/commit/f077970))
* chore: prettier applied to all files ([788af11](https://github.com/entrecode/ec.sdk/commit/788af11))



## <small>0.19.1 (2019-03-25)</small>

* release version 0.19.1 ([27de743](https://github.com/entrecode/ec.sdk/commit/27de743))
* feat: memory only fieldConfig cache SDK-96 ([ee955df](https://github.com/entrecode/ec.sdk/commit/ee955df))



## 0.19.0 (2019-03-25)

* release version 0.19.0 ([83e89e7](https://github.com/entrecode/ec.sdk/commit/83e89e7))
* SDK-118 add _count to filter options ([08f13a0](https://github.com/entrecode/ec.sdk/commit/08f13a0))
* feat: send _list with all entryList requests SDK-117 ([ab5e19a](https://github.com/entrecode/ec.sdk/commit/ab5e19a))


### BREAKING CHANGE

* PublicAPI#entryList will send `_list=true` with all requests.

This will only work with DataManager `^0.20.0`. There is no change in your code needed, but this will fail on DataMAnager `<0.20.0`.


## <small>0.18.7 (2019-03-22)</small>

* release version 0.18.7 ([8e86e91](https://github.com/entrecode/ec.sdk/commit/8e86e91))
* Revert "feat: getFieldConfig caching SDK-94" ([a445e84](https://github.com/entrecode/ec.sdk/commit/a445e84))



## <small>0.18.6 (2019-03-18)</small>

* release version 0.18.6 ([6adc2f9](https://github.com/entrecode/ec.sdk/commit/6adc2f9))
* feat: adds pagination for HistoryEvents SDK-116 ([93ad07d](https://github.com/entrecode/ec.sdk/commit/93ad07d))
* feat: create PublicAPI from uuid SDK-107 ([010c89c](https://github.com/entrecode/ec.sdk/commit/010c89c))
* feat: getFieldConfig caching SDK-94 ([3d0dd39](https://github.com/entrecode/ec.sdk/commit/3d0dd39))



## <small>0.18.5 (2019-03-14)</small>

* release version 0.18.5 ([c51f376](https://github.com/entrecode/ec.sdk/commit/c51f376))
* fix: EDITOR-285 roles should use title in lite resource ([9697829](https://github.com/entrecode/ec.sdk/commit/9697829))



## <small>0.18.4 (2019-03-11)</small>

* release version 0.18.4 ([bb20e49](https://github.com/entrecode/ec.sdk/commit/bb20e49))
* feat: edit of blocked state in DMAccountResource ([647c62b](https://github.com/entrecode/ec.sdk/commit/647c62b))
* chore: fix changelog ([d95a498](https://github.com/entrecode/ec.sdk/commit/d95a498))



## <small>0.18.3 (2019-03-08)</small>

* release version 0.18.3 ([8a75281](https://github.com/entrecode/ec.sdk/commit/8a75281))
* feat: SDK-115 adds name to group mock ([5d359dc](https://github.com/entrecode/ec.sdk/commit/5d359dc))
* feat: SDK-117 support blocked in dm accounts ([c042e78](https://github.com/entrecode/ec.sdk/commit/c042e78))
* test: SDK-115 adds tests to group for name property ([33bc0d7](https://github.com/entrecode/ec.sdk/commit/33bc0d7))



## <small>0.18.2 (2019-02-18)</small>

* release version 0.18.2 ([80cd2de](https://github.com/entrecode/ec.sdk/commit/80cd2de))
* fix: adds missing property accountsCount to RoleResource ([95840f6](https://github.com/entrecode/ec.sdk/commit/95840f6))



## <small>0.18.1 (2019-02-15)</small>

* release version 0.18.1 ([bcecb68](https://github.com/entrecode/ec.sdk/commit/bcecb68))
* fix: name of LiteRoleResource ([0cf9403](https://github.com/entrecode/ec.sdk/commit/0cf9403))



## 0.18.0 (2019-02-07)

* release version 0.18.0 ([84ae43f](https://github.com/entrecode/ec.sdk/commit/84ae43f))
* feat: Edit role membership in DMAccountResource SDK-113 ([fd0b3fb](https://github.com/entrecode/ec.sdk/commit/fd0b3fb))
* feat: implement History v3 SDK-114 ([da188c2](https://github.com/entrecode/ec.sdk/commit/da188c2))
* feat: RoleResource using DMAccountList now. Accounts are not embedded anymore. ([9e09e7d](https://github.com/entrecode/ec.sdk/commit/9e09e7d))
* style: formatting of mock jsons ([f6dd6c6](https://github.com/entrecode/ec.sdk/commit/f6dd6c6))
* refactor: remove unused code in AccountResource ([40baf3a](https://github.com/entrecode/ec.sdk/commit/40baf3a))


### BREAKING CHANGE

* History API v2 Support will be removed with this release.

You will need to use #getEvents() instead of #getPastEvents(). The signature of HistoryEvents and HistoryEvent has changed! Support for EventSource is currently disabled.

Before:

```js
const history = await dataManager.getPastEvents();
history.map(console.log);
```

After:

```js
const history = await dataManager.getEvents();
history.items.map(console.log);
```
* RoleResource does not have a account property anymore. Must use RoleResource#accountList() or roleResource#resourceList('dmAccount', options).

Before:

```js
const role = await dm.role(id);
role.accounts.map(console.log);
```

After:

```js
const role = await dm.role(id);
const accounts = await role.accountList();
accounts.map(console.log) // Note: This is ListResource#map() not Array#map()
```


## <small>0.17.21 (2019-02-04)</small>

* release version 0.17.21 ([f29fb66](https://github.com/entrecode/ec.sdk/commit/f29fb66))
* fix: TokenList in AccountResource with filter ([3e9a0ad](https://github.com/entrecode/ec.sdk/commit/3e9a0ad))
* fix(package): update @types/validator to version 10.9.0 ([414d1eb](https://github.com/entrecode/ec.sdk/commit/414d1eb))
* chore(package): update lockfile package-lock.json ([cb8567c](https://github.com/entrecode/ec.sdk/commit/cb8567c))
* chore(package): update lockfile package-lock.json ([030f6b4](https://github.com/entrecode/ec.sdk/commit/030f6b4))
* chore(package): update sinon to version 7.2.3 ([74049b5](https://github.com/entrecode/ec.sdk/commit/74049b5))



## <small>0.17.20 (2019-02-01)</small>

* release version 0.17.20 ([6e23487](https://github.com/entrecode/ec.sdk/commit/6e23487))
* chore: remove direct highlight dependency ([6e15f0d](https://github.com/entrecode/ec.sdk/commit/6e15f0d))
* feat: add token list to resources in AccountResource SDK-111 ([e3d2e43](https://github.com/entrecode/ec.sdk/commit/e3d2e43))
* feat: getter and setter for GroupResource#account ([560cbf8](https://github.com/entrecode/ec.sdk/commit/560cbf8))



## <small>0.17.19 (2019-01-29)</small>

* added cheatsheet ([9ff3a6e](https://github.com/entrecode/ec.sdk/commit/9ff3a6e))
* CMS-3178: adds method and url to Problem ([dcbac06](https://github.com/entrecode/ec.sdk/commit/dcbac06))
* release version 0.17.19 ([4131a19](https://github.com/entrecode/ec.sdk/commit/4131a19))
* SDK-104 add original stack to Problem ([8bac352](https://github.com/entrecode/ec.sdk/commit/8bac352))
* SDK-105 add doc for setter in platform resource ([699ec78](https://github.com/entrecode/ec.sdk/commit/699ec78))
* fix: fix ListResource#find type errors ([a784a33](https://github.com/entrecode/ec.sdk/commit/a784a33))
* fix: typings on PublicAPI#entry ([24c8270](https://github.com/entrecode/ec.sdk/commit/24c8270))
* chore: update dependencies ([ae89328](https://github.com/entrecode/ec.sdk/commit/ae89328))



## <small>0.17.18 (2018-11-30)</small>

* release version 0.17.18 ([063f9c7](https://github.com/entrecode/ec.sdk/commit/063f9c7))
* fix: resource loading with additional params ([deb68de](https://github.com/entrecode/ec.sdk/commit/deb68de))



## <small>0.17.17 (2018-11-30)</small>

* release version 0.17.17 ([a2dfcdc](https://github.com/entrecode/ec.sdk/commit/a2dfcdc))
* fix: adds wildcard type to fieldDefinition ([4befdb8](https://github.com/entrecode/ec.sdk/commit/4befdb8))
* fix(package): update superagent to version 4.0.0 ([782af85](https://github.com/entrecode/ec.sdk/commit/782af85))
* chore: switched to prettier code formatting ([0befe8d](https://github.com/entrecode/ec.sdk/commit/0befe8d))
* chore(package): update @types/node to version 10.12.10 ([3fc6da9](https://github.com/entrecode/ec.sdk/commit/3fc6da9))
* chore(package): update lockfile package-lock.json ([b623dd4](https://github.com/entrecode/ec.sdk/commit/b623dd4))
* chore(package): update lockfile package-lock.json ([250bc0c](https://github.com/entrecode/ec.sdk/commit/250bc0c))



## <small>0.17.16 (2018-11-27)</small>

* release version 0.17.16 ([cfb25fc](https://github.com/entrecode/ec.sdk/commit/cfb25fc))
* fix: typings of getFieldConfig fixed SDK-101 ([6dc914d](https://github.com/entrecode/ec.sdk/commit/6dc914d))
* doc: optimized type docs, SDK-90 and CMS-3153 ([343f59e](https://github.com/entrecode/ec.sdk/commit/343f59e))
* docs: adds missing type to PublicAPI#entry ([92d4833](https://github.com/entrecode/ec.sdk/commit/92d4833))



## <small>0.17.15 (2018-11-26)</small>

* release version 0.17.15 ([016bfc8](https://github.com/entrecode/ec.sdk/commit/016bfc8))
* refactor: optimized bugfix of fex and ruben ([84c848e](https://github.com/entrecode/ec.sdk/commit/84c848e))
* fix: resourceList filter with id.search SDK-102 ([c2098ad](https://github.com/entrecode/ec.sdk/commit/c2098ad))



## <small>0.17.14 (2018-11-23)</small>

* changed hard coded publicTagList relation ([d55a082](https://github.com/entrecode/ec.sdk/commit/d55a082))
* release version 0.17.14 ([73ea530](https://github.com/entrecode/ec.sdk/commit/73ea530))



## <small>0.17.13 (2018-11-23)</small>

* fixed tag list relation (ec:api/tags -> ec:tag) ([51d0f43](https://github.com/entrecode/ec.sdk/commit/51d0f43))
* release version 0.17.13 ([d97b5f2](https://github.com/entrecode/ec.sdk/commit/d97b5f2))



## <small>0.17.12 (2018-11-15)</small>

* release version 0.17.12 ([f8dc626](https://github.com/entrecode/ec.sdk/commit/f8dc626))
* chore: updated package-lock ([8425fda](https://github.com/entrecode/ec.sdk/commit/8425fda))



## <small>0.17.11 (2018-11-15)</small>

* adds tags to available resources in public api ([583b416](https://github.com/entrecode/ec.sdk/commit/583b416))
* release version 0.17.11 ([bf5d853](https://github.com/entrecode/ec.sdk/commit/bf5d853))
* chore: updates dependencies ([0adbd66](https://github.com/entrecode/ec.sdk/commit/0adbd66))
* chore: use npm install not npm ci in travis builds ([671ff15](https://github.com/entrecode/ec.sdk/commit/671ff15))
* feat: tag and tag list on PublicAPI SDK-98 ([d1580fe](https://github.com/entrecode/ec.sdk/commit/d1580fe))



## <small>0.17.10 (2018-11-08)</small>

* release version 0.17.10 ([92281e2](https://github.com/entrecode/ec.sdk/commit/92281e2))
* feakt: support for auth api aka. magic link login DEAL-441 ([e5e4a05](https://github.com/entrecode/ec.sdk/commit/e5e4a05))
* feat: SDK-95 typings for field definition ([2bde2f8](https://github.com/entrecode/ec.sdk/commit/2bde2f8))
* feat: SDK-97 get single entry with filter ([0220234](https://github.com/entrecode/ec.sdk/commit/0220234))



## <small>0.17.9 (2018-10-16)</small>

* release version 0.17.9 ([7dbbfd6](https://github.com/entrecode/ec.sdk/commit/7dbbfd6))
* chore: fix doc build with highlight.js ([2e2d2f1](https://github.com/entrecode/ec.sdk/commit/2e2d2f1))
* chore: updated dependencies ([4f7e0cc](https://github.com/entrecode/ec.sdk/commit/4f7e0cc))
* chore: updates json-schema-remote ([64046dc](https://github.com/entrecode/ec.sdk/commit/64046dc))



## <small>0.17.8 (2018-10-05)</small>

* release version 0.17.8 ([1028d0a](https://github.com/entrecode/ec.sdk/commit/1028d0a))
* SDK-93 locale optional in PublicAssetResource ([db77ce9](https://github.com/entrecode/ec.sdk/commit/db77ce9))



## <small>0.17.7 (2018-09-28)</small>

* release version 0.17.7 ([735e981](https://github.com/entrecode/ec.sdk/commit/735e981))
* fix: dirty detection on JSON fields SDK-92 ([646fa72](https://github.com/entrecode/ec.sdk/commit/646fa72))
* chore: patchday ([cb81cd1](https://github.com/entrecode/ec.sdk/commit/cb81cd1))



## <small>0.17.6 (2018-09-14)</small>

* release version 0.17.6 ([810bfa6](https://github.com/entrecode/ec.sdk/commit/810bfa6))
* chore: updated traverson with react support ([69ff5c3](https://github.com/entrecode/ec.sdk/commit/69ff5c3))



## <small>0.17.5 (2018-09-10)</small>

* release version 0.17.5 ([2511de3](https://github.com/entrecode/ec.sdk/commit/2511de3))
* chore: use babelify@8 ([4f15d8a](https://github.com/entrecode/ec.sdk/commit/4f15d8a))



## <small>0.17.4 (2018-09-10)</small>

* release version 0.17.4 ([249944a](https://github.com/entrecode/ec.sdk/commit/249944a))
* fix: typescript strict option fixes ([873be28](https://github.com/entrecode/ec.sdk/commit/873be28))



## <small>0.17.3 (2018-09-06)</small>

* release version 0.17.3 ([6afb9ee](https://github.com/entrecode/ec.sdk/commit/6afb9ee))
* fix: also import Symbol polyfill in Resources ([d36067f](https://github.com/entrecode/ec.sdk/commit/d36067f))



## <small>0.17.2 (2018-09-03)</small>

* release version 0.17.2 ([de7a6d5](https://github.com/entrecode/ec.sdk/commit/de7a6d5))
* fix: handling of DMAsset and PublicAsset Resources ([9fac177](https://github.com/entrecode/ec.sdk/commit/9fac177))
* chore: adds npm i to release script ([d3e38ed](https://github.com/entrecode/ec.sdk/commit/d3e38ed))
* chore: move npm to correct location ([f77ae0e](https://github.com/entrecode/ec.sdk/commit/f77ae0e))
* chore: updated package-lock ([f650051](https://github.com/entrecode/ec.sdk/commit/f650051))



## <small>0.17.1 (2018-09-03)</small>

* release version 0.17.1 ([b305810](https://github.com/entrecode/ec.sdk/commit/b305810))
* fix: adds Symbol polyfill for react ([a82a03b](https://github.com/entrecode/ec.sdk/commit/a82a03b))
* fix: use new version of traverson without nextTick ([d14351a](https://github.com/entrecode/ec.sdk/commit/d14351a))



## 0.17.0 (2018-08-31)

* release version 0.17.0 ([a7d8df8](https://github.com/entrecode/ec.sdk/commit/a7d8df8))
* fix: removed eventsource dependency to support react ([a68dff8](https://github.com/entrecode/ec.sdk/commit/a68dff8))
* doc: fixed typo ([91aba46](https://github.com/entrecode/ec.sdk/commit/91aba46))


### BREAKING CHANGE

* This change will break usage when using HistoryEvents. You will need to
inject 'eventsource/lib/eventsource-polyfill' manually in you project.

before:
```js
import { DataManager } from 'ec.sdk';

const dmApi = new DataManager();

const dm = await dmApi.dataManager(dmID);
const history = await dm.newHistory();
```

after:
```js
import { DataManager } from 'ec.sdk';
import * as EventSource from  'eventsource/lib/eventsource-polyfill';

DataManager.enableHistoryEvents(EventSource);

const dmApi = new DataManager();

const dm = await dmApi.dataManager(dmID);
const history = await dm.newHistory();
```


## <small>0.16.28 (2018-08-27)</small>

* release version 0.16.28 ([99f72ea](https://github.com/entrecode/ec.sdk/commit/99f72ea))
* fix: do not use assert from node, use deep-equal instead ([3772680](https://github.com/entrecode/ec.sdk/commit/3772680))
* chore: updated npm access key in travis ([8000fcd](https://github.com/entrecode/ec.sdk/commit/8000fcd))



## <small>0.16.26 (2018-08-03)</small>

* release version 0.16.26 ([4b1493c](https://github.com/entrecode/ec.sdk/commit/4b1493c))
* fix: safe put header names ([c119745](https://github.com/entrecode/ec.sdk/commit/c119745))



## <small>0.16.25 (2018-07-31)</small>

* release version 0.16.25 ([29e6e96](https://github.com/entrecode/ec.sdk/commit/29e6e96))
* fix: use templated schema in invite resource ([2a22622](https://github.com/entrecode/ec.sdk/commit/2a22622))



## <small>0.16.24 (2018-07-27)</small>

* release version 0.16.24 ([a074176](https://github.com/entrecode/ec.sdk/commit/a074176))
* feat: setAccounts in GroupResource to replace all accounts SDK-83 ([0d59faa](https://github.com/entrecode/ec.sdk/commit/0d59faa))



## <small>0.16.23 (2018-07-24)</small>

* release version 0.16.23 ([6937973](https://github.com/entrecode/ec.sdk/commit/6937973))
* feat: deduplicate flag in DMAsset upload ([c8de97d](https://github.com/entrecode/ec.sdk/commit/c8de97d))
* chore: adds new npm token token to travis deploy ([ef52f68](https://github.com/entrecode/ec.sdk/commit/ef52f68))



## <small>0.16.22 (2018-07-13)</small>

* release version 0.16.22 ([2563116](https://github.com/entrecode/ec.sdk/commit/2563116))
* feat: uri encode publicAPI query strings SDK-81 ([2006fb2](https://github.com/entrecode/ec.sdk/commit/2006fb2))



## <small>0.16.21 (2018-07-09)</small>

* release version 0.16.21 ([33e9e9e](https://github.com/entrecode/ec.sdk/commit/33e9e9e))
* feat: add/remove Accounts and removePermission(s) from Group SDK-78 ([a0846f4](https://github.com/entrecode/ec.sdk/commit/a0846f4))
* feat: create invites without options ([65205bd](https://github.com/entrecode/ec.sdk/commit/65205bd))
* test: tests for proper invite resource ([1d2f366](https://github.com/entrecode/ec.sdk/commit/1d2f366))
* doc: sorting of invites resources ([1ac55b5](https://github.com/entrecode/ec.sdk/commit/1ac55b5))



## <small>0.16.20 (2018-07-06)</small>

* release version 0.16.20 ([5497ab6](https://github.com/entrecode/ec.sdk/commit/5497ab6))
* fix: invite creation ([d5202bb](https://github.com/entrecode/ec.sdk/commit/d5202bb))



## <small>0.16.19 (2018-07-06)</small>

* release version 0.16.19 ([509d3b6](https://github.com/entrecode/ec.sdk/commit/509d3b6))
* feat: invites as proper resources SDK-79 ([9c2f97b](https://github.com/entrecode/ec.sdk/commit/9c2f97b))



## <small>0.16.18 (2018-07-04)</small>

* release version 0.16.18 ([b457c25](https://github.com/entrecode/ec.sdk/commit/b457c25))
* fix: create resolved entry with levels with schemas ([79bb10c](https://github.com/entrecode/ec.sdk/commit/79bb10c))



## <small>0.16.17 (2018-07-04)</small>

* release version 0.16.17 ([ce78bc7](https://github.com/entrecode/ec.sdk/commit/ce78bc7))
* fix: level reload of EntryResources ([1fe4a46](https://github.com/entrecode/ec.sdk/commit/1fe4a46))
* fix: typings for list map, find, filter ([c9e94b0](https://github.com/entrecode/ec.sdk/commit/c9e94b0))
* feat: fieldConfig in PublicAPI SDK-77 ([28e42db](https://github.com/entrecode/ec.sdk/commit/28e42db))



## <small>0.16.16 (2018-06-22)</small>

* release version 0.16.16 ([cfcee62](https://github.com/entrecode/ec.sdk/commit/cfcee62))
* fix: token response handling in signup ([017b881](https://github.com/entrecode/ec.sdk/commit/017b881))



## <small>0.16.15 (2018-06-22)</small>

* release version 0.16.15 ([03bd576](https://github.com/entrecode/ec.sdk/commit/03bd576))
* fix: signup with clientID rest should use json posts ([7e31b5d](https://github.com/entrecode/ec.sdk/commit/7e31b5d))



## <small>0.16.14 (2018-06-19)</small>

* release version 0.16.14 ([89e486e](https://github.com/entrecode/ec.sdk/commit/89e486e))
* feat: entry reload with levels support ([cf03985](https://github.com/entrecode/ec.sdk/commit/cf03985))



## <small>0.16.13 (2018-06-15)</small>

* release version 0.16.13 ([c85eef4](https://github.com/entrecode/ec.sdk/commit/c85eef4))
* fix: remove additional properties from toOriginal, in validate now ([cd84a4a](https://github.com/entrecode/ec.sdk/commit/cd84a4a))



## <small>0.16.12 (2018-06-14)</small>

* release version 0.16.12 ([3358558](https://github.com/entrecode/ec.sdk/commit/3358558))
* fix: all filter with space instead of + ([67b5746](https://github.com/entrecode/ec.sdk/commit/67b5746))
* chore: updated package-lock ([1957474](https://github.com/entrecode/ec.sdk/commit/1957474))
* chore(package): update sinon to version 6.0.0 ([c5dadfb](https://github.com/entrecode/ec.sdk/commit/c5dadfb))



## <small>0.16.11 (2018-06-08)</small>

* release version 0.16.11 ([4dee7c0](https://github.com/entrecode/ec.sdk/commit/4dee7c0))
* fix: history in entries linkt not found SDK-61 ([a8f6f60](https://github.com/entrecode/ec.sdk/commit/a8f6f60))



## <small>0.16.10 (2018-06-07)</small>

* release version 0.16.10 ([fb78a4e](https://github.com/entrecode/ec.sdk/commit/fb78a4e))
* doc: more doc for cookie handling ([1380f2a](https://github.com/entrecode/ec.sdk/commit/1380f2a))
* chore: updated package and package-lock ([2f09fe7](https://github.com/entrecode/ec.sdk/commit/2f09fe7))
* fix: compatibility with typescript 2.9.x SDK-75 ([24c8824](https://github.com/entrecode/ec.sdk/commit/24c8824))



## <small>0.16.9 (2018-06-04)</small>

* release version 0.16.9 ([dd42b00](https://github.com/entrecode/ec.sdk/commit/dd42b00))
* chore: patches, pin to typescript 2.8.x for now ([a4d2bfe](https://github.com/entrecode/ec.sdk/commit/a4d2bfe))



<a name="0.16.8"></a>
## <small>0.16.8 (2018-06-04)</small>

* release version 0.16.8 ([633f74d](https://github.com/entrecode/ec.sdk/commit/633f74d))
* updated doc ([592eec3](https://github.com/entrecode/ec.sdk/commit/592eec3))
* fix: should fix typecast errors SDK-74 ([477fd9b](https://github.com/entrecode/ec.sdk/commit/477fd9b))



<a name="0.16.7"></a>
## <small>0.16.7 (2018-05-29)</small>

* release version 0.16.7 ([c4a543b](https://github.com/entrecode/ec.sdk/commit/c4a543b))
* feat: add delete alias for Resource#del ([fe477b1](https://github.com/entrecode/ec.sdk/commit/fe477b1))
* feat: Core#setLocale for localisation of error output (where available) ([a0e5222](https://github.com/entrecode/ec.sdk/commit/a0e5222))
* feat: EntryList#getItem(n) and #getFirstItem() without typecast ([ad72872](https://github.com/entrecode/ec.sdk/commit/ad72872))
* feat: EventEmitter on a per environment base ([cc898ca](https://github.com/entrecode/ec.sdk/commit/cc898ca))
* feat: getFilterOptions for all shortened relations ([e39aa3a](https://github.com/entrecode/ec.sdk/commit/e39aa3a))
* feat: rebuildDoc und DataManagerResource ([b6a7d32](https://github.com/entrecode/ec.sdk/commit/b6a7d32))
* fix: spare request in PublicAPI#me() SDK-24 ([eac533d](https://github.com/entrecode/ec.sdk/commit/eac533d))



<a name="0.16.6"></a>
## <small>0.16.6 (2018-05-28)</small>

* release version 0.16.6 ([3711bbc](https://github.com/entrecode/ec.sdk/commit/3711bbc))
* feat: add url upload option for dmAssets ([3716c3d](https://github.com/entrecode/ec.sdk/commit/3716c3d))



<a name="0.16.5"></a>
## <small>0.16.5 (2018-05-28)</small>

* release version 0.16.5 ([a2cf4cb](https://github.com/entrecode/ec.sdk/commit/a2cf4cb))
* feat: assetGroupID property for DMAssets ([de8e969](https://github.com/entrecode/ec.sdk/commit/de8e969))



<a name="0.16.4"></a>
## <small>0.16.4 (2018-05-25)</small>

* release version 0.16.4 ([be2d5fd](https://github.com/entrecode/ec.sdk/commit/be2d5fd))
* feat: assetGroupList on PublicAPI root SDK-71 ([4484792](https://github.com/entrecode/ec.sdk/commit/4484792))
* feat: removed Account#createAPIKey ([be6536d](https://github.com/entrecode/ec.sdk/commit/be6536d))
* test: test for _fromEventNumber query param ([297d614](https://github.com/entrecode/ec.sdk/commit/297d614))
* fix: token in history as query param and make singleton SDK-69 SKD-70 SDK-43 ([00f4f1a](https://github.com/entrecode/ec.sdk/commit/00f4f1a))
* chore(package): update documentation to version 7.0.0 ([052d9d5](https://github.com/entrecode/ec.sdk/commit/052d9d5))


### BREAKING CHANGE

* removed duplicate function

before:
```js
const jwt = await accounts.createAPIKey();
```

after:
```js
const jwt = (await accounts.createApiToken()).jwt;
// has iat, exp and, accountID as well
```


<a name="0.16.3"></a>
## <small>0.16.3 (2018-05-22)</small>

* release version 0.16.3 ([614fda7](https://github.com/entrecode/ec.sdk/commit/614fda7))
* feat: adds pending, pendingUpdated, and created to DMAccountResource ([9fdae17](https://github.com/entrecode/ec.sdk/commit/9fdae17))



<a name="0.16.2"></a>
## <small>0.16.2 (2018-05-17)</small>

* added privacy link to docs ([84159f7](https://github.com/entrecode/ec.sdk/commit/84159f7))
* release version 0.16.2 ([bfac202](https://github.com/entrecode/ec.sdk/commit/bfac202))
* chore: add node 10 to travis ([60653a3](https://github.com/entrecode/ec.sdk/commit/60653a3))
* chore(package): update sinon to version 5.0.0 ([58d5475](https://github.com/entrecode/ec.sdk/commit/58d5475))
* fix: added missing properties to DataManagerResource SDK-65 ([a3584f6](https://github.com/entrecode/ec.sdk/commit/a3584f6))
* fix: default for environment when options is used SDK-63 ([5d3a787](https://github.com/entrecode/ec.sdk/commit/5d3a787))
* fix: fixed wrong typings in Build and Deployment Resources ([22272bd](https://github.com/entrecode/ec.sdk/commit/22272bd))
* fix: load of me() in PublicAPI did not reload properly SDK-32 ([b76e536](https://github.com/entrecode/ec.sdk/commit/b76e536))
* fix(package): update @types/node to version 10.0.3 ([ef273d4](https://github.com/entrecode/ec.sdk/commit/ef273d4))
* fix(package): update validator to version 10.0.0 ([ba3d20a](https://github.com/entrecode/ec.sdk/commit/ba3d20a))
* feat: standart error format for 5xx errors SDK-56 ([002b768](https://github.com/entrecode/ec.sdk/commit/002b768))



<a name="0.16.1"></a>
## <small>0.16.1 (2018-04-27)</small>




<a name="0.16.0"></a>
## 0.16.0 (2018-04-20)

*  feat: title property in DMAccountResource and LiteDMAccountResource ([2be7671](https://github.com/entrecode/ec.sdk/commit/2be7671))
* release version 0.16.0 ([497a6e5](https://github.com/entrecode/ec.sdk/commit/497a6e5))
* feat: LiteDMAccountResource in RoleResource ([d2ecc03](https://github.com/entrecode/ec.sdk/commit/d2ecc03))
* fix: isDirty detection for LiteRoleResources and LiteDMAccountResources ([960e94c](https://github.com/entrecode/ec.sdk/commit/960e94c))

### BREAKING CHANGE:

RoleResource's accounts field now has an array of LiteDMAccountResources not strings

before:
```js
const role = await dm.role(roleID);
console.info(role.accounts[0]); // logs uuid string
```

after:
```js
const role = await dm.role(roleID);
console.info(role.accounts[0].accountID); // logs uuid string
```

<a name="0.15.0"></a>
## 0.15.0 (2018-04-18)

* release version 0.15.0 ([de10b42](https://github.com/entrecode/ec.sdk/commit/de10b42))
* doc: doc for HistoryEvent ([6edfa19](https://github.com/entrecode/ec.sdk/commit/6edfa19))
* feat: LiteDMAccountResource and LiteRoleResource ([8f46c82](https://github.com/entrecode/ec.sdk/commit/8f46c82))


### BREAKING CHANGE

* introducing LiteDMAccountResource and LiteRoleResource, will break existing account/role fields

before:
```js
const entry: EntryResource = await loadEntry();
console.log(entry.account); // will log accountID
console.log(entry.role); // will log roleID
```

```js
const entry: EntryResource = await loadEntry();
console.log(entry.account.accountID); // will log accountID
console.log(entry.role.roleID); // will log roleID
```


<a name="0.14.2"></a>
## <small>0.14.2 (2018-04-18)</small>

* release version 0.14.2 ([8a647b0](https://github.com/entrecode/ec.sdk/commit/8a647b0))
* feat: HistoryEvents resource for past events ([29c86b6](https://github.com/entrecode/ec.sdk/commit/29c86b6))
* fix: body parsing of empty error responses SDK-55 ([d6b5820](https://github.com/entrecode/ec.sdk/commit/d6b5820))



<a name="0.14.1"></a>
## <small>0.14.1 (2018-04-16)</small>

* release version 0.14.1 ([981fc00](https://github.com/entrecode/ec.sdk/commit/981fc00))
* fix: DMClientResource getter and setter wrong ([123841d](https://github.com/entrecode/ec.sdk/commit/123841d))
* fix: when saving a resource only change object internals on !==204 response ([9574a60](https://github.com/entrecode/ec.sdk/commit/9574a60))



<a name="0.14.0"></a>
## 0.14.0 (2018-04-16)

* release version 0.14.0 ([0a34e00](https://github.com/entrecode/ec.sdk/commit/0a34e00))
* fix: removed duplicate create/signup anon function ([0038b75](https://github.com/entrecode/ec.sdk/commit/0038b75))
* fix: updated ec.errors to 0.2.0 to support transpiling ([dd69684](https://github.com/entrecode/ec.sdk/commit/dd69684))


### BREAKING CHANGE

* removed `signupAnonymous()` use `createAnonymous(validUntil)`.

before:
```js
const anon = await api.signupAnonymous();
api.setToken(anon);
```

after:
```js
const {jwt} = await api.createAnonymous();
api.setToken(jwt);
```


<a name="0.13.19"></a>
## <small>0.13.19 (2018-04-13)</small>

* release version 0.13.19 ([67e6bbf](https://github.com/entrecode/ec.sdk/commit/67e6bbf))
* feat: convert schema validation errors into entrecode error format SDK-4 SDK-6 ([5ca8d2c](https://github.com/entrecode/ec.sdk/commit/5ca8d2c))



<a name="0.13.18"></a>
## <small>0.13.18 (2018-04-10)</small>

* release version 0.13.18 ([e1310aa](https://github.com/entrecode/ec.sdk/commit/e1310aa))
* fix: toOriginal in EntryResource when values are undefined ([3e8163b](https://github.com/entrecode/ec.sdk/commit/3e8163b))



<a name="0.13.17"></a>
## <small>0.13.17 (2018-04-06)</small>

* release version 0.13.17 ([55bea2c](https://github.com/entrecode/ec.sdk/commit/55bea2c))
* feat: drop schemas on ModelResource#save ([9f6d007](https://github.com/entrecode/ec.sdk/commit/9f6d007))
* feat: negotiate local files in DMAssetResource SDK-40 ([d7b8381](https://github.com/entrecode/ec.sdk/commit/d7b8381))
* feat: support negotiating of assets neue in EntryResource SDK-42 ([7884bf1](https://github.com/entrecode/ec.sdk/commit/7884bf1))
* fix: call super instead of this ([5133fe8](https://github.com/entrecode/ec.sdk/commit/5133fe8))
* fix: fixed isDirty detection when linked type gettes were called ([8ac7b5d](https://github.com/entrecode/ec.sdk/commit/8ac7b5d))



<a name="0.13.15"></a>
## <small>0.13.15 (2018-03-28)</small>

* release version 0.13.15 ([0ee4a47](https://github.com/entrecode/ec.sdk/commit/0ee4a47))
* fix: fixed wrong imports ([2aae4f9](https://github.com/entrecode/ec.sdk/commit/2aae4f9))



<a name="0.13.14"></a>
## <small>0.13.14 (2018-03-28)</small>

* release version 0.13.14 ([6f1fb02](https://github.com/entrecode/ec.sdk/commit/6f1fb02))
* feat: newHistory for DataManagerResource, ModelResource, EntryResource, and PublicAPI ([6dfb8dd](https://github.com/entrecode/ec.sdk/commit/6dfb8dd))
* chore: applied new codestyle <3 ([fdd14bc](https://github.com/entrecode/ec.sdk/commit/fdd14bc))
* fix: removes dummy resource in Resources ([0352921](https://github.com/entrecode/ec.sdk/commit/0352921))



<a name="0.13.13"></a>
## <small>0.13.13 (2018-03-23)</small>

*  refactor: prepared history helper for usage in other resources than DataManager API Connector ([26051e5](https://github.com/entrecode/ec.sdk/commit/26051e5))
* 0.13.13 beta ([de14f3f](https://github.com/entrecode/ec.sdk/commit/de14f3f))
* release version 0.13.13 ([03b07b6](https://github.com/entrecode/ec.sdk/commit/03b07b6))
* chore: fixed some eslint errors ([1ec3f7b](https://github.com/entrecode/ec.sdk/commit/1ec3f7b))
* chore: removed trailing space in release.sh ([aeb20db](https://github.com/entrecode/ec.sdk/commit/aeb20db))
* chore: version 0.13.13-beta.3 ([e2e2866](https://github.com/entrecode/ec.sdk/commit/e2e2866))
* test: disabled history test, mocking invalid ([228b4f1](https://github.com/entrecode/ec.sdk/commit/228b4f1))
* feat: entryList, entry, dmAssetList, and dmAssetResource as generics ([6e82550](https://github.com/entrecode/ec.sdk/commit/6e82550))
* feat: make available relations accessible SDK-2 ([5fa4405](https://github.com/entrecode/ec.sdk/commit/5fa4405))
* feat: support DMAssets in EntryResource SDK-28 ([e5a8362](https://github.com/entrecode/ec.sdk/commit/e5a8362))
* refactor: even more tslint fixes ([0876cf9](https://github.com/entrecode/ec.sdk/commit/0876cf9))
* refactor: renamed generic asset into dmAsset ([c69e70e](https://github.com/entrecode/ec.sdk/commit/c69e70e))
* fix: relation for generic model list ([04266d2](https://github.com/entrecode/ec.sdk/commit/04266d2))



<a name="0.13.12"></a>
## <small>0.13.12 (2018-03-23)</small>

* release version 0.13.12 ([6898f1c](https://github.com/entrecode/ec.sdk/commit/6898f1c))
* fix: getting schema in PublicAPI of newly created model ([f42be81](https://github.com/entrecode/ec.sdk/commit/f42be81))
* chore: added shortid typings ([63378b9](https://github.com/entrecode/ec.sdk/commit/63378b9))
* refactor: applied codestyle ([d8a6f88](https://github.com/entrecode/ec.sdk/commit/d8a6f88))
* refactor: applied markdownlint ([ee2c38b](https://github.com/entrecode/ec.sdk/commit/ee2c38b))
* refactor: removed dummy relation, only add in tests ([e31e668](https://github.com/entrecode/ec.sdk/commit/e31e668))



<a name="0.13.11"></a>
## <small>0.13.11 (2018-03-23)</small>

* fixed regex in recognizing new assets ([c6ad916](https://github.com/entrecode/ec.sdk/commit/c6ad916))
* release version 0.13.11 ([e1da441](https://github.com/entrecode/ec.sdk/commit/e1da441))



<a name="0.13.10"></a>
## <small>0.13.10 (2018-03-22)</small>

* release version 0.13.10 ([7625c90](https://github.com/entrecode/ec.sdk/commit/7625c90))
* fix: DMAssetResource import ([88decbf](https://github.com/entrecode/ec.sdk/commit/88decbf))
* feat: dm-assets in assets getter for EntryResource ([614e492](https://github.com/entrecode/ec.sdk/commit/614e492))



<a name="0.13.9"></a>
## <small>0.13.9 (2018-03-22)</small>

* release version 0.13.9 ([43be39d](https://github.com/entrecode/ec.sdk/commit/43be39d))
* fix: options in createDmAsset must be string ([2390de8](https://github.com/entrecode/ec.sdk/commit/2390de8))



<a name="0.13.8"></a>
## <small>0.13.8 (2018-03-22)</small>

* release version 0.13.8 ([83587df](https://github.com/entrecode/ec.sdk/commit/83587df))
* feat: options in createDmAssets ([34a85f6](https://github.com/entrecode/ec.sdk/commit/34a85f6))
* chore: new package-lock ([e64031f](https://github.com/entrecode/ec.sdk/commit/e64031f))



<a name="0.13.7"></a>
## <small>0.13.7 (2018-03-21)</small>

* release version 0.13.7 ([ddc74f8](https://github.com/entrecode/ec.sdk/commit/ddc74f8))
* fix: travis build, missing --exit mocha option for coverage ([40e7db0](https://github.com/entrecode/ec.sdk/commit/40e7db0))



<a name="0.13.6"></a>
## <small>0.13.6 (2018-03-21)</small>

* release version 0.13.6 ([32124fc](https://github.com/entrecode/ec.sdk/commit/32124fc))
* fix: destructuring of getUrl response in newHistory ([d121bd4](https://github.com/entrecode/ec.sdk/commit/d121bd4))
* fix: fix single dmAsset requests ([62473cc](https://github.com/entrecode/ec.sdk/commit/62473cc))
* fix: use 'ec:dm-asset/by-id' for single dmAsset requests ([6dbc3a9](https://github.com/entrecode/ec.sdk/commit/6dbc3a9))
* fix: use polyfill import of EventSource ([7ee763a](https://github.com/entrecode/ec.sdk/commit/7ee763a))
* chore: add --exit flag to test scripts ([e4d22ca](https://github.com/entrecode/ec.sdk/commit/e4d22ca))
* feat: create History from DataManager Source ([3f1793e](https://github.com/entrecode/ec.sdk/commit/3f1793e))



<a name="0.13.5"></a>
## <small>0.13.5 (2018-03-12)</small>

* release version 0.13.5 ([4070efe](https://github.com/entrecode/ec.sdk/commit/4070efe))
* fix: renamed resource client to dmClients in DataManagerResource ([af9bfac](https://github.com/entrecode/ec.sdk/commit/af9bfac))



<a name="0.13.4"></a>
## <small>0.13.4 (2018-03-08)</small>

* release version 0.13.4 ([4331b16](https://github.com/entrecode/ec.sdk/commit/4331b16))
* feat: create API key in Accounts Connector ([624c1d3](https://github.com/entrecode/ec.sdk/commit/624c1d3))
* feat: register anonymous in PublicAPI ([360eee4](https://github.com/entrecode/ec.sdk/commit/360eee4))
* chore: fixed an issue with gitignore files ([bed0fdd](https://github.com/entrecode/ec.sdk/commit/bed0fdd))
* chore: new package lock ([f3c0352](https://github.com/entrecode/ec.sdk/commit/f3c0352))
* chore(package): update documentation to version 6.0.0 ([9167bc3](https://github.com/entrecode/ec.sdk/commit/9167bc3))
* chore(package): update sinon-chai to version 3.0.0 ([7578c07](https://github.com/entrecode/ec.sdk/commit/7578c07))
* chore(package): update webpack to version 4.0.0 ([643da38](https://github.com/entrecode/ec.sdk/commit/643da38))
* fix: rename assetGroup > asset into dmAsset ([5643373](https://github.com/entrecode/ec.sdk/commit/5643373))
* fix: renamed DataManagerResource accounts relation to dmAccounts SDK-8 ([3db5a6e](https://github.com/entrecode/ec.sdk/commit/3db5a6e))
* fix: throw proper error when using invalid model name SDK-18 ([5e61fa9](https://github.com/entrecode/ec.sdk/commit/5e61fa9))



<a name="0.13.3"></a>
## <small>0.13.3 (2018-03-07)</small>

* release version 0.13.3 ([87561eb](https://github.com/entrecode/ec.sdk/commit/87561eb))
* feat: PublicAPI#getDataManagerResource to obtain a DataManagerResource for this PublicAPI ([647caa4](https://github.com/entrecode/ec.sdk/commit/647caa4))



<a name="0.13.2"></a>
## <small>0.13.2 (2018-03-06)</small>

* release version 0.13.2 ([2359424](https://github.com/entrecode/ec.sdk/commit/2359424))
* fix: typo for datamanager export relation ([b4ae143](https://github.com/entrecode/ec.sdk/commit/b4ae143))



<a name="0.13.1"></a>
## <small>0.13.1 (2018-03-05)</small>

* release version 0.13.1 ([f22ec8a](https://github.com/entrecode/ec.sdk/commit/f22ec8a))
* fix: adds model config ([5faa70b](https://github.com/entrecode/ec.sdk/commit/5faa70b))
* doc: fixed filter example in DataManagerResource#accountList ([5b894f7](https://github.com/entrecode/ec.sdk/commit/5b894f7))



<a name="0.13.0"></a>
## 0.13.0 (2018-02-15)

* release version 0.13.0 ([2f05f98](https://github.com/entrecode/ec.sdk/commit/2f05f98))
* doc: documentation for stand-alone API Connectors :-) ([d99acbc](https://github.com/entrecode/ec.sdk/commit/d99acbc))
* feat: adds _modelTitle to LiteEntryResource ([e7f3c77](https://github.com/entrecode/ec.sdk/commit/e7f3c77))
* feat: optimized handling of token store. you can now create API Connectors not sharing their access  ([ce56ea6](https://github.com/entrecode/ec.sdk/commit/ce56ea6))
* chore: adds vscode settings ([4184006](https://github.com/entrecode/ec.sdk/commit/4184006))
* chore: more vscode stuff ([b67a630](https://github.com/entrecode/ec.sdk/commit/b67a630))
* chore: source maps in mocha tests ([4e93565](https://github.com/entrecode/ec.sdk/commit/4e93565))
* chore(package): update browserify to version 16.0.0 ([be00333](https://github.com/entrecode/ec.sdk/commit/be00333))
* refactor: eslint fixes ([7f7fbc1](https://github.com/entrecode/ec.sdk/commit/7f7fbc1))
* fix: string typos ([a14d962](https://github.com/entrecode/ec.sdk/commit/a14d962))


### BREAKING CHANGE

* Should not be a breaking change. But better save than sorry. ;-)

Before:

```js
// this will share the token with same shortID API Connectors
const api = new PublicAPI(shortID, 'live');
// this will share the token with all API Connectors
const api = new PublicAPI(shortID, 'live', true);
```

After:

```js
// new optional syntax, will not share token with anyone (and will not save as cookie)
const api = new PublicAPI(shortID, {
  environment: 'live',
  noCookie: true,
});
```


<a name="0.12.15"></a>
## <small>0.12.15 (2018-02-02)</small>

* release version 0.12.15 ([c3d21a6](https://github.com/entrecode/ec.sdk/commit/c3d21a6))
* fix: create relation with additional template param ([f888b2e](https://github.com/entrecode/ec.sdk/commit/f888b2e))
* fix: typo in createRelation of asset groups ([b1ac01f](https://github.com/entrecode/ec.sdk/commit/b1ac01f))



<a name="0.12.14"></a>
## <small>0.12.14 (2018-02-02)</small>

* fixed client resource name ([b630c6e](https://github.com/entrecode/ec.sdk/commit/b630c6e))
* fixed datasource and group links ([a8b9cc7](https://github.com/entrecode/ec.sdk/commit/a8b9cc7))
* release version 0.12.14 ([b978a99](https://github.com/entrecode/ec.sdk/commit/b978a99))
* fix: getAllPermissions when user has no groups ([fa69f80](https://github.com/entrecode/ec.sdk/commit/fa69f80))



<a name="0.12.13"></a>
## <small>0.12.13 (2018-02-02)</small>

* release version 0.12.13 ([9d5381e](https://github.com/entrecode/ec.sdk/commit/9d5381e))
* chore: package update ([22d9a43](https://github.com/entrecode/ec.sdk/commit/22d9a43))
* fix: added additionalTemplateParam to client and role ([c4363a8](https://github.com/entrecode/ec.sdk/commit/c4363a8))



<a name="0.12.12"></a>
## <small>0.12.12 (2018-02-01)</small>

* release version 0.12.12 ([455503d](https://github.com/entrecode/ec.sdk/commit/455503d))
* feat: safePut for EntryResources ([c05d060](https://github.com/entrecode/ec.sdk/commit/c05d060))
* fix: reset deprecation warning in sinon ([bc9577b](https://github.com/entrecode/ec.sdk/commit/bc9577b))



<a name="0.12.11"></a>
## 0.12.11 (2018-01-22)

* release version 0.12.11 ([455e535](https://github.com/entrecode/ec.sdk/commit/455e535))
* fix: destructuring of response in upload of AssetsNeue ([eb1ae0f](https://github.com/entrecode/ec.sdk/commit/eb1ae0f))



<a name="0.12.10"></a>
## 0.12.10 (2018-01-19)

* release version 0.12.10 ([d057d9a](https://github.com/entrecode/ec.sdk/commit/d057d9a))
* fix: additional template param handling on undefined options ([726ad97](https://github.com/entrecode/ec.sdk/commit/726ad97))



<a name="0.12.9"></a>
## 0.12.9 (2018-01-19)

* release version 0.12.9 ([c7f3d2c](https://github.com/entrecode/ec.sdk/commit/c7f3d2c))
* chore: package lock update ([30c26dc](https://github.com/entrecode/ec.sdk/commit/30c26dc))
* chore: package.json updates ([139ee21](https://github.com/entrecode/ec.sdk/commit/139ee21))
* chore(package): update mocha to version 5.0.0 ([50c64cb](https://github.com/entrecode/ec.sdk/commit/50c64cb))
* doc: another fix in the doc ([6634886](https://github.com/entrecode/ec.sdk/commit/6634886))
* doc: fixed typo in doc ([d87c3b7](https://github.com/entrecode/ec.sdk/commit/d87c3b7))
* fix: prefilled dataManagerID for DataManagerResource#assetList ([cff5c8a](https://github.com/entrecode/ec.sdk/commit/cff5c8a))



<a name="0.12.8"></a>
## 0.12.8 (2018-01-15)

* release version 0.12.8 ([ecd92a5](https://github.com/entrecode/ec.sdk/commit/ecd92a5))
* feat: also handle accepted answerf (ModelResource#purge) ([d4bfca5](https://github.com/entrecode/ec.sdk/commit/d4bfca5))



<a name="0.12.7"></a>
## 0.12.7 (2018-01-12)

* release version 0.12.7 ([8da7310](https://github.com/entrecode/ec.sdk/commit/8da7310))
* fix: additionalTemplateParam for DataManagerResource#resourceList('accounts'); ([7cc4410](https://github.com/entrecode/ec.sdk/commit/7cc4410))



<a name="0.12.6"></a>
## 0.12.6 (2018-01-12)

* release version 0.12.6 ([b606b03](https://github.com/entrecode/ec.sdk/commit/b606b03))
* fix: additional template properties for DataManagerResource#accountList ([3bb2d0f](https://github.com/entrecode/ec.sdk/commit/3bb2d0f))
* chore(package): update browserify to version 15.0.0 ([bd956c3](https://github.com/entrecode/ec.sdk/commit/bd956c3))



<a name="0.12.5"></a>
## 0.12.5 (2018-01-12)

* release version 0.12.5 ([807288a](https://github.com/entrecode/ec.sdk/commit/807288a))
* feat: model purge ([67c77ea](https://github.com/entrecode/ec.sdk/commit/67c77ea))



<a name="0.12.4"></a>
## 0.12.4 (2018-01-04)

* release version 0.12.4 ([a834a40](https://github.com/entrecode/ec.sdk/commit/a834a40))
* fix: handle 204 creation on entries and assets neue CMS-3030 ([22f4c0c](https://github.com/entrecode/ec.sdk/commit/22f4c0c))



<a name="0.12.3"></a>
## 0.12.3 (2017-12-21)

* release version 0.12.3 ([eab54b5](https://github.com/entrecode/ec.sdk/commit/eab54b5))
* refactor: dataManagerID in DataManager API Connector ([f585af7](https://github.com/entrecode/ec.sdk/commit/f585af7))
* refactor: improved regex for validating query params from template ([516ac57](https://github.com/entrecode/ec.sdk/commit/516ac57))



<a name="0.12.2"></a>
## 0.12.2 (2017-12-08)

* release version 0.12.2 ([f4d5ae3](https://github.com/entrecode/ec.sdk/commit/f4d5ae3))
* fix: create Entry with EntryResources (call .toOriginal()) CMS-3006 ([db7cc75](https://github.com/entrecode/ec.sdk/commit/db7cc75))
* fix: DataManager#dataManager fix camel case of id CMS-3013 ([8158661](https://github.com/entrecode/ec.sdk/commit/8158661))
* fix: use list-buster to create a list in PlatformResource#loadTargets() CMS-3018 ([58159b7](https://github.com/entrecode/ec.sdk/commit/58159b7))
* test: test for fields vs. unique vs. save bug, cannot reproduce :-( CMS-2994 ([292c07b](https://github.com/entrecode/ec.sdk/commit/292c07b))



<a name="0.12.1"></a>
## 0.12.1 (2017-11-30)

* release version 0.12.1 ([debe2d5](https://github.com/entrecode/ec.sdk/commit/debe2d5))
* fix: enumerable all the things ([0edd58b](https://github.com/entrecode/ec.sdk/commit/0edd58b))



<a name="0.12.0"></a>
# 0.12.0 (2017-11-30)

* release version 0.12.0 ([e2d1fa3](https://github.com/entrecode/ec.sdk/commit/e2d1fa3))
* feat: ListResource#find and ListResource#filter. CMS-3002 ([3286415](https://github.com/entrecode/ec.sdk/commit/3286415))



<a name="0.11.5"></a>
## 0.11.5 (2017-11-28)

* release version 0.11.5 ([55e8509](https://github.com/entrecode/ec.sdk/commit/55e8509))
* chore: updated release script so include newest changelog in docs ([36636ff](https://github.com/entrecode/ec.sdk/commit/36636ff))
* feat: initialize PublicAPI with url similar to old sdk CMS-3009 ([0100a72](https://github.com/entrecode/ec.sdk/commit/0100a72))
* docs: sort parameter for asset neue relations ([5a8d152](https://github.com/entrecode/ec.sdk/commit/5a8d152))



<a name="0.11.4"></a>
## 0.11.4 (2017-11-28)

* release version 0.11.4 ([573cd6e](https://github.com/entrecode/ec.sdk/commit/573cd6e))
* refactor: reworked all resources to use interface/class with defineProperties, should make all nice  ([0b4187a](https://github.com/entrecode/ec.sdk/commit/0b4187a))



<a name="0.11.3"></a>
## 0.11.3 (2017-11-27)

* release version 0.11.3 ([98d8950](https://github.com/entrecode/ec.sdk/commit/98d8950))
* fix: remove power-assert warnings from webpack builds ([c825822](https://github.com/entrecode/ec.sdk/commit/c825822))



<a name="0.11.2"></a>
## 0.11.2 (2017-11-21)

* release version 0.11.2 ([c218c62](https://github.com/entrecode/ec.sdk/commit/c218c62))
* feat: make list resources stringifyable, adds items property ([ad40192](https://github.com/entrecode/ec.sdk/commit/ad40192))



<a name="0.11.1"></a>
## 0.11.1 (2017-11-15)

* release version 0.11.1 ([8a0ac32](https://github.com/entrecode/ec.sdk/commit/8a0ac32))



<a name="0.11.0"></a>
# 0.11.0 (2017-11-15)

* release version 0.11.0 ([4bd537b](https://github.com/entrecode/ec.sdk/commit/4bd537b))
* refactor: only add built sources for npm package, should allow angular production builds ([fd1e4f2](https://github.com/entrecode/ec.sdk/commit/fd1e4f2))
* fix: typings for bestFile methods in DataManager API Connector ([92a9667](https://github.com/entrecode/ec.sdk/commit/92a9667))


### BREAKING CHANGE

* import for typescript projects changed from `src` to `lib`.

before:

```js
import { EntryResource } from 'ec.sdk/src/resources/publicAPI/EntryResource';
```

after:

```js
import { EntryResource } from 'ec.sdk/lib/resources/publicAPI/EntryResource';
```


<a name="0.10.2"></a>
## 0.10.2 (2017-11-15)

* release version 0.10.2 ([3633aea](https://github.com/entrecode/ec.sdk/commit/3633aea))
* fix: dirty detection did not handle complex types ([edf3155](https://github.com/entrecode/ec.sdk/commit/edf3155))
* fix: throw error when filterOptions are not an object ([f452c3e](https://github.com/entrecode/ec.sdk/commit/f452c3e))
* tests: tests for filterOptions not an object, response not a json ([957abe4](https://github.com/entrecode/ec.sdk/commit/957abe4))
* refactor: reduce duplicate code in helper ([cf5d4f2](https://github.com/entrecode/ec.sdk/commit/cf5d4f2))



<a name="0.10.1"></a>
## 0.10.1 (2017-11-10)

* release version 0.10.1 ([61fd0f4](https://github.com/entrecode/ec.sdk/commit/61fd0f4))
* feat: handle weird responses which are not a json ([33567eb](https://github.com/entrecode/ec.sdk/commit/33567eb))



<a name="0.10.0"></a>
# 0.10.0 (2017-11-09)

* release version 0.10.0 ([cd724b9](https://github.com/entrecode/ec.sdk/commit/cd724b9))
* fix: handle prefilled dataManagerID on assetGroup relations CMS-2986 ([cc343ac](https://github.com/entrecode/ec.sdk/commit/cc343ac))
* chore: package-lock update ([1249ca0](https://github.com/entrecode/ec.sdk/commit/1249ca0))
* chore: untrack .idea ([f7be172](https://github.com/entrecode/ec.sdk/commit/f7be172))
* chore: update gitignore ([ee95b09](https://github.com/entrecode/ec.sdk/commit/ee95b09))
* chore: updated idea config ([dd7051e](https://github.com/entrecode/ec.sdk/commit/dd7051e))
* test: dmAssetCreate tests ([b55c88a](https://github.com/entrecode/ec.sdk/commit/b55c88a))
* test: removed dangling comma node 6 doesn’t like ([e47fdd8](https://github.com/entrecode/ec.sdk/commit/e47fdd8))
* feat: adds AssetGroup resources and DMAsset resources (aka asset-neue) ([6606d43](https://github.com/entrecode/ec.sdk/commit/6606d43))
* feat: best file helper in PublicAPI support for assetsNeue ([2be785c](https://github.com/entrecode/ec.sdk/commit/2be785c))
* feat: createDMAsset returns DMAssetList directly ([2385356](https://github.com/entrecode/ec.sdk/commit/2385356))
* feat: createDMAssets, dmAsset and dmAssetList in PublicAPI ([543c8da](https://github.com/entrecode/ec.sdk/commit/543c8da))
* feat: DMAssetResource and AssetGroupResource CMS-2971 CMS-2972 ([292f74c](https://github.com/entrecode/ec.sdk/commit/292f74c))
* feat: file helper for DMAssetResource ([1e804ce](https://github.com/entrecode/ec.sdk/commit/1e804ce))



<a name="0.9.1"></a>
## 0.9.1 (2017-10-30)

* release version 0.9.1 ([8e9d81d](https://github.com/entrecode/ec.sdk/commit/8e9d81d))
* fix: fixed querystring typings ([2b46291](https://github.com/entrecode/ec.sdk/commit/2b46291))
* chore: patchday ([ecb6186](https://github.com/entrecode/ec.sdk/commit/ecb6186))



<a name="0.9.0"></a>
# 0.9.0 (2017-10-12)

* release version 0.9.0 ([1f55373](https://github.com/entrecode/ec.sdk/commit/1f55373))
* tests: add various tests ([5789c22](https://github.com/entrecode/ec.sdk/commit/5789c22))
* tests: missing tests for generic resource functions ([f8b0b0b](https://github.com/entrecode/ec.sdk/commit/f8b0b0b))
* feat: add warning when token could not be saven into cookie ([911c474](https://github.com/entrecode/ec.sdk/commit/911c474))
* feat: change email in PublicAPI ([335b4e7](https://github.com/entrecode/ec.sdk/commit/335b4e7))
* feat: create model in DataManagerResource CMS-2969 ([c832547](https://github.com/entrecode/ec.sdk/commit/c832547))
* feat: generic resource/list resource for Resources COM-77 ([3db40c0](https://github.com/entrecode/ec.sdk/commit/3db40c0))
* feat: generic resourceList() and resource() methods for API Connectors ([7d9a173](https://github.com/entrecode/ec.sdk/commit/7d9a173))
* feat: removed hardcoded urls in asset best file CMS-2942 ([2d9e5bb](https://github.com/entrecode/ec.sdk/commit/2d9e5bb))
* feat: request cache for permission checks ([87a76e7](https://github.com/entrecode/ec.sdk/commit/87a76e7))
* feat: start sync in model resource CMS-2967 ([7e4a309](https://github.com/entrecode/ec.sdk/commit/7e4a309))
* feat: throw on list requests with _levels parameter CMS-2963 ([2e23d21](https://github.com/entrecode/ec.sdk/commit/2e23d21))
* feat: validate functions for Resource and EntryResource(fields) CMS-2908 ([d481b4a](https://github.com/entrecode/ec.sdk/commit/d481b4a))
* chore: removed unused files ([d7e14d1](https://github.com/entrecode/ec.sdk/commit/d7e14d1))
* chore: updated package.json with json-schema-remote 1.3.1 ([fa474d9](https://github.com/entrecode/ec.sdk/commit/fa474d9))
* chore(package): update coveralls to version 3.0.0 ([a069fa2](https://github.com/entrecode/ec.sdk/commit/a069fa2))
* chore(package): update mocha to version 4.0.0 ([0d13d76](https://github.com/entrecode/ec.sdk/commit/0d13d76))
* chore(package): update sinon to version 4.0.0 ([28c2035](https://github.com/entrecode/ec.sdk/commit/28c2035))
* fix: adds string to typings for AssetList#download return type ([5229bf6](https://github.com/entrecode/ec.sdk/commit/5229bf6))
* fix: removed the hack for filter/filterOptions doc, found better solution ([44b6433](https://github.com/entrecode/ec.sdk/commit/44b6433))
* fix: resource not marked as dirty when set CMS-2938 ([c5ef0d7](https://github.com/entrecode/ec.sdk/commit/c5ef0d7))
* fix: wrong path for helper import ([d81a5ff](https://github.com/entrecode/ec.sdk/commit/d81a5ff))
* doc: use a hack to add filter/filterOptions to docs ([db0eb1a](https://github.com/entrecode/ec.sdk/commit/db0eb1a))
* test: fix typo in tests ([8131fb4](https://github.com/entrecode/ec.sdk/commit/8131fb4))



<a name="0.8.9"></a>
## 0.8.9 (2017-09-11)

*  docs: hide private createEntry and createList in docs ([88597d3](https://github.com/entrecode/ec.sdk/commit/88597d3))
* release version 0.8.9 ([8a0be83](https://github.com/entrecode/ec.sdk/commit/8a0be83))
* fix: adds typing for packageJson in helper.ts ([b6a4f39](https://github.com/entrecode/ec.sdk/commit/b6a4f39))



<a name="0.8.8"></a>
## 0.8.8 (2017-09-11)

* release version 0.8.8 ([5067bef](https://github.com/entrecode/ec.sdk/commit/5067bef))
* fix: define properties even if they are "missing" in EntryResource ([8947b00](https://github.com/entrecode/ec.sdk/commit/8947b00))



<a name="0.8.7"></a>
## 0.8.7 (2017-09-09)

* add caret to dependecy, update some, tested doc build ([a59ee77](https://github.com/entrecode/ec.sdk/commit/a59ee77))
* release version 0.8.7 ([f4731af](https://github.com/entrecode/ec.sdk/commit/f4731af))
* fix: fixed JSON.stringify of resource ([6d24b5e](https://github.com/entrecode/ec.sdk/commit/6d24b5e))
* fix: ListResource with enumerable properties and ts interface ([82b449c](https://github.com/entrecode/ec.sdk/commit/82b449c))
* fix: Public Resources with enumerable properties and ts interface ([cb3b1c9](https://github.com/entrecode/ec.sdk/commit/cb3b1c9))
* fix: reworked promise chain in Resource#save ([8348185](https://github.com/entrecode/ec.sdk/commit/8348185))
* refactor: AccountResource enumerable properties with ts interface ([9da0608](https://github.com/entrecode/ec.sdk/commit/9da0608))
* chore: updated idea config ([14851bb](https://github.com/entrecode/ec.sdk/commit/14851bb))
* chore(package): update documentation to version 5.3.1 ([8cf49eb](https://github.com/entrecode/ec.sdk/commit/8cf49eb))
* doc: fix filter object in PublicAPI example ([1788a73](https://github.com/entrecode/ec.sdk/commit/1788a73))



<a name="0.8.6"></a>
## 0.8.6 (2017-09-08)

* release version 0.8.6 ([4557528](https://github.com/entrecode/ec.sdk/commit/4557528))
* fix: cookieModifier handling of undefined values ([13c513d](https://github.com/entrecode/ec.sdk/commit/13c513d))



<a name="0.8.5"></a>
## 0.8.5 (2017-09-06)

* release version 0.8.5 ([3b232f6](https://github.com/entrecode/ec.sdk/commit/3b232f6))
* fix: unexported aliases ([0b91795](https://github.com/entrecode/ec.sdk/commit/0b91795))



<a name="0.8.4"></a>
## 0.8.4 (2017-09-06)

* release version 0.8.4 ([09aecc4](https://github.com/entrecode/ec.sdk/commit/09aecc4))
* doc: fixed wrong example in doc CMS-2921 ([cba26f4](https://github.com/entrecode/ec.sdk/commit/cba26f4))
* doc: rearranged methods for proper sorting in doc ([5f8234c](https://github.com/entrecode/ec.sdk/commit/5f8234c))
* doc: reworked doc introduction and API connectors CMS-2923 ([9493512](https://github.com/entrecode/ec.sdk/commit/9493512))
* feat: getOriginal() for [Public]AssetResources ([3aeb51b](https://github.com/entrecode/ec.sdk/commit/3aeb51b))



<a name="0.8.3"></a>
## 0.8.3 (2017-09-04)

* release version 0.8.3 ([4258ea0](https://github.com/entrecode/ec.sdk/commit/4258ea0))
* chore: release script back to working version ([675d1a8](https://github.com/entrecode/ec.sdk/commit/675d1a8))
* feat: DataManagerResource#getPublicAPI() for creating a PublicAPI from Data Manager CMS-2933 ([62df352](https://github.com/entrecode/ec.sdk/commit/62df352))



<a name="0.8.2"></a>
## 0.8.2 (2017-09-04)

* chore: dot reporter for tests ([66b552c](https://github.com/entrecode/ec.sdk/commit/66b552c))
* chore: package patches, new package-lock ([b9b58b1](https://github.com/entrecode/ec.sdk/commit/b9b58b1))
* chore(package): update documentation to version 5.3.0 ([ce7d408](https://github.com/entrecode/ec.sdk/commit/ce7d408))
* fix: changelog mix up ([1894f89](https://github.com/entrecode/ec.sdk/commit/1894f89))
* fix: main file fix, browser build fix ([c31adf6](https://github.com/entrecode/ec.sdk/commit/c31adf6))
* fix: manually create index.js to match index.js in root dir ([1a49999](https://github.com/entrecode/ec.sdk/commit/1a49999))
* fix: typings fix for event listeners ([d1e6744](https://github.com/entrecode/ec.sdk/commit/d1e6744))
* refactor: getter setter instead of Object.defineProperty for API Connectors an PublicAPI CMS-2932 ([74b6df2](https://github.com/entrecode/ec.sdk/commit/74b6df2))
* refactor: moved index into root directory ([5df4f1e](https://github.com/entrecode/ec.sdk/commit/5df4f1e))
* refactor: switch to proper getter/setter CMS-2932 ([ca04bc0](https://github.com/entrecode/ec.sdk/commit/ca04bc0))



<a name="0.8.1"></a>
## 0.8.1 (2017-09-01)

* refactor: do not export Symbols use Symbol.for(…) ([aef1353](https://github.com/entrecode/ec.sdk/commit/aef1353))
* refactor: environment type belongs to Core not ListResource ([a502a1d](https://github.com/entrecode/ec.sdk/commit/a502a1d))
* refactor: PublicAssetResource#resolve to Resource#resolve CMS-2927 ([25154bb](https://github.com/entrecode/ec.sdk/commit/25154bb))
* refactor: use this.getLinks and similar instead of this[resourceSymbol].links etc. ([fbd014a](https://github.com/entrecode/ec.sdk/commit/fbd014a))
* feat: ListResources are now iterable CMS-2929 ([6f1e0d7](https://github.com/entrecode/ec.sdk/commit/6f1e0d7))
* chore: updated release script for improved conventional changelog version ([45eed87](https://github.com/entrecode/ec.sdk/commit/45eed87))
* release version 0.8.0 ([b72fb46](https://github.com/entrecode/ec.sdk/commit/b72fb46))



<a name="0.8.0"></a>
# 0.8.0 (2017-09-01)

* refactor: major refactor. switched sources to typescript to get rid of extra typings files. ([cfc9a4e](https://github.com/entrecode/ec.sdk/commit/cfc9a4e))
* release version 0.7.1 ([91387e4](https://github.com/entrecode/ec.sdk/commit/91387e4))
* fix: count properties when PublicAssetResource is resolved ([3e5496e](https://github.com/entrecode/ec.sdk/commit/3e5496e))
* fix: getter/setter for linked types must handle missing links/embeds CMS-2924 ([9634ec1](https://github.com/entrecode/ec.sdk/commit/9634ec1))
* revert: chore: documentation alphabetically CMS-2922 ([ff2154c](https://github.com/entrecode/ec.sdk/commit/ff2154c))
* chore: changelog fix for breaking change ([527c7d8](https://github.com/entrecode/ec.sdk/commit/527c7d8))
* chore: documentation alphabetically CMS-2922 ([14d29cd](https://github.com/entrecode/ec.sdk/commit/14d29cd))


### BREAKING CHANGE

* All import statements will change with this update. Also note that some bug were fixed during the refactor. Those also include some typos in function names, but only of functions I'm certain nobody is using. :-D

Before:

```js
// …
import { AccountResource } from 'ec.sdk/typings/resources/accounts/AccountResource';
// …
```

After:

```js
// …
import AccountResource from 'ec.sdk/src/resources/accounts/AccountResource';
// …
```


<a name="0.7.1"></a>
## 0.7.1 (2017-08-29)

* release version 0.7.1 ([91387e4](https://github.com/entrecode/ec.sdk/commit/91387e4))
* fix: count properties when PublicAssetResource is resolved ([3e5496e](https://github.com/entrecode/ec.sdk/commit/3e5496e))
* fix: getter/setter for linked types must handle missing links/embeds CMS-2924 ([9634ec1](https://github.com/entrecode/ec.sdk/commit/9634ec1))
* revert: chore: documentation alphabetically CMS-2922 ([ff2154c](https://github.com/entrecode/ec.sdk/commit/ff2154c))
* chore: changelog fix for breaking change ([527c7d8](https://github.com/entrecode/ec.sdk/commit/527c7d8))
* chore: documentation alphabetically CMS-2922 ([14d29cd](https://github.com/entrecode/ec.sdk/commit/14d29cd))



<a name="0.7.0"></a>
# 0.7.0 (2017-08-29)

* feat: allow createEntry with direct loading of nested elements CMS-2905 ([b7e0cd6](https://github.com/entrecode/ec.sdk/commit/b7e0cd6))
* feat: "Lite" PublicAssetResource for better handling of entries. Used for ec-form. ([88a3639](https://github.com/entrecode/ec.sdk/commit/88a3639))
* feat: LiteEntryResource for better handling of entry title. Used for ec-form. CMS-2 ([ec21a79](https://github.com/entrecode/ec.sdk/commit/ec21a79))
* release version 0.7.0 ([7d842ac](https://github.com/entrecode/ec.sdk/commit/7d842ac))
* refactor: manually set isResolved flag for PublicAssetResource ([b8ed06e](https://github.com/entrecode/ec.sdk/commit/b8ed06e))
* fix: another fix for those createAsset(s) typings 😀 ([18d00da](https://github.com/entrecode/ec.sdk/commit/18d00da))
* fix: FormData in createAsset(s) has set function, not field ([64794a7](https://github.com/entrecode/ec.sdk/commit/64794a7))
* fix: input type for createAssets ([ee07643](https://github.com/entrecode/ec.sdk/commit/ee07643))
* fix: options are optional on createAsset(s) ([e8a8569](https://github.com/entrecode/ec.sdk/commit/e8a8569))
* fix: token handling for superagent helper as well CMS-2916 ([1933169](https://github.com/entrecode/ec.sdk/commit/1933169))
* fix: typings for PublicAPI#createAsset(s) ([9c5e7fc](https://github.com/entrecode/ec.sdk/commit/9c5e7fc))

### BREAKING CHANGE:

* feat: "Lite" PublicAssetResource for better handling of entries. Used for ec-form.

    Since version 0.7.0 the ec.sdk supports "Lite" PublicAssetResources. Those are used to better support EntryResources in ec-forms. They are a stripped down versions of PublicAssetResources containing everything but `tags`. The reason to add this was better support of title handling for linked entries.

    Migration is straight forward, just add `.assetID` on all linked entry types when you don't use nested assets.

    Before:

    ```js
    publicAPI.entry('myModel', entryID)
    .then((entry) => {
      console.log(entry.asset); // would print `assetID`
    });
    ```

    After:

    ```js
    publicAPI.entry('myModel', entryID)
    .then((entry) => {
      console.log(entry.asset.assetID); // would print `assetID`
    });
    ```

* feat: LiteEntryResource for better handling of entry title. Used for ec-form.

    Since version 0.7.0 the ec.sdk supports LiteEntryResources. Those are used to better support EntryResources in ec-forms. They are a stripped down versions of EntryResources only containing `id`, `_id`, `_entryTitle`, and `getModelTitle()`. The reason to add this was better support of title handling for linked entries.

    Migration is straight forward, just add `.id` on all linked entry types when you don't use nested entries.

    Before:

    ```js
    publicAPI.entry('myModel', entryID)
    .then((entry) => {
      console.log(entry.linkedEntry); // would print `entryID`
    });
    ```

    After:

    ```js
    publicAPI.entry('myModel', entryID)
    .then((entry) => {
      console.log(entry.linkedEntry.id); // would print `entryID`
    });
    ```
    
<a name="0.6.13"></a>
## 0.6.13 (2017-08-25)

* release version 0.6.13 ([393d5fa](https://github.com/entrecode/ec.sdk/commit/393d5fa))
* fix: null value handling in EntryResource CMS-2909, CMS-2910 ([7cc4986](https://github.com/entrecode/ec.sdk/commit/7cc4986))
* fix: token handling for publicAPIs with logged in ecUser (via Session) CMS-2916 ([514d4f0](https://github.com/entrecode/ec.sdk/commit/514d4f0))



<a name="0.6.12"></a>
## 0.6.12 (2017-08-24)

* release version 0.6.12 ([63ed1a8](https://github.com/entrecode/ec.sdk/commit/63ed1a8))
* feat: _entryTitle field in EntryResource CMS-2911 ([8c4384d](https://github.com/entrecode/ec.sdk/commit/8c4384d))
* chore: updated package-lock ([42c43a9](https://github.com/entrecode/ec.sdk/commit/42c43a9))
* chore(package): update documentation to version 5.2.2 ([7cd070a](https://github.com/entrecode/ec.sdk/commit/7cd070a))



<a name="0.6.11"></a>
## 0.6.11 (2017-08-22)

* release version 0.6.11 ([8c374e8](https://github.com/entrecode/ec.sdk/commit/8c374e8))
* chore: add package-lock.json to release script ([58957a2](https://github.com/entrecode/ec.sdk/commit/58957a2))
* chore: adds package lock ([d0ae0c1](https://github.com/entrecode/ec.sdk/commit/d0ae0c1))
* chore: no Babel file watcher pls ([f97bc29](https://github.com/entrecode/ec.sdk/commit/f97bc29))
* chore(package): update documentation to version 5.2.0 ([76b5564](https://github.com/entrecode/ec.sdk/commit/76b5564))
* chore(package): update documentation to version 5.2.1 ([2f16540](https://github.com/entrecode/ec.sdk/commit/2f16540))
* feat: EntryResource#getTitle() now for entry and nested elements CMS-2901 ([7b572fd](https://github.com/entrecode/ec.sdk/commit/7b572fd))
* feat: PublicResource#getLevelCount for returning # of levels CMS-2900 ([485fd28](https://github.com/entrecode/ec.sdk/commit/485fd28))
* fix: getAllItems on PublicAssetList broken CMS-2907 ([9ab3a21](https://github.com/entrecode/ec.sdk/commit/9ab3a21))
* fix: getter for date time fields returned 1.1.1970 for null dates ([01f4071](https://github.com/entrecode/ec.sdk/commit/01f4071))
* fix: typings fixes for public assets CMS-2906 ([65f59bd](https://github.com/entrecode/ec.sdk/commit/65f59bd))



<a name="0.6.10"></a>
## 0.6.10 (2017-08-09)

* release version 0.6.10 ([6673a9f](https://github.com/entrecode/ec.sdk/commit/6673a9f))
* feat: template parameter on PublicAPI#getAuthLink ([0ec07c8](https://github.com/entrecode/ec.sdk/commit/0ec07c8))



<a name="0.6.9"></a>
## 0.6.9 (2017-08-09)

* release version 0.6.9 ([9f44937](https://github.com/entrecode/ec.sdk/commit/9f44937))
* feat: PublicAPI#getAuthLink for auth link retrieval ([3625690](https://github.com/entrecode/ec.sdk/commit/3625690))



<a name="0.6.8"></a>
## 0.6.8 (2017-08-08)

* release version 0.6.8 ([582af4f](https://github.com/entrecode/ec.sdk/commit/582af4f))
* feat: resources with additional properties will throw on save CMS-2883 ([bce4557](https://github.com/entrecode/ec.sdk/commit/bce4557))
* fix: more types allowed on filter CMS-2882 ([8013ec8](https://github.com/entrecode/ec.sdk/commit/8013ec8))
* chore(package): update documentation to version 5.1.1 ([c390e54](https://github.com/entrecode/ec.sdk/commit/c390e54))



<a name="0.6.7"></a>
## 0.6.7 (2017-08-04)

* release version 0.6.7 ([331a0fc](https://github.com/entrecode/ec.sdk/commit/331a0fc))
* chore: require json-schema-remote 1.2.2, will remove warnings from webpack ([9678e62](https://github.com/entrecode/ec.sdk/commit/9678e62))
* chore(package): update documentation to version 5.1.0 ([d5d1d28](https://github.com/entrecode/ec.sdk/commit/d5d1d28)), closes [#2](https://github.com/entrecode/ec.sdk/issues/2)
* chore(package): update sinon to version 3.0.0 ([9c19924](https://github.com/entrecode/ec.sdk/commit/9c19924))
* fix: PublicAPI#createEntry follow link ([5f1d983](https://github.com/entrecode/ec.sdk/commit/5f1d983))
* doc: fixed typo in doc ([1562f34](https://github.com/entrecode/ec.sdk/commit/1562f34))



<a name="0.6.6"></a>
## 0.6.6 (2017-07-21)

* release version 0.6.6 ([35a01c2](https://github.com/entrecode/ec.sdk/commit/35a01c2))
* chore: adds new npm auth token, hopefully fix deployment builds ([807b7bc](https://github.com/entrecode/ec.sdk/commit/807b7bc))



<a name="0.6.5"></a>
## 0.6.5 (2017-07-21)

* release version 0.6.5 ([27c544c](https://github.com/entrecode/ec.sdk/commit/27c544c))
* fix: typo in typings ([84606c3](https://github.com/entrecode/ec.sdk/commit/84606c3))
* test: fixed all broken assertions ([d14673e](https://github.com/entrecode/ec.sdk/commit/d14673e))
* docs: reordered badges ([9159f4a](https://github.com/entrecode/ec.sdk/commit/9159f4a))
* docs(readme): add Greenkeeper badge ([c8033ec](https://github.com/entrecode/ec.sdk/commit/c8033ec))
* chore(package): update dependencies ([518d29b](https://github.com/entrecode/ec.sdk/commit/518d29b))



<a name="0.6.4"></a>
## 0.6.4 (2017-07-20)

* release version 0.6.4 ([0f92878](https://github.com/entrecode/ec.sdk/commit/0f92878))
* feat: sanity checks for filter options CMS-2820 ([e4287e6](https://github.com/entrecode/ec.sdk/commit/e4287e6))
* doc: add new docs build ([5912036](https://github.com/entrecode/ec.sdk/commit/5912036))
* doc: fixed some doc issues ([3b4066c](https://github.com/entrecode/ec.sdk/commit/3b4066c))
* doc: fixed some doc issues ([fb84f5b](https://github.com/entrecode/ec.sdk/commit/fb84f5b))
* chore: new path to node and eslint, editor config ([a9ac9fa](https://github.com/entrecode/ec.sdk/commit/a9ac9fa))



<a name="0.6.3"></a>
## 0.6.3 (2017-07-18)

* release version 0.6.3 ([03feb29](https://github.com/entrecode/ec.sdk/commit/03feb29))
* fix: another fix for Problem detection in superagent helper ([c399c48](https://github.com/entrecode/ec.sdk/commit/c399c48))
* fix: schema handling for EntryResource#save() CMS-2844 ([1f9ce99](https://github.com/entrecode/ec.sdk/commit/1f9ce99))
* chore: new editor config ([2caf81c](https://github.com/entrecode/ec.sdk/commit/2caf81c))



<a name="0.6.2"></a>
## 0.6.2 (2017-07-12)

* release version 0.6.2 ([9bd2ac2](https://github.com/entrecode/ec.sdk/commit/9bd2ac2))
* fix: asset helper in publicAPI url templating ([c657329](https://github.com/entrecode/ec.sdk/commit/c657329))
* fix: response handling of superagentGet responses ([41a68e2](https://github.com/entrecode/ec.sdk/commit/41a68e2))
* fix: undefined locale header in file api of publicAPI ([6597b83](https://github.com/entrecode/ec.sdk/commit/6597b83))



<a name="0.6.1"></a>
## 0.6.1 (2017-07-10)

* release version 0.6.1 ([86983ec](https://github.com/entrecode/ec.sdk/commit/86983ec))
* feat: handle null values on entries/assets fields ([4b984e1](https://github.com/entrecode/ec.sdk/commit/4b984e1))
* chore: add node 8 to travis config ([9533d9a](https://github.com/entrecode/ec.sdk/commit/9533d9a))



<a name="0.6.0"></a>
# 0.6.0 (2017-07-06)

* release version 0.6.0 ([d730046](https://github.com/entrecode/ec.sdk/commit/d730046))
* feat: getToken support ([d1f33ba](https://github.com/entrecode/ec.sdk/commit/d1f33ba))
* feat: tokens separated by Data Manager CMS-2828 ([ad920af](https://github.com/entrecode/ec.sdk/commit/ad920af))
* refactor: more resilient filterOptions typings ([293557d](https://github.com/entrecode/ec.sdk/commit/293557d))



<a name="0.5.7"></a>
## 0.5.7 (2017-07-06)

* release version 0.5.7 ([97d8c7d](https://github.com/entrecode/ec.sdk/commit/97d8c7d))
* feat: checkPermission with force refresh MYC-628 ([9e7b052](https://github.com/entrecode/ec.sdk/commit/9e7b052))



<a name="0.5.6"></a>
## 0.5.6 (2017-07-04)

* release version 0.5.6 ([779c54b](https://github.com/entrecode/ec.sdk/commit/779c54b))
* fix: nestedEntry support for null values ([a4c7544](https://github.com/entrecode/ec.sdk/commit/a4c7544))



<a name="0.5.5"></a>
## 0.5.5 (2017-06-29)

* release version 0.5.5 ([95e2ba4](https://github.com/entrecode/ec.sdk/commit/95e2ba4))
* feat: Resource#allLinks added ([ba62f8a](https://github.com/entrecode/ec.sdk/commit/ba62f8a))
* feat: Resource#getLinks for all link objects of a given key ([4c804d5](https://github.com/entrecode/ec.sdk/commit/4c804d5))
* feat: shortID property for PublicAPI ([560af28](https://github.com/entrecode/ec.sdk/commit/560af28))
* fix: add stream dependency so projects with angular cli work ([0526b4d](https://github.com/entrecode/ec.sdk/commit/0526b4d))
* fix: more resilient detection of traversons continue in Resource ([5dda38e](https://github.com/entrecode/ec.sdk/commit/5dda38e))
* fix: typings in PublicAPI invite property optional in signup ([54cf9b8](https://github.com/entrecode/ec.sdk/commit/54cf9b8))



<a name="0.5.4"></a>
## 0.5.4 (2017-06-21)

* release version 0.5.4 ([2a1f4e3](https://github.com/entrecode/ec.sdk/commit/2a1f4e3))
* fix: parsing of already parsed resources ([86a1d35](https://github.com/entrecode/ec.sdk/commit/86a1d35))



<a name="0.5.3"></a>
## 0.5.3 (2017-06-21)

* release version 0.5.3 ([6044b03](https://github.com/entrecode/ec.sdk/commit/6044b03))
* fix: creation of EntryList parameter order wrong ([39e0b15](https://github.com/entrecode/ec.sdk/commit/39e0b15))
* fix: detection of Promblem in superagent helper CMS-2813 ([7dfa398](https://github.com/entrecode/ec.sdk/commit/7dfa398))
* feat: only available properties in EntryResource CMS-2817 ([c1b0959](https://github.com/entrecode/ec.sdk/commit/c1b0959))



<a name="0.5.2"></a>
## 0.5.2 (2017-06-14)

* release version 0.5.2 ([f5828b1](https://github.com/entrecode/ec.sdk/commit/f5828b1))
* chore: no git hooks in release script ([4285ddf](https://github.com/entrecode/ec.sdk/commit/4285ddf))
* fix: handling of _fields property in filter ([b6df5b6](https://github.com/entrecode/ec.sdk/commit/b6df5b6))



<a name="0.5.1"></a>
## 0.5.1 (2017-06-14)

* release version 0.5.1 ([05785c3](https://github.com/entrecode/ec.sdk/commit/05785c3))
* feat: _fields filter for PublicAPI entry and entry list CMS-2816 ([3093fd7](https://github.com/entrecode/ec.sdk/commit/3093fd7))
* feat: export environment type in typings ([fe2c15c](https://github.com/entrecode/ec.sdk/commit/fe2c15c))
* feat: preloadSchemas CMS-2815 ([0be491f](https://github.com/entrecode/ec.sdk/commit/0be491f))
* doc: fixes typo in docs ([b2a86c4](https://github.com/entrecode/ec.sdk/commit/b2a86c4))



<a name="0.5.0"></a>
# 0.5.0 (2017-06-06)

* release version 0.5.0 ([e9c9f2c](https://github.com/entrecode/ec.sdk/commit/e9c9f2c))
* doc: add doc for ListResource.map() ([6734424](https://github.com/entrecode/ec.sdk/commit/6734424))
* doc: adds missing doc ([8822b2a](https://github.com/entrecode/ec.sdk/commit/8822b2a))
* doc: adds sort order for Apps documentation ([90a141a](https://github.com/entrecode/ec.sdk/commit/90a141a))
* doc: extends example in readme ([a85119b](https://github.com/entrecode/ec.sdk/commit/a85119b))
* doc: updated readme with webpack.config part ([0082c97](https://github.com/entrecode/ec.sdk/commit/0082c97))
* fix: a lot typing fixes ([fb169a6](https://github.com/entrecode/ec.sdk/commit/fb169a6))
* fix: fixed typings and small other things CMS-2801 ([eeaecbe](https://github.com/entrecode/ec.sdk/commit/eeaecbe))
* fix: support next, prev, first links for EntryList correctly ([158a8e7](https://github.com/entrecode/ec.sdk/commit/158a8e7))
* feat: add convenience relations CMS-2800 ([ede6d8b](https://github.com/entrecode/ec.sdk/commit/ede6d8b))
* feat: AppResource, AppList, basic Apps API Connector CMS-2567 ([b113fac](https://github.com/entrecode/ec.sdk/commit/b113fac))
* feat: AppStatsList and AppStatsResource CMS-2573 ([2cab8ef](https://github.com/entrecode/ec.sdk/commit/2cab8ef))
* feat: build resource CMS-2571 ([928f78f](https://github.com/entrecode/ec.sdk/commit/928f78f))
* feat: convenient functions in TypesResource ([65c76ac](https://github.com/entrecode/ec.sdk/commit/65c76ac))
* feat: create platform CMS-2797 ([0c5301c](https://github.com/entrecode/ec.sdk/commit/0c5301c))
* feat: deployment resource CMS-2572 ([a05e9dd](https://github.com/entrecode/ec.sdk/commit/a05e9dd))
* feat: getter/setter for platform plugins CMS-2802 ([b8d6989](https://github.com/entrecode/ec.sdk/commit/b8d6989))
* feat: list.map function in ListResource CMS-2609 ([f131469](https://github.com/entrecode/ec.sdk/commit/f131469))
* feat: PlatformList, PlatformResource CMS-2569 ([6d15d09](https://github.com/entrecode/ec.sdk/commit/6d15d09))
* feat: plugin create CMS-2570 ([12cde86](https://github.com/entrecode/ec.sdk/commit/12cde86))
* feat: plugin resources CMS-2570 ([12c8d6e](https://github.com/entrecode/ec.sdk/commit/12c8d6e))
* feat: public assets nested in entries CMS-2794 ([35ff58f](https://github.com/entrecode/ec.sdk/commit/35ff58f))
* feat: TypesResource CMS-2568 ([4599d77](https://github.com/entrecode/ec.sdk/commit/4599d77))
* feat: typings for ListResource#map() CMS-2609 ([237dcd9](https://github.com/entrecode/ec.sdk/commit/237dcd9))
* refactor: removed duplicate tests of cliendID ([3cf2fa5](https://github.com/entrecode/ec.sdk/commit/3cf2fa5))



<a name="0.4.0"></a>
# 0.4.0 (2017-05-19)

* release version 0.4.0 ([5f76e86](https://github.com/entrecode/ec.sdk/commit/5f76e86))
* test: fixed tests, added more ([1a03a34](https://github.com/entrecode/ec.sdk/commit/1a03a34))
* feat: add validation of dm-clients on create ([f2e9cf7](https://github.com/entrecode/ec.sdk/commit/f2e9cf7))
* feat: any, all filter of id fields in lists allowed CMS-2790 ([cb1080c](https://github.com/entrecode/ec.sdk/commit/cb1080c))
* feat: API connector for public api CMS-2763 ([7cd2080](https://github.com/entrecode/ec.sdk/commit/7cd2080))
* feat: asset file helper in EntryResource CMS-2782 ([e1692a2](https://github.com/entrecode/ec.sdk/commit/e1692a2))
* feat: create anonymous in public api CMS-2767 ([e39e1f3](https://github.com/entrecode/ec.sdk/commit/e39e1f3))
* feat: do not block login on old token ([122d096](https://github.com/entrecode/ec.sdk/commit/122d096))
* feat: email available check public api CMS-2768 ([ac60bd3](https://github.com/entrecode/ec.sdk/commit/ac60bd3))
* feat: entry list class CMS-2765 ([aee1ab8](https://github.com/entrecode/ec.sdk/commit/aee1ab8))
* feat: entry, entryList, createEntry in PublicAPICMS-2765 ([0ef9676](https://github.com/entrecode/ec.sdk/commit/0ef9676))
* feat: load “me” in public api CMS-2771 ([2324252](https://github.com/entrecode/ec.sdk/commit/2324252))
* feat: nested entries CMS-2778 ([9a55b7b](https://github.com/entrecode/ec.sdk/commit/9a55b7b))
* feat: public api user signup CMS-2769 ([0f30b6d](https://github.com/entrecode/ec.sdk/commit/0f30b6d))
* feat: public assts/tags CMS-2773, CMS-2774 ([6269bbd](https://github.com/entrecode/ec.sdk/commit/6269bbd))
* feat: public global asset helper CMS-2772 ([4ad6496](https://github.com/entrecode/ec.sdk/commit/4ad6496))
* feat: public model, getSchema CMS-2764 ([5701f88](https://github.com/entrecode/ec.sdk/commit/5701f88))
* feat: public permissions check CMS-2777 ([edeb716](https://github.com/entrecode/ec.sdk/commit/edeb716))
* feat: reset password public api CMS-2770 ([ac5a465](https://github.com/entrecode/ec.sdk/commit/ac5a465))
* feat: signin/signout in public api CMS-2762 ([0bfc93a](https://github.com/entrecode/ec.sdk/commit/0bfc93a))
* feat: simple EntryResource CMS-2766 ([578c6d6](https://github.com/entrecode/ec.sdk/commit/578c6d6))
* feat: support for _levels parameter in options CMS-2765 ([b71d467](https://github.com/entrecode/ec.sdk/commit/b71d467))
* feat: typings for CMS-2767 ([f5ff0b7](https://github.com/entrecode/ec.sdk/commit/f5ff0b7))
* feat: typings for CMS-2768 CMS-2769 CMS-2770 ([1907fcc](https://github.com/entrecode/ec.sdk/commit/1907fcc))
* feat: typings update for entry related functions ([ca847a1](https://github.com/entrecode/ec.sdk/commit/ca847a1))
* fix: detection of single resource query in public api ([a077ed5](https://github.com/entrecode/ec.sdk/commit/a077ed5))
* fix: handling of single item get in public api ([87e72ee](https://github.com/entrecode/ec.sdk/commit/87e72ee))
* fix: reloading of root response CMS-2779 ([4c17ba1](https://github.com/entrecode/ec.sdk/commit/4c17ba1))
* fix: test fix for CMS-2779 ([15c9f29](https://github.com/entrecode/ec.sdk/commit/15c9f29))
* refactor: do not use getAllItems on getItem(n) for better performance ([55f30ea](https://github.com/entrecode/ec.sdk/commit/55f30ea))
* refactor: renamed create functions for Entry classes ([aa8423f](https://github.com/entrecode/ec.sdk/commit/aa8423f))
* refactor: use Symbols for private properties CMS-2781 ([59d21d6](https://github.com/entrecode/ec.sdk/commit/59d21d6))
* docs: updated documentation order ([4d3dd22](https://github.com/entrecode/ec.sdk/commit/4d3dd22))
* docs: updated EntryResource doc ([2918aa6](https://github.com/entrecode/ec.sdk/commit/2918aa6))
* chore: build before coverage tasks ([f893a15](https://github.com/entrecode/ec.sdk/commit/f893a15))
* chore: fixed typo in changelog ([c86672e](https://github.com/entrecode/ec.sdk/commit/c86672e))



<a name="0.3.0"></a>
# 0.3.0 (2017-05-03)

* release version 0.3.0 ([c6a1b59](https://github.com/entrecode/ec.sdk/commit/c6a1b59))
* feat: add default user agent and Core#setUserAgent for cusstom one CMS-2628 ([8c8ddd8](https://github.com/entrecode/ec.sdk/commit/8c8ddd8))
* feat: add missing filter checks CMS-2707 ([ac8e247](https://github.com/entrecode/ec.sdk/commit/ac8e247))
* feat: asset file helper CMS-2705 ([82967a7](https://github.com/entrecode/ec.sdk/commit/82967a7))
* feat: assets resource (CMS-2564) and deleted assets resource (CMS-2703) ([63911e5](https://github.com/entrecode/ec.sdk/commit/63911e5))
* feat: best file in DataManager CMS-2706 ([df1073c](https://github.com/entrecode/ec.sdk/commit/df1073c))
* feat: best file negotiation in delted assets ([b36daaf](https://github.com/entrecode/ec.sdk/commit/b36daaf))
* feat: check permissions in Session and AccountResource ([bf5fc89](https://github.com/entrecode/ec.sdk/commit/bf5fc89))
* feat: client schema validation on create CMS-2751 ([3326061](https://github.com/entrecode/ec.sdk/commit/3326061))
* feat: create Asset CMS-2704 ([5096224](https://github.com/entrecode/ec.sdk/commit/5096224))
* feat: create dm from template dataSchema validation ([b5cdf8b](https://github.com/entrecode/ec.sdk/commit/b5cdf8b))
* feat: create dm-client CMS-2558 ([ff1496a](https://github.com/entrecode/ec.sdk/commit/ff1496a))
* feat: create multiple assets CMS-2719 ([82637b8](https://github.com/entrecode/ec.sdk/commit/82637b8))
* feat: create/update DataManager from Template CMS-2732 ([fd05bec](https://github.com/entrecode/ec.sdk/commit/fd05bec))
* feat: dm-account resource CMS-2560 ([73ffcc9](https://github.com/entrecode/ec.sdk/commit/73ffcc9))
* feat: dm-client resource CMS-2562 ([f081af5](https://github.com/entrecode/ec.sdk/commit/f081af5))
* feat: DMStatsResource CMS-2566 ([d395fab](https://github.com/entrecode/ec.sdk/commit/d395fab))
* feat: download option for assets CMS-2728 ([861f139](https://github.com/entrecode/ec.sdk/commit/861f139))
* feat: export datamanager CMS-2730 ([75df67f](https://github.com/entrecode/ec.sdk/commit/75df67f))
* feat: group create with validation CMS-2750 ([50a7953](https://github.com/entrecode/ec.sdk/commit/50a7953))
* feat: purge/restore deleted asset CMS-2729 ([de47cd7](https://github.com/entrecode/ec.sdk/commit/de47cd7))
* feat: resolve dm-templates ([ed4dbcb](https://github.com/entrecode/ec.sdk/commit/ed4dbcb))
* feat: Role resource CMS-2561 ([55561e9](https://github.com/entrecode/ec.sdk/commit/55561e9))
* feat: root response cache in Core CMS-2742 ([fcd9a31](https://github.com/entrecode/ec.sdk/commit/fcd9a31))
* feat: schema validation prior to put CMS-2595 ([1082d64](https://github.com/entrecode/ec.sdk/commit/1082d64))
* feat: TagResource CMS-2565 ([b393f4e](https://github.com/entrecode/ec.sdk/commit/b393f4e))
* feat: TemplateResource CMS-2563 ([2185c56](https://github.com/entrecode/ec.sdk/commit/2185c56))
* feat: typings for asset best file ([e612f51](https://github.com/entrecode/ec.sdk/commit/e612f51))
* feat: typings for dm-clients CMS-2562 ([f5bd2d9](https://github.com/entrecode/ec.sdk/commit/f5bd2d9))
* feat: validation create template CMS-2753 ([b946774](https://github.com/entrecode/ec.sdk/commit/b946774))
* feat: validation in create actions CMS-2743 ([573902e](https://github.com/entrecode/ec.sdk/commit/573902e))
* feat: validation of create role CMS-2752 ([4f739a2](https://github.com/entrecode/ec.sdk/commit/4f739a2))
* feat: validity check for filter CMS-2707 ([3b3429e](https://github.com/entrecode/ec.sdk/commit/3b3429e))
* fix: embedded name in RoleList ([36e5f8a](https://github.com/entrecode/ec.sdk/commit/36e5f8a))
* fix: fixed a really bad typo ([a436cb5](https://github.com/entrecode/ec.sdk/commit/a436cb5))
* fix: global transform for babelify ([855d660](https://github.com/entrecode/ec.sdk/commit/855d660))
* fix: return types in DataManager.d.ts ([2df8fa7](https://github.com/entrecode/ec.sdk/commit/2df8fa7))
* fix: some typings fixes ([a426f3f](https://github.com/entrecode/ec.sdk/commit/a426f3f))
* fix: wrong relation for DataManagerResource#stats ([06f6dd2](https://github.com/entrecode/ec.sdk/commit/06f6dd2))
* refactor: changelog old breaking change documented ([90ba228](https://github.com/entrecode/ec.sdk/commit/90ba228))
* refactor: reworked filter options ([57a526c](https://github.com/entrecode/ec.sdk/commit/57a526c))
* refactor: split resources into packages ([d9ab53e](https://github.com/entrecode/ec.sdk/commit/d9ab53e))
* refactor: User-Agent now X-User-Agent ([b25e934](https://github.com/entrecode/ec.sdk/commit/b25e934))
* chore: add webpack test build ([b27694b](https://github.com/entrecode/ec.sdk/commit/b27694b))
* chore: coverage recursive ([1c0839a](https://github.com/entrecode/ec.sdk/commit/1c0839a))
* chore: dependency update ([11c3b65](https://github.com/entrecode/ec.sdk/commit/11c3b65))
* chore: dependency updates ([49dc02e](https://github.com/entrecode/ec.sdk/commit/49dc02e))
* chore: json-schema-remote develop with tv4-format fork ([7530bbd](https://github.com/entrecode/ec.sdk/commit/7530bbd))
* chore: json-schema-remote version bump ([99e6967](https://github.com/entrecode/ec.sdk/commit/99e6967))
* chore: json-schema-remote with fixed tv4-formats ([a36d1ba](https://github.com/entrecode/ec.sdk/commit/a36d1ba))
* chore: renamed dm account testfile ([9c3df88](https://github.com/entrecode/ec.sdk/commit/9c3df88))
* chore: some formatting :) ([9230b65](https://github.com/entrecode/ec.sdk/commit/9230b65))
* doc: asset best file doc ([5bbd870](https://github.com/entrecode/ec.sdk/commit/5bbd870))
* doc: document missing types CMS-2731 ([6293a3b](https://github.com/entrecode/ec.sdk/commit/6293a3b))
* doc: fixed some wrong examples in docs ([e4345de](https://github.com/entrecode/ec.sdk/commit/e4345de))
* doc: more doc for filter options CMS-2727 ([09ee4b1](https://github.com/entrecode/ec.sdk/commit/09ee4b1))
* doc: properties in RoleResource ([1753a1a](https://github.com/entrecode/ec.sdk/commit/1753a1a))
* tests: for superagentPost helper ([dae79f3](https://github.com/entrecode/ec.sdk/commit/dae79f3))
* test: add newRequest() test with continue() ([4afe047](https://github.com/entrecode/ec.sdk/commit/4afe047))
* test: test for rejectWith proper error message ([3f10251](https://github.com/entrecode/ec.sdk/commit/3f10251))


### BREAKING CHANGE

* filter objects do not contain `filter` anymore

before:

```js
{
  filter: {
    property: 'exactFilter'
  }
}
```

after:

```js
{
  property: 'exactFilter'
}
```


<a name="0.2.1"></a>
## 0.2.1 (2017-02-21)

* refactor: renamed list and single functions in DataManager and Accounts ([b502aa4](https://github.com/entrecode/ec.sdk/commit/b502aa4))
* release version 0.2.1 ([d0c4811](https://github.com/entrecode/ec.sdk/commit/d0c4811))
* chore: remove DOCUMENTATION.md from release.sh ([71b327f](https://github.com/entrecode/ec.sdk/commit/71b327f))
* feat: count and total properties in ListResource ([6b4f621](https://github.com/entrecode/ec.sdk/commit/6b4f621))
* doc: updated documentation ([4331747](https://github.com/entrecode/ec.sdk/commit/4331747))
* docs: adds introduction and api connector description to doc ([7c1eb48](https://github.com/entrecode/ec.sdk/commit/7c1eb48))
* docs: remove single file doc. html doc is hosted ([d1f5cf2](https://github.com/entrecode/ec.sdk/commit/d1f5cf2))

### BREAKING CHANGE

* refactor: renamed list and single functions in DataManager and Accounts

before:

```js
dataManager.list(…);
dataManager.get(…);
accounts.list(…);
accounts.get(…);
```

after:

```js
dataManager.dataManageList(…);
dataManager.dataManager(…);
accounts.accountList(…);
accounts.account(…);
```

<a name="0.2.0"></a>
# 0.2.0 (2017-02-17)

* release version 0.2.0 ([75ffbd6](https://github.com/entrecode/ec.sdk/commit/75ffbd6))
* fix: build body on Resource#save with Object.keys().forEach ([1dd1896](https://github.com/entrecode/ec.sdk/commit/1dd1896))
* fix: create resources with environments ([e75614b](https://github.com/entrecode/ec.sdk/commit/e75614b))
* fix: create resources with environments in Accounts ([5f81098](https://github.com/entrecode/ec.sdk/commit/5f81098))
* fix: fixed typings for Core and childs ([bb4de8b](https://github.com/entrecode/ec.sdk/commit/bb4de8b))
* fix: loading of single dm ([51d3b01](https://github.com/entrecode/ec.sdk/commit/51d3b01))
* fix: lowercase accountid for Accounts#get ([c9cc64c](https://github.com/entrecode/ec.sdk/commit/c9cc64c))
* fix: ModelResource typings fixed ([42ee13e](https://github.com/entrecode/ec.sdk/commit/42ee13e))
* fix: no optionsToQuery on Accounts#get ([43bf6f7](https://github.com/entrecode/ec.sdk/commit/43bf6f7))
* fix: release script docs dir wrong ([ed1c983](https://github.com/entrecode/ec.sdk/commit/ed1c983))
* fix: use dataManagerID property in DataManagerResource#modelList() ([53a192c](https://github.com/entrecode/ec.sdk/commit/53a192c))
* fix: use ec:accounts/options relation on Account#get ([444bbb0](https://github.com/entrecode/ec.sdk/commit/444bbb0))
* docs: add doc link to README ([6417cdd](https://github.com/entrecode/ec.sdk/commit/6417cdd))
* docs: config for docs rearranging items ([e810485](https://github.com/entrecode/ec.sdk/commit/e810485))
* docs: examples for Accounts and Core ([538055c](https://github.com/entrecode/ec.sdk/commit/538055c))
* docs: updates docs and adds some examples ([29de937](https://github.com/entrecode/ec.sdk/commit/29de937))
* refactor: refactored changelog ([7474218](https://github.com/entrecode/ec.sdk/commit/7474218))
* chore: adds missing jsdoc ([cd572b5](https://github.com/entrecode/ec.sdk/commit/cd572b5))
* chore: CMS-2659 consistent types ([a9abc9a](https://github.com/entrecode/ec.sdk/commit/a9abc9a))
* chore: exclude docs from code climate ([725c6d1](https://github.com/entrecode/ec.sdk/commit/725c6d1))
* chore: include docs folder to github ([5e20cc5](https://github.com/entrecode/ec.sdk/commit/5e20cc5))
* chore: include docs folder to github ([2f2d42c](https://github.com/entrecode/ec.sdk/commit/2f2d42c))
* chore: missing jsdoc ([bd5b9a7](https://github.com/entrecode/ec.sdk/commit/bd5b9a7))
* chore: sort doc alphabetically ([47fc16d](https://github.com/entrecode/ec.sdk/commit/47fc16d))
* chore: updated dm mocks ([968437e](https://github.com/entrecode/ec.sdk/commit/968437e))
* feat: account created getter ([9d7b577](https://github.com/entrecode/ec.sdk/commit/9d7b577))
* feat: check for clientID in register ([af639c5](https://github.com/entrecode/ec.sdk/commit/af639c5))
* feat: CMS-2551 simple model resource ([ed93b68](https://github.com/entrecode/ec.sdk/commit/ed93b68))
* feat: CMS-2555 group resource ([6d43a25](https://github.com/entrecode/ec.sdk/commit/6d43a25))
* feat: CMS-2557 invites resource ([3bf79b6](https://github.com/entrecode/ec.sdk/commit/3bf79b6))
* feat: CMS-2558 clients resource ([2ac4fbc](https://github.com/entrecode/ec.sdk/commit/2ac4fbc))
* feat: CMS-2579 password reset ([58d6793](https://github.com/entrecode/ec.sdk/commit/58d6793))
* feat: CMS-2580 changeEmail request ([c77f28f](https://github.com/entrecode/ec.sdk/commit/c77f28f))
* feat: CMS-2595 invalid permissions ([2e542c6](https://github.com/entrecode/ec.sdk/commit/2e542c6))
* feat: CMS-2604 token resource ([fb404b0](https://github.com/entrecode/ec.sdk/commit/fb404b0))
* feat: CMS-2630 resource resolve ([b432cb3](https://github.com/entrecode/ec.sdk/commit/b432cb3))
* feat: CMS-2637 CMS-2638 expose EventEmitter on Core, send event ([fe84571](https://github.com/entrecode/ec.sdk/commit/fe84571))
* feat: CMS-2641 remove token and send loggedOut event on 401/402 ec.error ([8bc3f79](https://github.com/entrecode/ec.sdk/commit/8bc3f79))
* feat: CMS-2643 move create dm into DataManager.js ([4d2a997](https://github.com/entrecode/ec.sdk/commit/4d2a997))
* feat: CMS-2646 Object.defineProperties getter and setter ([17606fd](https://github.com/entrecode/ec.sdk/commit/17606fd))
* feat: CMS-2647 moved login logout into Session.js away from Accounts.js ([d757480](https://github.com/entrecode/ec.sdk/commit/d757480))
* feat: CMS-2648 own account relation me ([a294cf3](https://github.com/entrecode/ec.sdk/commit/a294cf3))
* feat: CMS-2650 filter single responses on list requests ([aebbade](https://github.com/entrecode/ec.sdk/commit/aebbade))
* feat: datamanager created getter ([2f4efcf](https://github.com/entrecode/ec.sdk/commit/2f4efcf))
* feat: do not throw error in asyn functions - reject instead CMS-2634 ([317da0a](https://github.com/entrecode/ec.sdk/commit/317da0a))
* feat: getDataManagerID for DataManagerResource ([0472018](https://github.com/entrecode/ec.sdk/commit/0472018))
* feat: modelList and model functions in DataManagerResource ([37c2dd9](https://github.com/entrecode/ec.sdk/commit/37c2dd9))
* feat: reject on login when token is saved CMS-2640 ([685f858](https://github.com/entrecode/ec.sdk/commit/685f858))
* feat: resource throws on non string environment ([36876ae](https://github.com/entrecode/ec.sdk/commit/36876ae))
* feat: typings for Model* Resources ([ddb9f1c](https://github.com/entrecode/ec.sdk/commit/ddb9f1c))
* feat: typings for Token resource and Account#me() ([de5b937](https://github.com/entrecode/ec.sdk/commit/de5b937))
* test: adds assertions for existance of token in signup ([8dc7489](https://github.com/entrecode/ec.sdk/commit/8dc7489))
* test: fixed typos in model test ([ee06973](https://github.com/entrecode/ec.sdk/commit/ee06973))
* test: missing return statements in chai-as-promise tests ([486b5ec](https://github.com/entrecode/ec.sdk/commit/486b5ec))
* test: throws on undefined permission in GroupResource#addPermission ([c3a9960](https://github.com/entrecode/ec.sdk/commit/c3a9960))



<a name="0.1.5"></a>
## 0.1.5 (2017-02-02)

* release version 0.1.5 ([c7d994e](https://github.com/entrecode/ec.sdk/commit/c7d994e))
* fix: embedded resource name for AccountList ([dc44fd2](https://github.com/entrecode/ec.sdk/commit/dc44fd2))
* fix: resolver returns traverson object in tests ([15ba11d](https://github.com/entrecode/ec.sdk/commit/15ba11d))
* fix: send json body as Content-Type: application/json ([d413e84](https://github.com/entrecode/ec.sdk/commit/d413e84))
* fix: typings split into two files ([d90dc8b](https://github.com/entrecode/ec.sdk/commit/d90dc8b))
* fix: use clientID on login ([4659308](https://github.com/entrecode/ec.sdk/commit/4659308))
* feat: basic logout function ([0453e14](https://github.com/entrecode/ec.sdk/commit/0453e14))
* feat: CMS-2574 signup ([0b9a2fb](https://github.com/entrecode/ec.sdk/commit/0b9a2fb))
* feat: email available check CMS-2581 ([6713b10](https://github.com/entrecode/ec.sdk/commit/6713b10))
* feat: export all Resources ([e916644](https://github.com/entrecode/ec.sdk/commit/e916644))
* feat: fixed some missbehaving tests ([da29ed7](https://github.com/entrecode/ec.sdk/commit/da29ed7))
* feat: handle tokens with TokenStore instead of events ([2676d8c](https://github.com/entrecode/ec.sdk/commit/2676d8c))
* feat: login event with token ([32ab71b](https://github.com/entrecode/ec.sdk/commit/32ab71b))
* feat: logout events ([70fc8d7](https://github.com/entrecode/ec.sdk/commit/70fc8d7))
* feat: save cookie on login ([3c9a570](https://github.com/entrecode/ec.sdk/commit/3c9a570))
* feat: set token when cookie is saved ([c6aa320](https://github.com/entrecode/ec.sdk/commit/c6aa320))
* feat: typings for signup ([bbde3ad](https://github.com/entrecode/ec.sdk/commit/bbde3ad))
* chore: moved cookie related tests to own file ([a07578e](https://github.com/entrecode/ec.sdk/commit/a07578e))
* chore: remove event listeners after tests ([1ca60f9](https://github.com/entrecode/ec.sdk/commit/1ca60f9))
* chore: remove unused token in travis ([04e0330](https://github.com/entrecode/ec.sdk/commit/04e0330))
* chore: removed dangling _ from traversal ([0b0ad12](https://github.com/entrecode/ec.sdk/commit/0b0ad12))
* chore: renamed resources dir in typings ([00b4f1e](https://github.com/entrecode/ec.sdk/commit/00b4f1e))
* chore: splitted core and helper into two files ([1751292](https://github.com/entrecode/ec.sdk/commit/1751292))
* chore: typings is source dir ([f5e1052](https://github.com/entrecode/ec.sdk/commit/f5e1052))
* chore: updated browserify dependency ([d7ea240](https://github.com/entrecode/ec.sdk/commit/d7ea240))
* test: additional EventEmitter tests ([19703d9](https://github.com/entrecode/ec.sdk/commit/19703d9))



<a name="0.1.4"></a>
## 0.1.4 (2017-01-24)

* release version 0.1.4 ([7c8f40e](https://github.com/entrecode/ec.sdk/commit/7c8f40e))
* feat: create API tokens in Accounts CMS-2577 ([775e946](https://github.com/entrecode/ec.sdk/commit/775e946))
* feat: login with rest clientID and body post credentials ([7b0a7ac](https://github.com/entrecode/ec.sdk/commit/7b0a7ac))
* fix: comma dangle in method call throws in browser ([39c7403](https://github.com/entrecode/ec.sdk/commit/39c7403))
* fix: updated typings for ListResource ([2e07a3c](https://github.com/entrecode/ec.sdk/commit/2e07a3c))



<a name="0.1.3"></a>
## 0.1.3 (2017-01-24)

* release version 0.1.3 ([ee05477](https://github.com/entrecode/ec.sdk/commit/ee05477))
* fix: fixed missing > in accounts typings ([8420ab4](https://github.com/entrecode/ec.sdk/commit/8420ab4))
* fix: fixed wrong describe ([de22537](https://github.com/entrecode/ec.sdk/commit/de22537))
* feat: adds typings for account resources ([db32ffe](https://github.com/entrecode/ec.sdk/commit/db32ffe))
* feat: clone input on resource create ([b54b173](https://github.com/entrecode/ec.sdk/commit/b54b173))
* feat: implement simple account resource CMS-2575 ([fc0c65b](https://github.com/entrecode/ec.sdk/commit/fc0c65b))
* feat: jsdoc and typings fixes ([ee253f0](https://github.com/entrecode/ec.sdk/commit/ee253f0))
* refactor: moved filter typedef to list resource ([489d195](https://github.com/entrecode/ec.sdk/commit/489d195))
* refactor: removed constructor value name from DataManagerList and ~Resource ([86ff6d4](https://github.com/entrecode/ec.sdk/commit/86ff6d4))
* refactor: removed use strict ([79691b7](https://github.com/entrecode/ec.sdk/commit/79691b7))
* refactor: setToken now function of Core instead of constructor option ([dce46dd](https://github.com/entrecode/ec.sdk/commit/dce46dd))



<a name="0.1.2"></a>
## 0.1.2 (2017-01-23)

* release version 0.1.2 ([9003f46](https://github.com/entrecode/ec.sdk/commit/9003f46))
* chore: adds codeclimate config ([58faccb](https://github.com/entrecode/ec.sdk/commit/58faccb))
* chore: push tags in release ([abff967](https://github.com/entrecode/ec.sdk/commit/abff967))
* docs: adds jsdoc for Core#newRequest ([e570a3d](https://github.com/entrecode/ec.sdk/commit/e570a3d))
* feat: adds first version of typ declarations ([669dd13](https://github.com/entrecode/ec.sdk/commit/669dd13))
* feat: updated type declarations ([a2a8a36](https://github.com/entrecode/ec.sdk/commit/a2a8a36))
* refactor: reduce code duplicates in Core ([f43c6e0](https://github.com/entrecode/ec.sdk/commit/f43c6e0))
* refactor: reduce complexity of optionsToQuery ([e85160c](https://github.com/entrecode/ec.sdk/commit/e85160c))
* refactor: reduced duplicate code in Problem ([756a891](https://github.com/entrecode/ec.sdk/commit/756a891))
* refactor: split typings into separated files ([db5d93b](https://github.com/entrecode/ec.sdk/commit/db5d93b))
* refactor: use traversonWrapper for getUrl ([db9923b](https://github.com/entrecode/ec.sdk/commit/db9923b))
* test: adds test for invalid filter ([7de4d61](https://github.com/entrecode/ec.sdk/commit/7de4d61))



<a name="0.1.1"></a>
## 0.1.1 (2017-01-20)

* release version 0.1.1 ([7c5d4e8](https://github.com/entrecode/ec.sdk/commit/7c5d4e8))
* chore: adds more checks and badges ([6b8fab2](https://github.com/entrecode/ec.sdk/commit/6b8fab2))
* chore: reset changelog ([b855a73](https://github.com/entrecode/ec.sdk/commit/b855a73))
* chore: reworked release script for changelog ([b3b89a0](https://github.com/entrecode/ec.sdk/commit/b3b89a0))
* chore: tag with vX.X.X so travis recognises the version ([657a304](https://github.com/entrecode/ec.sdk/commit/657a304))



<a name="0.1.0"></a>
## 0.1.0 (2017-01-19)

* initial release

