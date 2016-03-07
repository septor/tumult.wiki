The Twitter service allows you to display your latest status on your Tumult install. In order to utilize the Twitter service you need to [create an app](https://apps.twitter.com/) and gather a few things for authentication to work correctly.

Once you've created your Twitter app, open `services/twitter/keys.php` and enter the information requested:

```
define('TWITTER_ACCESS_TOKEN', '');
define('TWITTER_ACCESS_SECRET', '');
define('TWITTER_CONSUMER_KEY', '');
define('TWITTER_CONSUMER_SECRET', '');
```

Now you need to make sure you've set your Twitter username inside the `TUMULT_SOCIALDRINKS` constant. It should read something like:

```
const TUMULT_SOCIALDRINKS = [
    'twitter' => 'septor',
];
```

## Additional Configuation

You can customize the Twitter service even farther by creating a `twitter.php` file and placing it inside the `config` directory. If you go this route you currently need to define **all** of the below constants otherwise the unconfigured bits will return blank. Here's an example `twitter.php` file using the fallback defaults:

```
<?php
/*
 * Tumult; get more information at:  http://tumultget.xyz/
 * For contributions, copyrights, and more view the `docs` folder.
 */

define('TWITTER_TWEETS', 1); // number of statuses to display
define('TWITTER_REPLIES', true); // display tweets that are replies to others
define('TWITTER_RETWEETS', false); // display tweets you have retweeted
define('TWITTER_CACHE', 60); // minutes to hold onto the cache file
define('TWITTER_DATEFORMAT', 'F js Y - g:i A'); // refer to the PHP date() function for parameters
```