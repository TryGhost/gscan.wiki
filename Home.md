Ideas for features to add to the checker

- [ ] Use the [changelog](http://themes.ghost.org/docs/changelog) to create an idea of compatibility
- [ ] Support for checking a GitHub repo
- [ ] Score / rating
- [ ] Supported feature list
    - [ ] `{{ghost_head}}` and `{{ghost_foot}}`
    - [ ] `{{navigation}}`
    - [ ] post images `{{image}}` inside posts on post list, or post page
    - [ ] next / previous posts
    - [ ] `{{get}}` or api js (_maybe break this down into more specifics? tags, recent posts, etc_)
    - [ ] jQuery
    - [ ] Comments

Things to check for:

- [ ] errors.hbs files which use layouts / helpers
- [x] Bad syntax in templates
- [ ] The old content zero hack
- [ ] CSS files which include assets without a cache busting query string
- [ ] Themes where hashtags won't work because foreach tags is used
- [ ] JS which uses the RSS feed to do things which the API should be used for
- [ ] Deprecated CSS classes
- [ ] Deprecated helpers
- [ ] Using the `{{url}}` helper