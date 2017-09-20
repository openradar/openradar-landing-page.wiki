# HowTo Add Pages

A new page is added by creating a new file under the `pages`-folder. The filename should be all lowercase (eg. `newpage.md`).

The content of the file depends on the used format (Markdown, reStructuredText, AsciiDoc). Here we use Markdown.

```Markdown
---
Title: New Page about Weather Radar Phenomena
---
# Weather Phenomena in the Northern Hemisphere

Some text about things
```

The page can be linked everywhere inside the whole project. If the page should be made available to the site-menu, it need to be added to the `MENUITEMS` in the [pelicanconf.py](https://github.com/openradar/openradar-landing-page/blob/master/pelicanconf.py).