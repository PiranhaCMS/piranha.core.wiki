The `ApplicationService` is a **scoped** service that simplifies access to common objects for the current request. In the following examples we assume that the ApplicationService has been injected with the name `WebApp` with the following line in your `_ViewImports.cshtml`.

    @inject Piranha.AspNetCore.Services.IApplicationService WebApp

## Api

    @WebApp.Api

Gives you access to the current scoped `IApi` instance. 

## SiteHelper

The `SiteHelper` provides information regarding the site for the current request.

### Id

    @WebApp.Site.Id

Gets the `Id` of the current site.

### Sitemap

    @WebApp.Site.Sitemap

Gets the `Sitemap` for the current site. This can for example be used for rendering menus.

### GetContent<T>

    @WebApp.Site.GetContent<T>()

Gets the current site content with the specified `Site Type`. This is used if you have registered and selected a Type for your site for **Site Global Content**.

## MediaHelper

The `MediaHelper` exposes helpers for manipulating uploaded media.

### ResizeImage

    @WebApp.Media.ResizeImage(ImageField image, int width, int? height = null)

Resizes the given `ImageField` to the specified dimensions and returns the `PublicUrl` to the resized file. If only **width** is specified the image is **scaled** with the same proportions. If both **width** and **height** is specified the image is both **scaled** and **cropped**.

    @WebApp.Media.ResizeImage(Media image, int width, int? height = null)

Resizes the given `Media` to the specified dimensions and returns the `PublicUrl` to the resized file. If only **width** is specified the image is **scaled** with the same proportions. If both **width** and **height** is specified the image is both **scaled** and **cropped**.