The easiest way to get started is to install the packages from [NuGet](http://nuget.org). As the project is in development there's currently only pre-release packages available which will be updated frequently.

## Piranha

    install-package piranha -pre

This is the core package containing data access, application models and interfaces needed to extend the framework. This package is **not** dependent on `AspNet`.

#### Target Framework

* `NetStandard 2.0`

#### References

* `AutoMapper (>= 6.2.1)`
* `Markdig (>= 0.14.6)`
* `Microsoft.EntityFrameworkCore (>= 2.0.1)`
* `Newtonsoft.Json (>= 10.0.3)`

## Piranha.AspNetCore

    install-package piranha.aspnetcore -pre

Middleware and extensions for AspNetCore.

#### Target Framework

* `NetStandard 2.0`

#### References

* `Microsoft.AspNet.Http (>= 2.0.1)`
* `Microsoft.AspNet.Http.Extensions (>= 2.0.1)`
* `Microsoft.Extensions.Logging.Abstractions (>= 2.0.0)`
* `Piranha`

## Piranha.AspNetCore.SimpleSecurity

    install-package piranha.aspnetcore.simplesecurity -pre

Simple security implementation for development and testing.

#### Target Framework

* `NetStandard 2.0`

#### References

* `Microsoft.AspNetCore.Authorization (>= 2.0.1)`
* `Microsoft.AspNetCore.Authentication.Cookies (>= 2.0.1)`
* `Piranha`

## Piranha.AttributeBuilder

    install-package piranha.attributebuilder -pre

Package for defining and building page types from attributes. This is the prefered way to import and synchronize content types.

#### Target Framework

* `NetStandard 2.0`

#### References

* `Piranha`

## Piranha.Local.FileStorage

    install-package piranha.local.filestorage -pre

Provider for storing uploaded media assets locally on disc together with the web application.

#### Target Framework

* `NetStandard 2.0`

#### References

* `Piranha`

## Piranha.Manager

    install-package piranha.manager -pre

This is the manager interface for working and maintaining CMS data from a web browser. Built with AspNetCore Mvc & Bootstrap.

#### Target Framework

* `NetStandard 2.0`

#### References

* `Microsoft.AspNetCore (>= 2.0.1)`
* `Microsoft.AspNetCore.Mvc (>= 2.0.1)`
* `Microsoft.AspNetCore.Session (>= 2.0.1)`
* `Microsoft.AspNetCore.StaticFiles (>= 2.0.1)`
* `Microsoft.Extensions.FileProviders.Embedded (>= 2.0.0)`
* `Piranha`
* `Piranha.AspNetCore`