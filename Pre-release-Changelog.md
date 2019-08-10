This page contains the complete change log for all of the **pre-releases** for the different versions. For a complete change log of what has been updated between official releases, please refer to [[Changelog]].

## 7.0.0 Pre-releases

### 7.0.0-rc1
**2019-08-10**

#### Manager

* Fixed image scaling bug in Safari for column block [42d4581](https://github.com/PiranhaCMS/piranha.core/commit/42d45816469fe8b299ed22a1c60920e12956b475)
* Fixed content focus after reverting content [246a4b5](https://github.com/PiranhaCMS/piranha.core/commit/246a4b5cfb3f48675f6833bd833a8a44e709562d)
* Fixed so ~/manager redirects to the first page available [f23e8c24](https://github.com/PiranhaCMS/piranha.core/commit/f23e8c24a1b4a049c95735ed0bc0782d69442b2b)
* Added support for list regions on Sites. [922816a](https://github.com/PiranhaCMS/piranha.core/commit/922816a6d6204d584046574119087310b536a66f)
* Added datepicker to DateField [afc4934](https://github.com/PiranhaCMS/piranha.core/commit/afc4934fd2d4328684710347208c4963419903de)
* Fixed ordering bug in the Site Edit Modal [c3ef491](https://github.com/PiranhaCMS/piranha.core/commit/c3ef491f8c8474ad4f11d522717b6500425f4102)
* Added SimpleMDE Markdown field [c61b0262](https://github.com/PiranhaCMS/piranha.core/commit/c61b026217bd25a2da392624c0d3ed98d4387ef1)
* Added link dialog to Tiny MCE [172318e](https://github.com/PiranhaCMS/piranha.core/commit/172318ecee2d2d5de0786c0e29c78733f3b909b7)
* Added image dialog to Tiny MCE [2d22c26](https://github.com/PiranhaCMS/piranha.core/commit/2d22c2637fe517dc2b15c6e921ec7acf75239a7b)

***

### 7.0.0-beta1
**2019-08-06**

> **Known issues**
>
> * Can't add list region items for Sites
> * Content looses focus after reverting a page

#### Core

* Add WebApi module for accessing the IApi. [#229](https://github.com/PiranhaCMS/piranha.core/issues/229)

#### Manager

* Fixed bug in list regions for post types. [0c6920f](https://github.com/PiranhaCMS/piranha.core/commit/0c6920f2da51d9045f4af31a9afb83aefc7a1005)
* Fixed bug in list regions for post types. [b1db24d](https://github.com/PiranhaCMS/piranha.core/commit/b1db24dc60a4c3146000259c9af0a9a7d7aad62e)
* Fixed so label is not rendered for single field regions. [890fb11](https://github.com/PiranhaCMS/piranha.core/commit/890fb113b3226ee82004bd4f46a9b98e07eb2991)
* Add content edit for sites. [643a652](https://github.com/PiranhaCMS/piranha.core/commit/643a652a4e091805411e7e84b57a07d0e6a5ce35)

***

### 7.0.0-alpha4
**2019-08-02**

#### Manager

* Added support for adding pages add specific positions. [7401fee](https://github.com/PiranhaCMS/piranha.core/commit/7401fee601ab7f268eed8199eee532b009f89594)

***

### 7.0.0-alpha3
**2019-08-01**

#### Core

* Fixed automatic removal of unused tags & categories for drafts. [d085e8e](https://github.com/PiranhaCMS/piranha.core/commit/d085e8e2f3fa1f9591b23910bc109a135c686c2a)
* Fixed caching for drafts. [786e19f](https://github.com/PiranhaCMS/piranha.core/commit/786e19fd3e7d3d43d0212d347bec88b63445faf9)
* Added base classes for Razor Pages for draft handling. [329b29b](https://github.com/PiranhaCMS/piranha.core/commit/329b29b97808583ebab36647d230623626665020)
* Added draft support for MVC controllers. [cb3c2ec](https://github.com/PiranhaCMS/piranha.core/commit/cb3c2ec0f8efbdd3e0406b9d36e85b91743328ce)

#### Manager

* Added page preview. [e7beb3d](https://github.com/PiranhaCMS/piranha.core/commit/e7beb3dd15f3f36093f0ef85f21f0b9c265273c0)
* Added post preview. [e25ea86](https://github.com/PiranhaCMS/piranha.core/commit/e25ea865020dcbc5d4ad194de329e36b5f56de69)
* Added page status in sitemap. [6f90d4b](https://github.com/PiranhaCMS/piranha.core/commit/6f90d4be26d02f05c7f8e5b631fcc2102fc8f2e1)
* Added config for max number of revisions. [430291c](https://github.com/PiranhaCMS/piranha.core/commit/430291cd2bd45ff4b558491be1333fa2ff254953)
* Added so sitemap is reloaded after site has been saved. [7166d9a](https://github.com/PiranhaCMS/piranha.core/commit/7166d9a0ebc668d6710c56c5a1e87de7b8357bb5)
* Support for adding & removing sites. [cd749f0](https://github.com/PiranhaCMS/piranha.core/commit/cd749f02c15f857a79c305afa68e90f8aad3078c)

#### Bugfixes

* Sitemap caching issues when updating pages. [#725](https://github.com/PiranhaCMS/piranha.core/issues/725)

***

### 7.0.0-alpha2
**2019-07-15**

#### Core

* Save drafts of already published content. [#622](https://github.com/PiranhaCMS/piranha.core/issues/622)

#### Manager

* Fixed bug in quote block component
* Added support for posts
* Added component for `PostField`
* Added missing registration for `ColumnBlock`
* Added extension method for simpler manager registration

***

### 7.0.0-alpha1
**2019-06-29**

> This is the first alpha for `7.0`. The main part of this version is of course the brand new manager interface that has been redesigned using `Razor Pages`, `Api Controllers` and `Vue.js`. Although this is **not the complete version** and **some features are missing** (like post & site content management) we encourage everyone who has a lot of custom fields and blocks to try out the new version in a new branch to start upgrading your custom components to the new technology stack.

#### Core

* Archive service doesn't populate category/tag. [#620](https://github.com/PiranhaCMS/piranha.core/issues/620)
* Updated posts are not purged from cache. [#603](https://github.com/PiranhaCMS/piranha.core/issues/603)
* Save drafts of already published content. [#622](https://github.com/PiranhaCMS/piranha.core/issues/622)
* Null checks of fields. [#692](https://github.com/PiranhaCMS/piranha.core/issues/692)

#### Manager

* Move texts to resources for translation. [#39](https://github.com/PiranhaCMS/piranha.core/issues/39)
* Media card/gallery view. [#62](https://github.com/PiranhaCMS/piranha.core/issues/62)
* Update font awesome. [#406](https://github.com/PiranhaCMS/piranha.core/issues/406)
* New manager interface. [#460](https://github.com/PiranhaCMS/piranha.core/issues/460)
* Horizontal block groups. [#599](https://github.com/PiranhaCMS/piranha.core/issues/599)
* Possibility to collapse all blocks. [#613](https://github.com/PiranhaCMS/piranha.core/issues/613)
* Description on fields. [#621](https://github.com/PiranhaCMS/piranha.core/issues/621)
* Documents displayed as videos in media. [#629](https://github.com/PiranhaCMS/piranha.core/issues/629)
* Page ordering past depth of 5. [#636](https://github.com/PiranhaCMS/piranha.core/issues/636)

***

## 5.3.0 Pre-releases

### 5.3.0-beta1
**2018-11-14**

#### Core

* Mobile Friendly Hamburger menu. [#302](https://github.com/PiranhaCMS/piranha.core/issues/302)
* Culture / Language Support on Site level. [#308](https://github.com/PiranhaCMS/piranha.core/issues/308)
* Add config to FileStorage extension method. [#422](https://github.com/PiranhaCMS/piranha.core/pull/422)

#### Manager

* Document media preview. [#69](https://github.com/PiranhaCMS/piranha.core/issues/69)
* Default block template. [#411](https://github.com/PiranhaCMS/piranha.core/pull/411)
* Improve add user email field. [#412](https://github.com/PiranhaCMS/piranha.core/pull/412)
* Add loading animation to AJAX actions on Manager. [#413](https://github.com/PiranhaCMS/piranha.core/issues/413)
* Tooltip support. [#414](https://github.com/PiranhaCMS/piranha.core/issues/414)
* Allow HTML in region descriptions. [#415](https://github.com/PiranhaCMS/piranha.core/issues/415)
* Don't show inner HTML in link dialog. [#419](https://github.com/PiranhaCMS/piranha.core/issues/419)

#### Bugfixes

* Published post from unpublished archive page is accessible. [#323](https://github.com/PiranhaCMS/piranha.core/issues/323)
* Updating image-link in the HTML-editor. [#420](https://github.com/PiranhaCMS/piranha.core/issues/420)
* Pdfs show last image viewed in modal. [#421](https://github.com/PiranhaCMS/piranha.core/issues/421)

#### Known Issues

* Style error on Block Groups in the Manager.

***

## 5.2.0 Pre-releases

### 5.2.0-beta2
**2018-10-10**

#### Core

* Extension method for adding Mem Cache. [#398](https://github.com/PiranhaCMS/piranha.core/issues/398)
* Extension method for adding Blob Storage. [#399](https://github.com/PiranhaCMS/piranha.core/issues/399)

#### Manager

* Make buttons fixed for Page & Post edit [#393](https://github.com/PiranhaCMS/piranha.core/issues/393)
* Fix button layout for Post & Page field. [#395](https://github.com/PiranhaCMS/piranha.core/issues/395)

#### Bugfixes

* Cannot add hyperlink to image in HTML editor. #343 [#343](https://github.com/PiranhaCMS/piranha.core/issues/343)
* Raw SQL in migration breaks in MySQL. [#375](https://github.com/PiranhaCMS/piranha.core/issues/375)
* 24 hour time format in manager date picker? [#394](https://github.com/PiranhaCMS/piranha.core/issues/394)
* Can't remove last block from Page. [#396](https://github.com/PiranhaCMS/piranha.core/issues/396)

***

### 5.2.0-beta1
**2018-10-02**

> When installing this beta, please install version `5.2.0-beta1-1` of `Piranha.Manager` as the package reference for `SignalR` was missing in the first version of the package.

#### Core

* Page redirects in sitemap for better SEO. [#340](https://github.com/PiranhaCMS/piranha.core/issues/340)
* Remove IApi from ContentTypeBuilder. [#363](https://github.com/PiranhaCMS/piranha.core/issues/363)
* Keep all Content Types in memory. [#369](https://github.com/PiranhaCMS/piranha.core/issues/369)
* Add placeholder option for fields. [#370](https://github.com/PiranhaCMS/piranha.core/issues/370)
* Add support for async `Init()` on Fields. [#374](https://github.com/PiranhaCMS/piranha.core/issues/374)
* Adding information text for a region. [#388](https://github.com/PiranhaCMS/piranha.core/issues/388)
* Rename BlogPage to ArchivePage. [#391](https://github.com/PiranhaCMS/piranha.core/issues/391)

#### Manager

* BrowserLink for live updated preview. [#287](https://github.com/PiranhaCMS/piranha.core/issues/287)
* Change Login Logo via Manager / Config. [#359](https://github.com/PiranhaCMS/piranha.core/issues/359)
* Ability to filter the manager media list. [#360](https://github.com/PiranhaCMS/piranha.core/issues/360)
* Add possibility to inject partials into the manager. [#373](https://github.com/PiranhaCMS/piranha.core/issues/373)

#### Bugfixes

* Markdown Fields not saved on first click. [#392](https://github.com/PiranhaCMS/piranha.core/issues/392)

***

## 5.1.0 Pre-releases

### 5.1.1-beta1
**2018-07-07**

#### Core

* Add support for "unlisted" block types. [#324](https://github.com/PiranhaCMS/piranha.core/issues/324)

#### Manager

* Change Page & Post edit to save via Ajax. [#292](https://github.com/PiranhaCMS/piranha.core/issues/292)

#### Bugfixes

* Adding blog post to not saved draft of a new archive causes exception. [#321](https://github.com/PiranhaCMS/piranha.core/issues/321)

***

### 5.1.0-alpha2
**2018-06-28**

#### Core

* Add support for Block Groups. [#291](https://github.com/PiranhaCMS/piranha.core/issues/291)

#### Manager

* Show Block icon and name on hover. [#303](https://github.com/PiranhaCMS/piranha.core/issues/303)
* Visual placeholders for empty HTML blocks. [#307](https://github.com/PiranhaCMS/piranha.core/issues/307)
* Set new Block dialog position depending on screen position. [#318](https://github.com/PiranhaCMS/piranha.core/issues/318)

***

### 5.1.0-alpha1
**2018-06-19**

> Please note that this version switches from .NET Core and EF Core `2.0` to `2.1`

#### Core

* Support for site-global content. [#295](https://github.com/PiranhaCMS/piranha.core/issues/295)
* Support multiple file formats in image scaling. [#296](https://github.com/PiranhaCMS/piranha.core/issues/296)
* Upgrade to .NET Core 2.1 & EF Core 2.1 [#297](https://github.com/PiranhaCMS/piranha.core/issues/297)

#### Manager

* Improve error message on failed login. [#294](https://github.com/PiranhaCMS/piranha.core/issues/294)
* Improve UX on media fields. [#299](https://github.com/PiranhaCMS/piranha.core/issues/299)

## 5.0.0 Pre-releases

### 5.0.0-beta1
**2018-05-23**

#### Core

* Added block-based content. [#202](https://github.com/PiranhaCMS/piranha.core/issues/202)
* Support for Page Copies. [#252](https://github.com/PiranhaCMS/piranha.core/issues/252)
* Support for loading content without regions & blocks. [#285](https://github.com/PiranhaCMS/piranha.core/issues/285)
* Add number Field. [#277](https://github.com/PiranhaCMS/piranha.core/pull/277)
* Updated slug generation. [278](https://github.com/PiranhaCMS/piranha.core/pull/278)
* Auto register fields used by content types. [#288](https://github.com/PiranhaCMS/piranha.core/issues/288)

#### Manager

* Added column swap for column blocks. [#281](https://github.com/PiranhaCMS/piranha.core/issues/281)
* Make scheduled entries more visible. [#283](https://github.com/PiranhaCMS/piranha.core/issues/283)

#### Bugfixes

* Image resize not working in TinyMCE. [#282](https://github.com/PiranhaCMS/piranha.core/issues/282)
* Identity module migration not working for SQLServer
* Item sorting not working for List regions.

***

### 5.0.0-alpha1
**2018-05-16**

> This release contains breaking changes. See #246, #250, #251

#### Core

* Add page/post specific Blocks. [#202](https://github.com/PiranhaCMS/piranha.core/issues/202)
* Add checkbox field. [#230](https://github.com/PiranhaCMS/piranha.core/issues/230)
* Add support for custom search queries. [#232](https://github.com/PiranhaCMS/piranha.core/issues/232)
* Add Hook for slug generation. [#243](https://github.com/PiranhaCMS/piranha.core/issues/243)
* Add tag filtering for archives. [#246](https://github.com/PiranhaCMS/piranha.core/issues/246)
* Support DI in field Init(). [#250](https://github.com/PiranhaCMS/piranha.core/issues/250)
* Rename Piranha.Extend.FieldAttribute. [#251](https://github.com/PiranhaCMS/piranha.core/issues/251)
* Add security module for AspNetCore Identity. [#271](https://github.com/PiranhaCMS/piranha.core/issues/271)

#### Manager

* Add media link to TinyMCE. [#242](https://github.com/PiranhaCMS/piranha.core/issues/242)
* Add module info to the Manager. [#248](https://github.com/PiranhaCMS/piranha.core/issues/248)
* Add custom css/js to the Manager. [#273](https://github.com/PiranhaCMS/piranha.core/issues/273)
* Add font awesome to the Manager. [#275](https://github.com/PiranhaCMS/piranha.core/issues/275)

#### Bugfixes

* Sitemap middleware includes unpublished posts. [#195](https://github.com/PiranhaCMS/piranha.core/issues/195)
* Archive router bug for Razor pages. [#248](https://github.com/PiranhaCMS/piranha.core/issues/248)
* Requesting a non-existing post should throw 404. [#261](https://github.com/PiranhaCMS/piranha.core/issues/261)

## 4.3.0 Pre-releases

### 4.3.0-beta1
**2018-03-20**

> I unfortunately forgot to update the version displayed on the login screen of the manager interface. This means that even though you have 4.3.0-beta1 installed the UI will say that the version is 4.2.1.

#### Core

* Add Select field. [#56](https://github.com/PiranhaCMS/piranha.core/issues/56)
* Add support for Generic fields. [#56](https://github.com/PiranhaCMS/piranha.core/issues/56)
* Split caching into different levels. [#96](https://github.com/PiranhaCMS/piranha.core/issues/96)
* Allow aliases to point to http:// urls. [#204](https://github.com/PiranhaCMS/piranha.core/issues/204)
* CDN support for media storage. [#205](https://github.com/PiranhaCMS/piranha.core/issues/205)
* Allow prefix in hostnames. [#209](https://github.com/PiranhaCMS/piranha.core/issues/209)
* Store requested SiteId in HttpContext. [#210](https://github.com/PiranhaCMS/piranha.core/issues/210)

#### Manager

* Drag and drop media upload. [#67](https://github.com/PiranhaCMS/piranha.core/issues/67)
* Toolbar for Markdown fields. [#85](https://github.com/PiranhaCMS/piranha.core/issues/85)
* Suggest alias when changing slugs. [#184](https://github.com/PiranhaCMS/piranha.core/issues/209)
* Show Page type name in site tree. [#212](https://github.com/PiranhaCMS/piranha.core/issues/212)

#### Bugfixes

* IApi should be injected in middleware Invoke(). [#213](https://github.com/PiranhaCMS/piranha.core/issues/213)
* Old media isn't removed when updated with new filename. [#218](https://github.com/PiranhaCMS/piranha.core/issues/218)
* Collection regions not working for posts. [#219](https://github.com/PiranhaCMS/piranha.core/issues/219)

## 4.2.0 Pre-releases

### 4.2.0-beta1
**2018-02-21**

#### Core

* Added sitemap.xml generator. [#150](https://github.com/PiranhaCMS/piranha.core/issues/150)
* Added basic project template. [#167](https://github.com/PiranhaCMS/piranha.core/issues/167)
* Fixed so start page router can handle blog pages. [#187](https://github.com/PiranhaCMS/piranha.core/issues/187)

#### Manager

* Fixed format error on post published date. [#183](https://github.com/PiranhaCMS/piranha.core/issues/183)
* Updated save behavior for posts. [#185](https://github.com/PiranhaCMS/piranha.core/issues/185)
* Added post search in the blog archive. [#188](https://github.com/PiranhaCMS/piranha.core/issues/188)
* Added manual publish date for pages. [#189](https://github.com/PiranhaCMS/piranha.core/issues/189)

***

### 4.2.0-alpha2
**2018-02-08**

#### Core

* Added alias model. [#97](https://github.com/PiranhaCMS/piranha.core/issues/97)
* Added hooks for aliases. [#105](https://github.com/PiranhaCMS/piranha.core/issues/105)
* Added hooks for categories. [#105](https://github.com/PiranhaCMS/piranha.core/issues/105)
* Added hooks for media. [#105](https://github.com/PiranhaCMS/piranha.core/issues/105)
* Added hooks for media folders. [#105](https://github.com/PiranhaCMS/piranha.core/issues/105)
* Added hooks for params. [#105](https://github.com/PiranhaCMS/piranha.core/issues/105)
* Added hooks for sites. [#105](https://github.com/PiranhaCMS/piranha.core/issues/105)
* Added hooks for tags. [#105](https://github.com/PiranhaCMS/piranha.core/issues/105)
* Fixed bug in PostRouter for multiple sites. [#181](https://github.com/PiranhaCMS/piranha.core/issues/181)

#### Manager

* Added alias management views. [#97](https://github.com/PiranhaCMS/piranha.core/issues/97)

***

### 4.2.0-alpha1
**2018-01-25**

#### Core

* Made IStorage & IStorageSession async. [#109](https://github.com/PiranhaCMS/piranha.core/issues/109)
* Added support for Azure Blob Storage. [#23](https://github.com/PiranhaCMS/piranha.core/issues/23)
* Added image scaling & image versions. [#119](https://github.com/PiranhaCMS/piranha.core/issues/119)

## 4.1.0 Pre-releases

### 4.1.0-beta2
**2018-01-12**

#### Core

* Fixed bug with empty collection regions. [#162](https://github.com/PiranhaCMS/piranha.core/issues/162)
* Added page field. [#163](https://github.com/PiranhaCMS/piranha.core/issues/163)

#### Manager
* Added custom TinyMCE plugin for Page & Post links. [#153](https://github.com/PiranhaCMS/piranha.core/issues/153)
* Added sitemap reload after move. [6ede7ac](https://github.com/PiranhaCMS/piranha.core/commit/6ede7acb8f72d495d171d1e546e527b840954777)
* Prohibited recursive page delete. [83b3176](https://github.com/PiranhaCMS/piranha.core/commit/83b3176124f8b17bad6c5426552d7a37499e5128)

***

### 4.1.0-beta1
**2018-01-08**

#### Core

* Added document field. [#157](https://github.com/PiranhaCMS/piranha.core/issues/157)
* Added video field. [#158](https://github.com/PiranhaCMS/piranha.core/issues/158)
* Added media field. [#159](https://github.com/PiranhaCMS/piranha.core/issues/159)
* Added post field. [#160](https://github.com/PiranhaCMS/piranha.core/issues/160)

***

### 4.1.0-alpha1
**2017-12-31**

#### Core

* Added category model. [#76](https://github.com/PiranhaCMS/piranha.core/issues/76)
* Added tag model. [#77](https://github.com/PiranhaCMS/piranha.core/issues/77)
* Added post model. [#78](https://github.com/PiranhaCMS/piranha.core/issues/78)

#### Manager

* Fixed init of dynamically added Editors. [#152](https://github.com/PiranhaCMS/piranha.core/issues/152)
* Manager menu needs to check claims. [#151](https://github.com/PiranhaCMS/piranha.core/issues/151)

## 4.0.0 Pre-releases

### 4.0.0-rc1
**2017-11-27**

With contributions by: [@gyretech](https://github.com/gyretech) & [@filipjansson](https://github.com/filipjansson)

#### Core

* Added more automated tests.
* Automatic internal id generation for sites [#135](https://github.com/PiranhaCMS/piranha.core/issues/135)
* Page routing for multiple sites

#### Manager

* Claims based authorization for the different admin features
* Auto focus when creating a new media folder

#### Bugfixes

* Manager media preview shows file size in bytes [#123](https://github.com/PiranhaCMS/piranha.core/issues/123)
* Manager media upload is case sensitive
* Migrations fails on MSSQL
* Transaction error on MSSQL when adding a new page
* Fixed page slug index for multiple sites [#136](https://github.com/PiranhaCMS/piranha.core/issues/136)

***

### 4.0.0-alpha9
**2017-08-26**

* Upgraded to `NetStandard 2.0` [#113](https://github.com/PiranhaCMS/piranha.core/issues/113)
* Added local TinyMCE & Image dialog. [#84](https://github.com/PiranhaCMS/piranha.core/issues/84)
* Added support for multiple Page Routes. [#112](https://github.com/PiranhaCMS/piranha.core/issues/112)
* Added `IApi` to support unit testing. [#103](https://github.com/PiranhaCMS/piranha.core/issues/103)
* Added media modal upload. [#68](https://github.com/PiranhaCMS/piranha.core/issues/68)

***

### 4.0.0-alpha8
**2017-08-18**

* Added auth support in the manager. [#82](https://github.com/PiranhaCMS/piranha.core/issues/82)
* Added config for expanded levels. [#107](https://github.com/PiranhaCMS/piranha.core/issues/107)
* Added sitemap expand/collapse. [#106](https://github.com/PiranhaCMS/piranha.core/issues/106)
* Fixed missing caching in media repository.

***

### 4.0.0-alpha7
**2017-05-23**

* Added manager config views. [#101](https://github.com/PiranhaCMS/piranha.core/issues/101)
* Added repository support for hierarchical page slugs. [#59](https://github.com/PiranhaCMS/piranha.core/issues/59)
* Support for custom field serializers. [#100](https://github.com/PiranhaCMS/piranha.core/issues/100)
* Added caching to the `MediaRepository` [#58](https://github.com/PiranhaCMS/piranha.core/issues/58)
* Fixed page edit for multiple sites [#99](https://github.com/PiranhaCMS/piranha.core/issues/99)
* Added delete site to the manager. [#98](https://github.com/PiranhaCMS/piranha.core/issues/98)
* Added logging to AspNet middleware. [#14](https://github.com/PiranhaCMS/piranha.core/issues/14)
* Added media asset update from the manager. [#94](https://github.com/PiranhaCMS/piranha.core/issues/94)
* Fixed attribute builder region sorting. [#88](https://github.com/PiranhaCMS/piranha.core/issues/88)
* Adjusted media modal. [#93](https://github.com/PiranhaCMS/piranha.core/issues/93)
* Added CI-build for Linux/Mac OS X.
* Added Test Coverage.
* Fixed cache bug in `PageRepository`.
* Changed Markdown component to [Markdig](https://github.com/lunet-io/markdig).

***

### 4.0.0-alpha6
**2017-05-02**

* Added HTTP cache for pages. [#83](https://github.com/PiranhaCMS/piranha.core/issues/83)
* Added support for `MediaTypes`. [#61](https://github.com/PiranhaCMS/piranha.core/issues/61)
* Added support for non expandable region items. [#87](https://github.com/PiranhaCMS/piranha.core/issues/87)
* Updated ImageField view with button group.
* Added Firefox fix for draggable region items. [#81](https://github.com/PiranhaCMS/piranha.core/issues/81)
* Fixed repository bug for uninitialized region items. [#80](https://github.com/PiranhaCMS/piranha.core/issues/80)

***

### 4.0.0-alpha5
**2017-04-25**

* Support for collection regions. [#74](https://github.com/PiranhaCMS/piranha.core/issues/74)
* Support for controlling region list titels.
* Fixed repository bug not removing old list items.
* Support for specifying column width for fields in the manager.

***

### 4.0.0-alpha4
**2017-04-21**

* Fixed manager crash in collection regions. [#73](https://github.com/PiranhaCMS/piranha.core/issues/73)
* Fixed media upload in Edge. [#72](https://github.com/PiranhaCMS/piranha.core/issues/72)
* Show all media information in the preview modal. [#65](https://github.com/PiranhaCMS/piranha.core/issues/65)
* Support for video in the preview modal. [#70](https://github.com/PiranhaCMS/piranha.core/issues/70)

***

### 4.0.0-alpha3
**2017-04-20**

* Added `FieldOptions` for PageTypes
* Handling of default site in `SiteRepository`
* Manager views for Sites.

***

### 4.0.0-alpha1
**2017-04-19**

First official alpha release.