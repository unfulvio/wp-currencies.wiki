If you use [WP API](http://wp-api.org/), WP Currencies will automatically register the following routes:

* `/currencies/` will respond with currencies data (currency code, currency name, symbol, separators, etc).

* `/currencies/rates/` will respond with currency exchange rates for US Dollar in each currency.

* `/currencies/rates?currency={currency_code}` will respond with currency exchange rates with given base currency code. For example: `[...]/currencies/rates?currency=EUR` will give exchange rates for the Euro.

##### Disable the API

If you don't wish to use this feature, you can deactivate it by returning `false` to  `wp_currencies_enable_api_support`. For example:

    add_filter( 'wp_currencies_enable_api_support', '__return_false' );
