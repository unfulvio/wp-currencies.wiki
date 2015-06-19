The following is a small troubleshooting FAQ for common issues in WP Currencies. If you can't solve your issue by reading this FAQ and the rest of the documentation, you can try opening a ticket describing your problem accurately and pasting any error message you may have encountered.

##### I've installed WP Currencies but I don't see anything

WP Currencies doesn't offer much WYSIWYG bling aside from its configuration panel in the WordPress dashboard. It's a toolkit, check this wiki for the functions and extensions it provides.

##### My API key disappeared and WP Currencies didn't update my rates

If you have deactivated your plugin after having entered an API key previously, keep in mind that as a safety feature WP Currencies deletes the saved API key and you'll have to set it again in the plugin's settings page. 

##### I've entered my openexchangerates.org API key but currencies aren't updating

If the key is valid, you could check if [`cron`](https://en.wikipedia.org/wiki/Cron) is working properly in your installation. Some host may put some limitations on `cron` jobs. 

First, you can check if [`cron` is disabled by WordPress](https://codex.wordpress.org/Editing_wp-config.php#Disable_Cron_and_Cron_Timeout). If in your `wp-config.php` file you see this line:

     define( 'DISABLE_WP_CRON', true );

You should change `true` to `false` or remove the line altogether.

If you see instead a line like this:

    define( 'WP_CRON_LOCK_TIMEOUT', 60 );

Perhaps you can extend the timeout (in seconds) or delete the line. (In the example above is set to 60 but on a healthy host it shouldn't take so much for WP Currencies to do its job).

If neither of these cases apply, you could also try using the [alternative `cron` setting](https://codex.wordpress.org/Editing_wp-config.php#Alternative_Cron) by adding to your `wp-config.php` this line:

    define( 'ALTERNATE_WP_CRON', true );

Try to deactivate and reactivate the plugin (**remember to re-enter your API key as well** when deactivating and reactivating the plugin). You can check if a `cron` task was scheduled by using a third party plugin, for example [Crontrol](https://wordpress.org/plugins/wp-crontrol/) or others.