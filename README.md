# gopika-redirect

Short links for Gopika for San Diego, served by GitHub Pages.

Each file in `_links/` is one link. The file name is the path, so `_links/pledge.md` is `/pledge`. `_links/index.md` is the bare address, which goes to gopikaforsd.com.

## Add a link

Copy `_links/pledge.md`, rename it, and change the lines between the `---`:

```yaml
---
to: https://example.com/where-it-goes
title: Shows as the headline in link previews and the browser tab
description: Optional. The line under the headline in link previews.
---
```

Use lowercase letters, numbers and dashes in file names. Commit and push to `main`, and GitHub Pages publishes it in a minute or two.

Every link uses the campaign favicon and preview image in `assets/`, copied from the main site. If those change there, copy them here too.
