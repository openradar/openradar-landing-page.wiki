# HowTo Add News

A new article is added by creating a new file under the `posts`-folder. The filename should be all lowercase and speaking (eg. `weather-phenomena.md`).

The content of the file depends on the used format (Markdown, reStructuredText, AsciiDoc). Here we use Markdown.

```Markdown
---
Title: OpenRadarScience Webpage Online
Date: 2017-09-19 00:00
Category: News
Authors: openradar
Tags: news, openradar
---

The open source software community specializing in weather radar has it's new web site up and running.
```

Here we take `News` as `Category` to distinguish it from the [[Projects | dev. Projects]. If necessary, we can choose more categories. We also can have different Authors, which might come in handy later.

To tag the articles, we just add all relevant tags. In the final site, the user can choose from all available tags and categories.