#### Database

Once installed and when activated WP Currencies will create a database table in the WordPress database called `currencies` (or more likely `wp_currencies`, according to your own WordPress installation default database prefix). 

The schema of WP Currencies has four columns:

* `currency_code`: an [ISO 4217](https://en.wikipedia.org/wiki/ISO_4217) 3-letters code (eg. USD, GBP, EUR...)
* `currency_rate`: the exchange rate assuming the US Dollar as base currency
* `currency_data`: currency meta in json format
* `timestamp`: marking the time when the last update occurred 

Even if the base currency is in US Dollars (which is what openexchangerates.org API ships with by default anyway), you can perform any calculation for any currency with this set of data.

#### Currency meta

The currency meta data consists of an array non numerical information on a currency; currently this includes keys such as currency `name`, `symbol`, indication if the symbol is placed before or after the amount (`position`), how many `decimals` in the format, thousand (`thousands_sep`) and decimals (`decimals_sep`) separators. This information could be useful when formatting a price using a currency or another.

#### Cron job

Once you have entered a valid API key in WP Currencies settings, the plugin will pull the json data from Open Exchange Rates into the `currencies` table.

At the same time, upon plugin activation or if you change the update frequency setting, WP Currencies will schedule a wp cron job to periodically update the currency rates and information. You can set anything from 1 one update per hour to 1 update per month. 

##### Automatic currency rates updates

Mind that the free subscription to Open Exchange Rates is limited to 1000 monthly API calls (but even with 1 a day you should not hit the limit unless you are using the API key elsewhere). Probably you won't need very frequent updates and you can leave the setting to weekly or bi-weekly. WP Currencies doesn't put a significant load on WordPress or on its database, but it's unlikely you will need very precise rates (in most cases you'll do fine with a safe rounding). 

Do not use WP Currencies for mission critical purposes where you need to have a high degree of precision and accuracy for the latest exchange rates. Not even Open Exchange Rates will encourage that.