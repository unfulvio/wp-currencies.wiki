WP Currencies comes with some [hooks](http://codex.wordpress.org/Plugin_API/Hooks) which you can use to alter some of the plugin's functions.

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

#####`wp_currencies_update`
> When WP Currencies has triggered a currency data and rates update (does not imply that the currencies update was successful).