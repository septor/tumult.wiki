The Last.fm service allows you to display your last X tracks played, your total tracks played, and eventually much more on your Tumult install. In order to utilize the Last.fm service you need to [create an API account](https://www.last.fm/api) and gather a few things for authentication to work correctly.

Once you have your API Key, open `config/keys.php` and add the information requested:

```
define('LASTFM_APIKEY', '');
```

Now you need to make sure you've set your Last.fm username inside the `TUMULT_SOCIALDRINKS` constant. It should read something like:

```
const TUMULT_SOCIALDRINKS = [
    'lastfm' => 'septor',
];
```

## Additional Configuration

You can customize the Last.fm service even farther by creating a `lastfm.php` file and placing it inside the `config` directory. You can override one, some, or all of the defaults. Here's an example `lastfm.php` using the fallback defaults:

```
<?php
/*
 * Tumult; get more information at:  https://github.com/septor/tumult
 * For contributions, copyrights, and more view the `docs` folder.
 */

define('LASTFM_RECENTTRACKCOUNT', 5); // number of recent tracks to display
define('LASTFM_LOVEDTRACKCOUNT', 5); // number of loved tracks to display
```