Tumult's theme engine is very simple, but allows you to utilize mostly any website template you want. With a huge thanks to Mustache.php we're able to use shortcodes to render most of the content that Tumult handles. In order to process these on different aspects of your site, you define how content is displayed within STYLES inside your theme's `styles.php` file.

## Core Styles

There are only a small handful of core styles used, actually, it's just two.

### POST_STYLE

This is how you stylize your blog posts.

`define('POST_STYLE', '');`

It converts the following shortcodes into content from the blog post:

* `{{title}}` - The blog post's title.
* `{{description}}` - The blog post's description.
* `{{content}}` - The blog post's content, everything under the post definitions.
* `{{created}}` - The date (as gathered from the file name) the blog post was created.
* `{{updated}}` - The date (based on the last time the file was modified) the blog post was last updated.

### STATIC_STYLE

This is how you stylize your static content blocks.

`define('STATIC_STYLE', '');`

It converts the following shortcodes:

* `{{content}}` - The contents of the static markdown file.
