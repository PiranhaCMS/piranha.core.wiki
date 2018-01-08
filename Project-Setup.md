## Configure the services

When configuring the services you should register of the Piranha modules you want to use. As an example, let's look at the service configuration for the **example** project that uses `SQLite` and  `Piranha.AspNetCore.SimpleSecurity`.

    public IServiceProvider ConfigureServices(IServiceCollection services) {
        services.AddMvc(config => {
            config.ModelBinderProviders.Insert(0, new Piranha.Manager.Binders.AbstractModelBinderProvider());
        });

        services.AddDbContext<Db>(options =>
            options.UseSqlite("Filename=./piranha.coreweb.db"));            
        services.AddSingleton<IStorage, FileStorage>();
        services.AddScoped<IDb, Db>();
        services.AddScoped<IApi, Api>();
        services.AddPiranhaSimpleSecurity(
            new Piranha.AspNetCore.SimpleUser(Piranha.Manager.Permission.All()) {
                UserName = "admin",
                Password = "password"
            }
        );
        services.AddPiranhaManager();

        return services.BuildServiceProvider();
    }

## Configure the application

Once the services has been configure you initialize the Piranha CMS application. Let's again look at how it's done in the example project. Please note that generic AspNetCore setup has been omitted.

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, IServiceProvider services) {
        ...

        // Initialize Piranha
        var api = services.GetService<IApi>();
        App.Init(api);

        // Build page types
        var pageTypeBuilder = new Piranha.AttributeBuilder.PageTypeBuilder(api)
            .AddType(typeof(Models.StandardPage))
            .AddType(typeof(Models.TeaserPage));
        pageTypeBuilder.Build()
            .DeleteOrphans();

        // Register middleware
        app.UseStaticFiles();
        app.UsePiranhaSimpleSecurity();
        app.UsePiranha();
        app.UsePiranhaManager();
        app.UseMvc(routes => {
            ...
        });

        ...
    }

The important part here is the **order** in which middleware is registered. The current `security` component should always be registered before the rest of the Piranha middleware, and the rest of the Piranha middleware should be registered **before** MVC. This is needed as the middleware re-writes the request and passes it on to the correct MVC route that should handle it.

## Specifying which parts of the application to use

Even though Piranha gives you the simple `app.UsePiranha()`, in some cases you might want to specify exactly which middleware to include in your application pipeline. To do so, the following extension methods are available.

### Archives

    app.UsePiranhaArchives();

This adds the middleware that resolves incoming requests for post archives and rewrites the request to the correct controller for the selected Blog page.

### Pages

    app.UsePiranhaPages();

This adds the middleware that tries to resolve an incoming request to the slugs available for the current site.

### Posts

    app.UsePiranhaPosts();

This adds the middleware that tries to resolve an incoming request to the slugs available for the current site.

### StartPage

    app.UsePiranhaStartPage();

Adds the middleware that resolves requests to the site root.