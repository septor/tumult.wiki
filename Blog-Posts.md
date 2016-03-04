This article will grow once more of the script is written. For now, let's explain the `TUMULT_POSTLOCATION` define.

If you want to store your blog posts along side your "installation" of Tumult, you can do that by setting `TUMULT_POSTLOCATION` to `_posts`. Now Tumult will look inside the `_posts` directory and display all your blog posts from there.

If you want to store your blog posts on a repo hosted on GitHub (which allows for online editing from anywhere you have access to a web browser!) you need to do a few things:

1. Have a GitHub account (let's say your username is `rickybobby`).
2. Create a new repository (you can name it whatever you want, let's say you name it `tumult`).
3. Place your blog posts inside a `_posts` directory within the repo.
4. Inside your `master.php` config file, change `TUMULT_POSTLOCATION` to `rickybobby/tumult`.

Now just push your blog posts into the `_posts` directory of your repo and Tumult will handle the rest!
