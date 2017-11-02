This page describes how [@WorldTimesBot](https://t.me/WorldTimesBot) handles the searches it receives.

## No search query (default results)

If you call the bot in inline mode without adding any search query, your country timezones are returned using your [current locale](#what-language-is-being-used) to get them.

## Basic search

If a search query is present, timezones are searched and returned in the following order:
* First, if there is a zone with the exact code name that you inserted (eg. "Europe/Madrid"), it is added to the results.
* Then, if there is a country with the code of your query (eg. "es", "us", "de"), all the timezones of the country are added.
* Next, an [inexact search](#definition-of-inexact-search-as-used-by-worldtimesbot) is performed in the following fields:
  * The zone code name (eg. "Europe/Madrid").
  * The translated-to-your-locale zone location and names (eg. "España (Madrid)", "Hora de Europa Central", "CEST")

## Advanced search

These searches are slower (they take more time to return results, so please be patient) but provide some additional fields to perform a search on.

### Time search

If the word `-time` is the first of the query, it is removed and the remaining query is used to perform an _inexact search_ on the current time on all timezones (eg. "10:23:19") in your locale default format.

### GMT Offset search

If the word `-gmt` is the first of the query, it is removed and the remaining query is used to perform an _inexact search_ in the GMT offset of a timezone (eg. "GMT +01:00", "+01").

### tzname search

If the word `-tzname` is the first of the query, it is removed and the remaining query is used to perform an _inexact search_ on the tzname of the timezones (eg. "CEST", "PDT").


***

## Notes

### What language is being used?

Searches on translatable fields will be performed on the translated version for your locale.
Also, results will be translated to your locale.

Your locale is obtained from Telegram, which sends it to us with each request in the form of a locale code (eg. "es-ES", "en-US").
Telegram usually obtains that locale code from your Operating System language (eg. Android, iOS, Ubuntu, Windows) or Telegram Client language.
If no locale code is sent with your queries, we use English (ie. "en-US") as default.

That means that the bot will be working in the language of your Operating System or Telegram Client.
To change that, you should change that language so that Telegram sends us another locale code.

Note that others will see the results you send using this bot on the language they were presented to you.
So, if you have your Operating System language set to a different language than the language you usually chat in Telegram, that might annoy you (or them).
Please, [create an issue](https://github.com/alvarogzp/clock-bot/issues/new) if you need to control the language in which the results are sent.

### Definition of inexact search as used by WorldTimesBot

An inexact search on a field will match if _any_ of the following conditions is true:
* the query matches exactly the field (highest priority)
* the query starts with the field
* the query is contained in the field _or_ every individual word in the query is contained in the field (lowest priority)

The result from all inexact searches performed for a query are returned sorted by the priority described above, and in the order they were added for results with the same priority.
Finally, duplicates are removed.