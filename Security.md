Piranha doesn't really care how your users gets authenticated, whether it's the end users of your application or the administrators accessing the manager interface. Instead Piranha uses the following **claims** to check if what the current user has access to:

## Core claims

* **PagePreview** - If the user is allowed to preview an unpublished page

## Manager claims

* **Admin** - If the user can log into the admin interface
* **Config** - If the user can view the config page
* **ConfigEdit** - If the user can update config settings
* **Media** - If the user can view the media page
* **MediaAdd** - If the user can upload new media
* **MediaDelete** - If the user can delete existing media
* **MediaEdit** - If the user can update existing media
* **MediaAddFolder** - If the user can add new folders in the media library
* **MediaDeleteFolder** - If the user can delete existing media folders
* **Pages** - If the user can view the page structure
* **PagesAdd** - If the user can add new pages
* **PagesDelete** - If the user can delete existing pages
* **PagesEdit** - If the user can view the page details
* **PagesPublish** - If the user can publish and unpublish pages
* **PagesSave** - If the user can update existing pages
* **Sites** - If the user can view the site page
* **SitesAdd** - If the user can add new sites
* **SitesDelete** - If the user can delete existing sites
* **SitesEdit** - If the user can view site details
* **SitesSave** - If the user can update existing sites

For more information on how to authenticate users, please refer to [[Authentication]].