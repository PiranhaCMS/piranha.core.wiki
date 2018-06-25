All of the standard repositories have built in support for caching. If enabled all models are stored in cache **before** model transformation and invalidated from cache when the model is **updated** or **deleted**.

## Enable cache

To enable repository cache simple register a cache service that implements `Piranha.ICache` in your `Startup.cs`. The following cache enables the standard memory cache:

    public void ConfigureServices(IServiceCollection services) {
        ...

        services.AddScoped<ICache, Piranha.Cache.MemCache>();

        ...
    }

This will cause the cache to be injected to all repositories when an `Api` object is created.

## About memory caching

Please note that since memory caching is handled in the memory of the web server process it does not work well for web farms or clustered environments. For these types of setups you should consider using a centralized cache.

## Custom caching

To read more about how to implement a custom cache for, please refer to [[Caching]].