Blog posts can be a range of things. The main reason for including these, even considering their formatting and structure could be handled by the static content engine, is to allow for a more accessable place to add and edit static content. Not everyone has access to a computer with an FTP client all the time so editing static blocks isn't always an option.

With blog posts you can configure Tumult to look for posts in a GitHub repo instead of locally. This allows you to edit, create, and even remove posts without having to touch an FTP client. You only need access to a web browser. Let's discuss how some of this works.

# Post Configuration

The first 6 lines of every blog post **must** contain the following block of code:

```
---

title = "Your Blog Post Title"
description = "A short description of your blog post."

---
```

The `title` and `description` must be in double quotes, but the content and length of them do not matter. After this block of code, you are free to use any content you wish. Simply format it using Markdown and you're all set! Once you have everything typed up, save your file in the following format: `YYYY-MM-DD_example_title.md` The date must be in that format and you need to split the date and remaining text with an underscore. The file format, currently, must be `.md` but this will change to support: `.markdown`, `.mkd`, and `.md` in the future.

You can configure how the date is displayed when called in theme styles by editing the `TUMULT_POST_DATEFORMAT` constant in `config/master.php`. You must use parameters that work with the PHP date() function and using time based parameters will probably not function as you desire.

# Remote or Local?

As mentioned above you can opt to utilize a GitHub repo to store your blog posts. To do this:

1. You need a GitHub account and be semi-fluent in using it.
2. Create a repo of any name and create a folder called `_posts`.
3. Place your posts, following the above format, inside the `_posts` directory.
4. Modify your `config/master.php` file and change `TUMULT_POSTLOCATION` from `_posts` to `yourgithubname/reponame`.

Congratulations, your blog posts are now fetched from your GitHub repo.

If you wish to just place your posts along side your Tumult install, just leave the `TUMULT_POSTLOCATION` set to `_posts` and any posts inside the `_posts` directory will be displayed.