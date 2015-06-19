WP Currencies comes with the following functions to access currency data and exchange rates or do some simple rate conversion math:

#####`get_exchange_rates( $currency_code = 'USD' )`

> Will return an associative array with currency codes (3-letters ISO codes) for keys and updated exchange rates for values (`float` values). By default the USD (US Dollar) will be used as base currency to return rates, but you can pass another ISO currency code (eg. 'EUR') as the function argument.

#####`convert_currency( $amount = 1, $from = 'USD', $in = 'EUR' )`

> Converts a given amount from one currency into another and returns a `float` as result. You need to pass 3-letters currency ISO codes as arguments; default values convert 1 USD to EUR. Example: `convert_currency( '150', 'GBP', 'AUD' )` will return a number with the equivalent in AUD of 150 GBP. You can use `integer` or `float` values for the `$amount argument`.

#####`get_exchange_rate( $currency1 = 'USD', $currency2 = 'EUR' )`

> An alias of `convert_currency()`, with fixed a `$amount` of `1` to return the base exchange rate between the given two currencies. For Example `get_exchange_rate( 'GBP', 'CAD' )` returns a `float` with the current exchange rate of GBP to CAD.

#####`get_currencies()`

>Returns an associative array with currencies codes for keys and their respective currency data for values. Values are associative arrays themselves. Currently, the currency information returned in the values array include: `name`, `symbol`, `position` (of the currency symbol relative to amount or price), `decimals`, `thousands_sep`, `decimals_sep`.

#####`get_currency( $currency_code = 'USD' )`

> Given a currency ISO code as the function argument, will return currency data for the specified currency. 
For example `get_currency( 'CHF' )` will return array data for the Swiss Franc.

#####`format_currency( $amount, $currency_code, $symbol )`

>Formats a given `$amount` (`integer` or `float`) using the currency data for the currency specified by the `$currency_code` argument and returns the amount with the currency symbol as a string. For example `format_currency( 1025.982, 'USD' )` will return `(string) $1,025.98`. Pass `$symbol` to `false` if you don't want the currency symbol to appear in the output, but just format the amount with separators and decimals.

#####`currency_exists( $currency_code )`

>You can use this helper function to check if a currency (as a 3-letter ISO code) is supported by WP Currencies. Returns `bool`.