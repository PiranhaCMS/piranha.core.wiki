When adding custom **blocks**, **fields** or even complete **views** to the Manager interface you might need to inject your own `css` or `js` resources into the Manager. This can be done by accessing the `Manager` **module** in `Configure` in your Application Startup.

## Adding Stylesheets

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, 
        IServiceProvider services)
    {
        ...

        Piranha.App.Modules.Get<Piranha.Manager.Module>()
            .Styles.Add("~/assets/css/mystyles.css");

        ...
    }

## Adding Javascripts

    public void Configure(IApplicationBuilder app, IHostingEnvironment env,
        IServiceProvider services)
    {
        ...

        Piranha.App.Modules.Get<Piranha.Manager.Module>()
            .Scripts.Add("~/assets/js/myscripts.js");

        ...
    }
