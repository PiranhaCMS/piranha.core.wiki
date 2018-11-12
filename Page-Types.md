***

**For general information of the different rules & components available when defining content types, please refer to [[Content Type Anatomy]].**

***

Page types are the content templates for your pages. Remember that this does not necessarily mean that all pages of the same Page type has to be rendered the same way, it simply means that they contain the same fields.

The preferred way of importing Page types is by using the `Piranha.AttributeBuilder` package. With this package you can directly mark your **Page models** with the Attributes needed.


## Defining A Page Type

Here's a simple example of a page with a single `MarkdownField` as content.

    [PageType(Title = "Markdown Page")]
    public class MarkdownPage : Page<MarkdownPage>
    {
        [Region(Title = "Main Content")]
        public MarkdownField Body { get; set; }
    }

To import this page type during your application startup you add the following line to your `Configure` method.

    var builder = new PageTypeBuilder(api)
        .AddType(typeof(MarkdownPage));
    builder.Build();

As you can see the `PageTypeAttribute` allows you to set the **title** that will be displayed in the manager interface. If this property is left blank the class name is used.

## Disable Blocks For Page Types

If you don't want to use the **Block Editor** you can disable this for your Page Type by adding the following to the Attribute.

    [PageType(Title = "Markdown Page", UseBlocks = false)]

## Page Routing

By default, all page request are rewritten to the route `/page`. Since you want to load different model types for your pages, and often render them by different views you need to specify which route should handle your Page type. Let's say we have a page that also displays a banner on top.

    [PageType(Title = "Markdown Page")]
    [PageTypeRoute(Title = "Default", Route = "/bannerpage")]
    public class BannerPage : Page<BannerPage>
    {
        public class BannerRegion 
        {
            [Field]
            public StringField Title { get; set; }
            [Field]
            public ImageField Image { get; set; }
            [Field]
            public TextField Body { get; set; }
        }

        [Region(Title = "Main Content")
        public MarkdownField Body { get; set; }

        [Region]
        public BannerRegion Banner { get; set; }
    }

As you can see, requests for pages of this page type will now be routed to `/bannerpage`.

## Specifying Multiple Page Routes

Let's say we would also like to use our Banner Page as the Startpage of the site, but we might want to handle it differently by adding some content from another system, or send it to a different view. We can then just add a second `PageRouteAttribute` to our class.

    [PageType(Title = "Markdown Page")]
    [PageTypeRoute(Title = "Default", Route = "/bannerpage")]
    [PageTypeRoute(Title = "Start Page", Route = "/startpage")]
    public class BannerPage : Page<BannerPage>
    {
        ...
    }

By adding a second route the page **settings** will now show a dropdown where the editor can select which route the current page should use.