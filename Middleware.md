Even though Piranha gives you the simple `app.UsePiranha()`, in some cases you might want to specify exactly which middleware to include in your application pipeline. To do so, the following extension methods are available.

### Archives

    app.UsePiranhaArchives();

This adds the middleware that resolves incoming requests for `Blog Pages` and rewrites the request to the correct controller for the selected Blog page. It listens to URL's of the following syntax:

    GET /<blogPageSlug>(/category/<categorySlug>)?/<year?>/<month?>(/page/<pageNum>)?

All parameters are optional except `blogPageSlug`, but the optional paging param must be placed last. Everything after the page number is ignored. This means that the following URL's would be valid:

    /myblog
    /myblog/category/fishing
    /myblog/page/2
    /myblog/category/fishing/page/2
    /myblog/2018
    /myblog/category/fishing/2018
    /myblog/2018/page/2
    /myblog/category/fishing/2018/page/2
    /myblog/2018/1
    /myblog/category/fishing/2018/1
    /myblog/2018/1/page/2
    /myblog/category/fishing/2018/1/page/2

The middleware will rewrite requests to the specified route or to `/archive` if no route is specified, with the arguments `id`, `year`, `month` & `page`. To handle this request your `Action` should look like this:

    [Route("archive")]
    public IActionResult Archive(Guid id, int? year = null, int? month = null, 
        int? page = null, Guid? category = null) 
    {
       ...
    }

### Pages

    app.UsePiranhaPages();

This adds the middleware that tries to resolve an incoming request to the slugs available for the current site. It listens to URL's of the following syntax:

    GET /<pageSlug>

The middleware will rewrite requests to the specified route or to `/page` if no route is specified, with the arguments `id` & `startpage`. To handle this request your `Action` should look like this:

    [Route("page")]
    public IActionResult Page(Guid id, bool startpage) {
       ...
    }

### Posts

    app.UsePiranhaPosts();

This adds the middleware that tries to resolve an incoming request to the slugs available for the current site. It listens to URL's of the following syntax:

    GET /<blogPageSlug>/<postSlug>

The middleware will rewrite requests to the specified route or to `/post` if no route is specified, with the argument `id`. To handle this request your `Action` should look like this:

    [Route("post")]
    public IActionResult Post(Guid id) {
       ...
    }


### StartPage

    app.UsePiranhaStartPage();

Adds the middleware that resolves requests to the site root. It listens to URL's of the following syntax:

    GET /

The request is rewritten the same way as for pages.