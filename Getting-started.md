## Configure the services

When configuring the services you should add all of the Piranha modules you want to use, for example the data provider for Entity Framework and the manager interface.

    public void ConfigureServices(IServiceCollection services) {
      ...

      services.AddPiranhaEF(options => 
        options.UseSqlServer(Configuration.GetConnectionString("Piranha")));
      services.AddPiranhaManager();
    }

<a name="Configure" />

## Configure the application

Once the services has been configure you initialize the Piranha CMS application. The following example uses all of the available middleware. When you initialize the application you can provide additional modules that was not registered in `ConfigureServices` as well.

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory) {
      ...

      // Initialize the piranha application
      App.Init(api);

      // Use all of the available middleware
      app.UsePiranha();
      app.UsePiranhaManager();

      ...
    }

<a name="Middleware" />
## The available middleware

### Archives

    app.UsePiranhaArchives();

Middleware for automatically handling post archives for categories. The archive middleware supports filtering on `year`, `month` and paging. The paging always comes last in the URL syntax:

    GET /{category}/{year?}/{month?}/page/{pagenum?}

### Pages

    app.UsePiranhaPages();

Middleware that handles all routing for pages based on slug. Requests for the site startpage with an empty URL is not handled by this middleware.

    GET /{slug}

### Posts

    app.UsePiranhaPosts();

Middleware that handles all routing for posts based on slug. Post permalinks are constructed from its category & slug.

    GET /{category}/{slug}

### Startpage

    app.UsePiranhaStartPage();

Middleware that handles requests to the site with an empty request URL.

    GET /

### Give me everything

    app.UsePiranha();

Simply activates all of the above middleware.