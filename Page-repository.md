### GetStartpage

Get the startpage of the site. In Piranha the startpage is the **first** page on the **first** level of the page hierarchy.

    // Gets the startpage as a dynamic model.
    PageModel GetStartpage()

    // Gets the startpage as a strongly typed model.
    T GetStartpage<T>() where T : PageModel<T>

### GetById

    // Gets the dynamic model with the specified id.
    PageModel GetById(Guid id)

    // Gets the strongly typed model with the specified id.
    T GetById<T>(Guid id) where T : PageModel<T>

Gets the page with the specified unique id. If no page is found with the specified id, `null` is returned.

### GetBySlug

    // Gets the dynamic model with the specified slug.
    PageModel GetBySlug(string slug)

    // Gets the strongly typed model with the specified slug.
    T GetBySlug<T>(string slug) where T : PageModel<T>

Gets the page with the specified unique slug. If no page is found with the specified slug, `null` is returned.

### GetByParentId

    // Gets the dynamic models with the specified parent id.
    IList<PageModel> GetByParentId(Guid? parentId);

Gets the pages with the specified parent id. If `null` is given as parent id the pages on the **first** level in the hierarchy is returned.

### Save

    // Saves the given page model.
    void Save<T>(T model) where T : PageModel<T>

Saves the given page model. This method works for both strongly typed and dynamic page models.

### Delete

    // Deletes the given page model
    void Delete<T>(T model) where T : PageModel<T>
   
    // Deletes the page with the given id
    void Delete(Guid id)

Deletes the specified page.