This page contains all updates made between **official** releases. For information about what's been updated between pre-releases, please refer to [[Pre-release Changelog]].

## Version 4.0.2
**2017-12-12**

Intermediate release that addresses the following problems.

### Manager

* Added policy permissions support for menu. [#151](https://github.com/PiranhaCMS/piranha.core/issues/151)
* Fixed initialization for dynamically inserted HTML-editors. [#152](https://github.com/PiranhaCMS/piranha.core/issues/152)

***

## Version 4.0.1
**2017-12-02**

Intermediate release that addresses the following problems.

### Manager

* Fixed bug in media modal [c5b65aa](https://github.com/PiranhaCMS/piranha.core/commit/c5b65aad9762e144bb9adfad317fa34b7dcf97b6)

***

## Version 4.0.0
**2017-12-01**

First official release with support for building page based sites.

With contributions by: [@gyretech](https://github.com/gyretech) & [@filipjansson](https://github.com/filipjansson)

### Core

* Completely rewritten for NetStandard 2.0 & EF Core
* Smart pluggable caching
* Pluggable file storage
* SEO-friendly URL’s & meta-data
* Claims-based admin permissions

### Content

* Templated page types
* Multiple sites with hostname-based routing
* HTML and Markdown content
* Hierarchical media library

### Manager

* Simple and intuitive interface
* Responsive down to portrait tablets
* Extensible