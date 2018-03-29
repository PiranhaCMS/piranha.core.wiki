## Register a cache service

To enable caching you have to register a service for it. The caching service has to implement the `ICache` interface in the `Piranha` namespace. As cache services are global for the application they should be registered as **singletons**. For example, this is how you register the default [[Memory Caching]] in 

    public IServiceProvider ConfigureServices(IServiceCollection services) {
        ...

        services.AddSingleton<ICache, Piranha.Cache.MemCache>();

        ...
    }

## Set the desired cache level

By default Piranha caches **EVERYTHING** when a Cache Service is registered, but you can configure the cache level by setting the property `Piranha.App.CacheLevel`. You can choose between the following levels:

### CacheLevel.None

Nothing is cached even if a cache service is registered.

### CacheLevel.Minimal

The following data is kept in cache:

* Sites
* Params

### CacheLevel.Basic

The following data is kept in cache:

* Sites
* Params
* PageTypes
* PostTypes

### CacheLevel.Full

Everything is kept in cache.