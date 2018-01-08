Piranha doesn't really care how your users gets authenticated, whether it's the end users of your application or the administrators accessing the manager interface. Instead Piranha uses the following **claims** to check if what the current user has access to:

## Core claims

* **PiranhaPagePreview** - If the user is allowed to preview an unpublished page
* **PiranhaPostPreview** - If the user is allowed to preview an unpublished post

## Manager claims

* **PiranhaAdmin** - If the user can log into the admin interface
* **PiranhaConfig** - If the user can view the config page
* **PiranhaConfigEdit** - If the user can update config settings
* **PiranhaMedia** - If the user can view the media page
* **PiranhaMediaAdd** - If the user can upload new media
* **PiranhaMediaDelete** - If the user can delete existing media
* **PiranhaMediaEdit** - If the user can update existing media
* **PiranhaMediaAddFolder** - If the user can add new folders in the media library
* **PiranhaMediaDeleteFolder** - If the user can delete existing media folders
* **PiranhaPages** - If the user can view the page structure
* **PiranhaPagesAdd** - If the user can add new pages
* **PiranhaPagesDelete** - If the user can delete existing pages
* **PiranhaPagesEdit** - If the user can view the page details
* **PiranhaPagesPublish** - If the user can publish and unpublish pages
* **PiranhaPagesSave** - If the user can update existing pages
* **PiranhaPosts** - If the user can view posts
* **PiranhaPostsAdd** - If the user can add new posts
* **PiranhaPostsDelete** - If the user can delete existing posts
* **PiranhaPostsEdit** - If the user can view the post details
* **PiranhaPostsPublish** - If the user can publish and unpublished posts
* **PiranhaPostsSave** - If the user can update existing posts
* **PiranhaSites** - If the user can view the site page
* **PiranhaSitesAdd** - If the user can add new sites
* **PiranhaSitesDelete** - If the user can delete existing sites
* **PiranhaSitesEdit** - If the user can view site details
* **PiranhaSitesSave** - If the user can update existing sites

For more information on how to authenticate users, please refer to [[Authentication]].