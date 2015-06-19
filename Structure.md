Once installed and when activated WP Currencies will create a database table in the WordPress database called `currencies` (or more likely `wp_currencies`, according to your own WordPress installation default database prefix). 

The schema of WP Currencies has four columns:

* `currency_code`: an ISO 4217 code (eg. USD, GBP, EUR...)
* `currency_rate`: the exchange rate assuming the US Dollar as base currency
* `currency_data`: currency meta in json format
* `timestamp`: marking the time when the last update occurred 

Even if the base currency is in US Dollars (which is what openexchangerates.org API ships with by default anyway), you can perform any calculation for any currency with this set of data.