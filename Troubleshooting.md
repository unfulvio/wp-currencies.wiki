The following is a small troubleshooting FAQ for common issues in WP Currencies. 

If you can't still solve your issue by reading this FAQ and the rest of the documentation, you can try opening a ticket describing your problem accurately and pasting any error message you may have encountered. 

**Make sure you have followed the instructions below before opening a ticket.**

#### I've installed WP Currencies but I don't see anything

WP Currencies doesn't offer much WYSIWYG bling aside from its configuration panel in the WordPress dashboard. It's a toolkit, check this wiki for the functions and extensions it provides.

#### My API key disappeared and WP Currencies didn't update my rates

If you have deactivated your plugin after having entered an API key previously, keep in mind that as a safety feature WP Currencies deletes the saved API key and you'll have to set it again in the plugin's settings page. 

#### I've entered my openexchangerates.org API key but currencies aren't updating

If the key is valid, you could check if `wp cron` is working properly in your installation. Some hosts may put some limitations on `wp cron` jobs or you could have a plugin conflict. 

1. First thing to do, **disable all plugins**, except WP Currencies. 

2. Go to WP Currencies settings page hit `Save changes` button or try setting a different update interval.

3. If WP Currencies still seems not to be updating the rates, while still keeping all other plugins disabled, install [Crontrol](https://wordpress.org/plugins/wp-crontrol/) plugin. Using Crontrol, check if you have a scheduled task called `wp_currencies_update`. You may also try running this scheduled task manually from Crontrol dashboard. 

3. If no scheduled task with this name is found or if it's found but does not seem to do anything and you have no other plugins active, there is a chance your WordPress installation or your host has some problem with `WP Cron`.

4. You can check if [`wp cron` is disabled by WordPress](https://codex.wordpress.org/Editing_wp-config.php#Disable_Cron_and_Cron_Timeout). If in your `wp-config.php` file you see this line:

    `define( 'DISABLE_WP_CRON', true );`

You should change `true` to `false` or remove the line altogether.

5. If you see instead a line like this:

   `define( 'WP_CRON_LOCK_TIMEOUT', 60 );`

Perhaps you can extend the timeout (in seconds) or delete the line. (In the example above is set to 60 but on a healthy host it shouldn't take so much for WP Currencies to do its job).

6. If neither of these cases apply, you could also try using the [alternative `cron` setting](https://codex.wordpress.org/Editing_wp-config.php#Alternative_Cron) by adding to your `wp-config.php` this line:

    `define( 'ALTERNATE_WP_CRON', true );`

7. As a last tentative, try to deactivate, delete, reinstall and reactivate the plugin (**remember you'll have to re-enter your API key as well**). 