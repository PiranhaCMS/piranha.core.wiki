## Default Media Types

By default Piranha allows the follow files to be uploaded into the **Media** library.

* `.jpg` & `.jpeg` images
* `.png` images
* `.mp4` videos
* `.pdf` documents

The reason for such a restrictive upload policy is simply that these are the types of files that are supported on most devices, included the different mobile devices out there. 

## Adding Media Types

If you need to handle more media types in your application you can easily register them in your application startup after the `Piranha.App` has been initialized. The following code will for example allow `.gif` images.

    Piranha.App.MediaTypes.Images.Add(".gif", "image/gif");

It's very import to classify the media types your add correctly in terms of what type it is (document, image or video). This is so that Piranha knows what to do with the file.