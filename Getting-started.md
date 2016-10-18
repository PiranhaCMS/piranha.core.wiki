## Configuring the services

Piranha CMS needs to have its application Api resolved which is preferably configured along with the other services. If the Api needs other services these should be registered as well. In the following example we're using the Entity Framework Api provider.

    public void ConfigureServices(IServiceCollection services) {
      ...

      services.AddDbContext<Piranha.EF.Db>(...);
      services.AddScoped<IApi, Piranha.EF.Api>();
    }

## Configure the application

Once the services has been configure you initialize the Piranha CMS application and then add the parts you want to use in your web application. The following example uses all of the available middleware. When you initialize the application you provide the different modules your application uses, in the following example the Entity Framework module is used.

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory) {
      // Initialize the piranha application
      App.Init(api, new Piranha.EF.Module());

      app.UsePiranha();
    }

### Configuring middleware

    // Middleware handling post archives
    app.UsePiranhaArchives();
    // Middleware handling page routing
    app.UsePiranhaPages();
    // Middleware handling post routing
    app.UsePiranhaPosts();
    // Middleware handling routing for the application root
    app.UsePiranhaStartPage();

    // Adds all of the above middleware
    app.UsePiranha();