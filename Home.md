Ideas for features to add to the checker

- [ ] Use the [changelog](http://themes.ghost.org/docs/changelog) to create an idea of compatibility
- [ ] Support for checking a GitHub repo
- [ ] Score / rating
- [ ] Supported feature list
    - [ ] `{{ghost_head}}` and `{{ghost_foot}}`
    - [ ] `{{navigation}}`
    - [ ] `{{get}}` or api js (_maybe break this down into more specifics? tags, recent posts, etc_)
    - [ ] jQuery
    - [ ] Comments

Things to check for:

- [ ] errors.hbs files which use layouts 
- [ ] Bad syntax in templates
- [ ] The old content zero hack
- [ ] CSS files which include assets without a cache busting query string
- [ ] Themes where hashtags won't work because foreach tags is used