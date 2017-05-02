The easiest way to get started is to install the packages from NuGet. As the project is currently development there's only pre-release packages available which will be updated frequently. The following core packages are currently available:

## Piranha

    > install-package piranha -pre

This is the core package containing data access, application models and interfaces needed to extend the framework. This package is **not** dependent on `AspNet`.

### References

* `NetStandard 1.4`
* `AutoMapper (>= 5.2.0)`
* `Dapper (>= 1.50.2)`
* `Markdown (>= 2.2.1)`
* `NETStandard.Library (>= 1.6.1)`
* `Newtonsoft.Json (>= 9.0.1)`

## Piranha.AspNetCore

    > install-package piranha.aspnetcore -pre

Middleware and extensions for AspNetCore.

### References

* `Microsoft.AspNet.Http (>= 1.1.1)`
* `Microsoft.AspNet.Http.Extensions (>= 1.1.1)`
* `NETStandard.Library (>= 1.6.1)`
* `Piranha`

## Piranha.AttributeBuilder

    > install-package piranha.attributebuilder -pre

Package for defining and building page types from attributes. This is the prefered way to import and synchronize content types.

### References

* `NETStandard.Library (>= 1.6.1)`
* `Piranha`

## Piranha.Local.FileStorage

    > install-package piranha.local.filestorage -pre

Provider for storing uploaded media assets locally on disc together with the web application.

### References

* `NETStandard.Library (>= 1.6.1)`
* `Piranha`

## Piranha.Manager

    > install-package piranha.manager -pre

This is the manager interface for working and maintaining CMS data from a web browser. Built with AspNetCore Mvc & Bootstrap.

### References

* `Microsoft.AspNetCore (>= 1.1.1)`
* `Microsoft.AspNetCore.Mvc (>= 1.1.2)`
* `Microsoft.AspNetCore.Session (>= 1.1.1)`
* `Microsoft.AspNetCore.StaticFiles (>= 1.1.1)`
* `Microsoft.Extensions.FileProviders.Embedded (>= 1.1.0)`
* `NETStandard.Library (>= 1.6.1)`
* `Piranha`
* `Piranha.AspNetCore`
