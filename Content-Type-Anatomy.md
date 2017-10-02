Content types are the definition of how you want to structure your content. It should be structured in way so that it's easy accessible from your application code, but also so that it's easy to understand and maintain by the admin users of the CMS that will add new, and maintain existing content. It's **your** responsibility
when setting up this structure that you do it in a way that helps the website stay alive and current.

To do this you have the following tools to your help.

## Regions

Regions are the top-most level you can use to structure the different pieces of content that makes up a page. They are very flexible and can be configured in several ways, for example:

* A single field region - for main content regions
* A composite region made up of several fields
* A sortable collection of both of the above.

The preferred way to define you content types is to use the package `Piranha.AttributeBuilder` which lets you use attributes to markup your models with. The region attribute has the following Properties.

#### Title

Optional title to be shown in the manager interface. If this property is left empty the **property name** is used.

    [Region(Title = "Main content")]
    public MarkdownField MainContent { get; set; }

#### ListTitle

The optional field name of a composite region that should be used when rendering the collapsed list items in the manager interface.

    public class MyRegion
    {
        [Field]
        public StringField Title { get; set; }
        [Field]
        public TextField Body { get; set; }
    }

    ...

    [Region(ListTitle = "Title")]
    public IList<MyRegion> Teasers { get; set; }

#### ListPlaceholder

Optional text to show when a new list item has been created until it's been saved.

    [Region(ListTitle = "Title", ListPlaceholder = "New Teaser")]
    public IList<MyRegion> Teaser { get; set; }

#### ListExpand

If the list item should be expandable or if the fields should be shown directly in the list. The default behavior is `true` but it can be useful to set it to `false` if you have a single field region or a very simple list region. The example below will create a list of image fields and show them directly in the list.

    [Region(ListExpand = false)]
    public IList<ImageField> Images { get; set; }

#### SortOrder

Optional sort order. This can be useful if you want to inherit a base class containing regions and you want to force them into being displayed in a certain way in the manager interface. The default sort order is in the order they are declared in the class.

## Fields

Fields hold the actual content of the regions. Fields are also specified on your model classes with attributes. Please note that only fields in a **composite** region need to be marked as fields, field properties that are marked with the `Region` attribute will be handled as a single field region. The field attribute also has some properties for changing its default behavior.

#### Title

Optional title to be shown in the manager interface. If this property is left empty the **property name** is used.

    public class MyRegion
    {
        [Field(Title = "The Title")]
        public StringField Title { get; set; }
        [Field]
        public TextField Body { get; set; }
    }

#### Options

A set of flags defining additional field behavior. At the moment the only flag available is `HalfWidth` which tells the manager interface that the field should only take up 50% of the available space so that another field can be display next to it.

    public class MyRegion
    {
        [Field(Options = FieldOption.HalfWidth)]
        public StringField Title { get; set; }
        [Field(Options = FieldOption.HalfWidth)]
        public StringField SubTitle { get; set; }
        [Field]
        public TextField Body { get; set; }
    }

For a complete description of the available field types, please refer to [[Field Types]].