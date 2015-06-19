WP Currencies comes with the following functions to access currency data and exchange rates:

#####`get_exchange_rates( $currency_code = 'USD' )`

Will return an associative array with currency codes for keys and updated exchange rates for values (floats). By default the USD (US Dollar) will be used as base currency to return rates, but you can pass another ISO currency code (eg. 'EUR') as the function argument.

#####`convert_currency( $amount = 1, $from = 'USD', $in = 'EUR' )`

Converts a given amount from one currency into another and returns a float as result. You need to specify 3-letters currency ISO codes as arguments; default values convert 1 USD to EUR. Example: `convert_currency( '150', 'GBP', 'AUD' )` will return a number with the equivalent in AUD of 150 GBP. You can use integer or floats for `$amount` of course.

#####`get_exchange_rate( $currency1 = 'USD', $currency2 = 'EUR' )`

An alias of convert_currency() with fixed `$amount` of `1` to return the exchange rate between the given two currencies. Example: `get_exchange_rate( 'GBP', 'CAD' )` returns a `float` with the current exchange rate of GBP to CAD.

#####`get_currencies()`

Returns an associative array with currencies codes for keys and their respective currency data for values. These are arrays. Currently this includes: `name`, `symbol`, `position` (of the currency symbol), `decimals`, `thousands_sep`, `decimals_sep`.

#####`get_currency( $currency_code = 'USD' )`

Given a currency code as function argument, will return currency data for the specified currency. Example: `get_currency( 'CHF' )` will return array data for the Swiss Franc.

#####`format_currency( $amount, $currency_code, $symbol )`

Formats a given `$amount` (`integer` or `float`) using the currency data for the currency specified by the `$currency_code` argument and returns the amount with the currency symbol as a string. For example: `format_currency( 1025.980, 'USD' )` will return `1,025.98 $`. Pass `$symbol` to false if you don't want the currency symbol to appear in the output, but just format the amount with separators and decimals.

* #####`currency_exists( $currency_code )`

You can use this helper function to check if a currency (as a 3-letter ISO code) is supported by WP Currencies.