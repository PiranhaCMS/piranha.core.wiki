Controllers that handle requests from Piranha does **not** need any particular base class or attributes. In fact, when the middleware has rewritten the requests it is simply picked up and handled by the underlying web application. 

A controller serving the entire CMS functionality could be as simple as this:

    public class CmsController : Controller
    {
        private readonly Api api;

        public CmsController(IApi api) {
            this.api = api;
        }

        [Route("page")]
        public IActionResult Page(Guid id, bool startpage) {
            return View(api.Pages.GetById(id));
        }

        [Route("post")]
        public IActionResult Post(Guid id) {
            return View(api.Posts.GetById(id));
        }

        [Route("archive")]
        public IActionResult Archive(Guid id, int? year = null, int? month = null, 
            int? page = null, Guid? category = null) 
        {
            return View(api.Archives.GetById(id, page, category, year, month));
        }
    }

This controller gets `dynamic` models for all requests. In many cases you might want to have different routes for different page & post types which can load typed models, for example:

    [Route("blogpost")]
    public IActionResult BlogPost(Guid id) {
        return View(api.Posts.GetById<BlogPost>(id));
    }