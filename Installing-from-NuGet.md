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

## Piranha.AspNet

    > install-package piranha.aspnet -pre

## Piranha.AttributeBuilder

    > install-package piranha.attributebuilder -pre

## Piranha.Local.FileStorage

    > install-package piranha.local.filestorage -pre

## Piranha.Manager

    > install-package piranha.manager -pre
