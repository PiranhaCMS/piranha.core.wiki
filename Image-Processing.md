Piranha has built in support for **scaling** and **cropping** uploaded images on demand. The new image is saved in the configured `storage` so that it can be reused on subsequent requests. To enable image processing you need to register a service that implements `IImageProcessor`, for example the package `Piranha.ImageSharp`.

## Installation

Install the **ImageSharp** implementation of of `IImageProcessor` by adding the NuGet package:

    Piranha.ImageSharp

## Via the MediaRepository

Images can be scaled by calling the MediaRepository.

    // Scales the image to the given width
    var scaledUrl = api.Media.EnsureVersion(id, width);
    var scaledAsync = await api.Media.EnsureVersionAsync(id, width);

    // Scales and crops the image to the given width & height
    var scaledCroppedUrl = api.Media.EnsureVersion(id, width, height);
    var scaledCroppedAsync = await api.Media.EnsureVersionAsync(id, width, height);

Please note that since the `IStorage` & `IStorageSession` interfaces are **async**, the synchronous versions of the methods are merely **wrappers** around the async versions.

## Via the ImageField

The `ImageField` also has a method for scaling & cropping images. This is merely a wrapper for the methods available in the `MediaRepository` but it can still be useful when calling from a `.cshtml` view.

    @model MyProject.Models.MyPage
    @inject Piranha.IApi Api

    <div>
      @if (Model.PrimaryImage.HasValue) {
        <img src="@Model.PrimaryImage.Resize(Api, 400)">
      }
    </div>