Before you can start working with pages you need to define the different page types you need. The page types are the data representation of the different templates you need in you website.

### Regions & Fields

Pages are made up of **regions** which can contain one, or several **fields**. The different field types available are covered in the section `Field types`.

### JSON Builder

If you plan on working with **dynamic** page models the natural choice is to build your types using JSON. You can define your page types in any json files as long as it has a `PageTypes` property containing an array with the available types. Below is a simple example of a start page that has **three** regions, one Html region, one complex region with a title & body and one collection region for a slider.

    {
      "PageTypes": [
        {
          "Id": "Start",
          "Title": "Start page",
          "Route": "start",
          "Regions": [
            {
              "Id": "Content",
              "Title": "Main content",
              "Fields": [
                {
                  "Type": "Html"
                }
              ]
            },
            {
              "Id": "Intro",
              "Fields": [
                {
                  "Id": "Title",
                  "Type": "String"
                },
                {
                  "Id": "Body",
                  "Type": "Text",
                }
              ]
            },
            {
              "Id": "Slider",
              "Collection": true,
              "Max": 4,
              "Fields": [
                {
                  "Id": "Title",
                  "Type": "String"
                },
                {
                  "Id": "Body",
                  "Type": "Html"
                }
              ]
            }
          ]
        }
      ]
    }

| Page type         | Value  | Description |
|:------------------|:-------|:------------|
| Id                | string | **Mandatory**: The unique id. |
| Title             | string | **Mandatory**: The display title used in the manager interface. |
| Route             | string | The route used for handling requests. |

| Region            | Value  | Description |
|:------------------|:-------|:------------|
| Id                | string | **Mandatory**: The unique id used when accessing the region from the page model. |
| Title             | string | Display title used in the manager interface. If empty the `Id` will be used. |
| Collection        | bool   | If the region is a collection of values. |
| Max               | int    | The maximum number of items if this is a collection. |
| Min               | int    | The minimum number of items if this is a collection. |

To build your page types from your `Startup.cs` you use the following syntax.

    var typeBuilder = new Piranha.Builder.Json.PageTypeBuilder(api)
      .AddJsonFile("pagetypes.json");
    typeBuilder.Build();

### Attribute Builder

If you plan on working with strongly typed page models it's logical to use Attributes to build your types. Below is an example of the same page type as above.

    public class SliderItem
    {
        [Field]
        public StringField Title { get; set; }
        [Field]
        public HtmlField Body { get; set; }
    }

    public class IntroBlock
    {
        [Field]
        public StringField Title { get; set; }
        [Field]
        public TextField Body { get; set; }
    }

    [PageType(Id = "Start", Title = "Start page", Route = "start")]
    public class StartPageModel : Page<StartPageModel>
    {
        [Region(Title = "Main content")]
        public HtmlField Content { get; set; }
        [Region]
        public IntroBlock Intro { get; set; }
        [Region(Max = 4)]
        public IList<SliderItem> Slider { get; set; }

        public StartPageModel() {
            Slider = new List<SliderItem>();
        }
    }

To build your page types from your `Startup.cs` you use the following syntax.

    var typeBuilder = new Piranha.Builder.Attribute.PageTypeBuilder(api)
      .AddType(typeof(StartPageModel));
    typeBuilder.Build();