WP Currencies comes with some [hooks](http://codex.wordpress.org/Plugin_API/Hooks) which you can use to alter some of the plugin's functions and behaviour (filters) or trigger your own events (actions).

### Filters

#####`wp_currencies_get_currencies` 
> Use this filter if you want to filter the currencies data (an associative array which you can pass as an argument).

#####`wp_currencies_get_rates`
> Use this filter if you want to filter the currencies exchange rates (an associative array which you can pass as an argument).

### Actions

#####`wp_currencies_activated`
> When WP Currencies is activated.

#####`wp_currencies_deactivated`
> When WP Currencies is deactivated.

#####`wp_currencies_loaded`
> When WP Currencies is loaded.

#####`wp_currencies_before_update`
> Just before firing an update. The action will also pass an argument with the current time when the action was fired as Unix timestamp.

#####`wp_currencies_updated`
> When WP Currencies has triggered a currency data and rates update (does not imply that the currencies update was successful). This action also passes three arguments: `$old_rates`, `$new_rates`, as well as the current time as Unix timestamp - which you can use in your function (for example to compare changes).

#####`wp_currencies_rescheduled_update`
> When settings options are changed and an update cron job is rescheduled. This hook also passes the current time when the rescheduling was triggered and the new interval set as arguments.