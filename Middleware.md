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