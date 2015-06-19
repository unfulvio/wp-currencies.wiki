WP Currencies comes with the following functions to access currency data and exchange rates:

get_exchange_rates( $currency_code = 'USD' )

Will return a PHP array with all the currency codes and their corresponding rate. By default USD (US Dollar) will be used to return rates, but you can pass another ISO currency code (eg. 'EUR') as the function argument.

get_exchange_rates_json( $currency_code = 'USD' )

This is a helper function that outputs a json object with each currency code and their corresponding rate to US dollar. This function's output will be the response to Ajax requests to 'get_exchange_rates'.

convert_currency( $amount = 1, $from = 'USD', $in = 'EUR' )

Converts a given amount from one currency into another and returns a float as result. You need to specify currency codes as arguments; will default from 1 USD to EUR. Example: convert_currency( '150', 'GBP', 'AUD' ) will return a number with the equivalent in AUD of 150 GBP. You can use floats too.

get_exchange_rate( $currency1 = 'USD', $currency2 = 'EUR' )

An alias of convert_currency() with fixed amount of 1 to return the exchange rate between these two currencies. Example: get_exchange_rate( 'GBP', 'CAD' ) returns a float with the current exchange rate of GBP to CAD.

get_currencies()

Returns a PHP array with currencies codes and currency data such as name in English and symbol. This function has no arguments.

get_currencies_json()

Outputs a json object with currencies codes and currency data such as currency name in English and corresponding symbol. This function's output will be the response to Ajax requests to 'get_currencies'.

get_currency( $currency_code = 'USD' )

Given a specified currency code, will return a PHP array with the currency name in English language, currency symbol as html entity or currency code, currency symbol position (before or after), number of decimals, decimals and thousands separators. Example: get_currency( 'CHF' ) will return array data for Swiss Franc.

format_currency( $amount, $currency_code, $symbol )

Formats a given amount (integer or float) using specified currency data and returns the number with the currency symbol. For example: format_currency( 1025.980, 'USD' ) will return 1,025.98 $. Pass $symbol to false if you don't want the currency symbol to appear in the output.

currency_exists( $currency_code )

You can use this helper function to check if a currency (as a 3-letter ISO code) exists in database and can be used in operations with the other functions.