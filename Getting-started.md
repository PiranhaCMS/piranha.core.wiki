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

## The available middleware

### Archives

    app.UsePiranhaArchives();

Middleware for automatically handling post archives for categories. The archive middleware supports filtering on `year`, `month` and paging. The paging always comes last in the URL syntax:

    GET /{category}/{year?}/{month?}/page/{pagenum?}

### Pages

    app.UsePiranhaPages();

Middleware that handles all routing for pages based on slug. Requests for the site startpage with an empty URL is not handled by this middleware.

### Posts

    app.UsePiranhaPosts();

Middleware that handles all routing for posts based on slug. Post permalinks are constructed from its category & slug.

    GET /{category}/{slug}

### Startpage

    app.UsePiranhaStartPage();

Middleware that handles requests to the site with an empty request URL.

### Give me everything

    app.UsePiranha();

Simply activates all of the above middleware.