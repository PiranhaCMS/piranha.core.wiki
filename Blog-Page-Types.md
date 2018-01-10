Blog pages work in the same way as regular pages except that they also function as an archive for posts. Your site can contain **multiple** blog pages, each with its unique set of `Categories`, `Tags` and `Posts`.

If your blog page has the slug `/news`, then the posts for that blog will have the slugs `/news/my-post-slug`. You also get a lot of archive functionality out-of-the-box, read more about that under [[Middleware]].

## Defining A Blog Page Type

A blog page is defined the same way as a normal page type except that the model should derive from `BlogPage<T>` instead of `Page<T>`.

    [PageType(Title = "News Page")]
    public class NewsPage : BlogPage<NewsPage>
    {
        [Region(Title = "Header")
        public MarkdownField Header { get; set; }        
    }

The main difference between the different base classes is that `BlogPage<T>` contains an additional property `Archive` which contains the posts loaded by the current archive request. To load a blog page from the api you use:

    var page = api.Archives.GetById<NewsPage>(id, page, year, month);

If you only want to load the page without the post archive, you can get it from the regular page api:

    var page = api.Pages.GetById<NewsPage>(id);

## Other Setup 

Setting up routing, meta-data and importing the blog is done in the same way as for normal pages. For more documentation, see [[Page Types]].