## No search query (default results)

If no search query is present, the timezones in your territory are returned using your [current locale](#what-language-is-being-used) to get them.

## Basic search

If a search query is present, timezones are searched and returned in the following order:
* First, if there is a zone with the exact code name that you inserted (eg. "Europe/Madrid"), it is added.
* Then, if there is a country with the code of your query (eg. "es"), all the timezones of the country are added.
* Next, an [inexact search](#definition-of-inexact-search-as-used-in-clock-bot) is performed in the following fields:
  * The zone code name (eg. "Europe/Madrid").
  * The translated-to-your-locale zone location and names (eg. "España (Madrid)", "Hora de Europa Central", "CEST")

## Advanced search

These searches might be slower but provide some additional fields to perform a search on.

### Time search

If the word `-time` is the first of the query, it is removed and the remaining query is used to perform an _inexact search_ on the current time on all timezones (eg. "10:23:19") in your locale default format.

### GMT Offset search

If the word `-offset` is the first of the query, it is removed and the remaining query is used to perform an _inexact search_ in the GMT offset of a timezone (eg. "GMT +01:00", "+01").

### tzname search

If the word `-tzname` is the first of the query, it is removed and the remaining query is used to perform an _inexact search_ on the tzname of the timezones (eg. "CEST", "PDT").


***

### What language is being used?

Searches on translatable fields will be performed on the translated version for your locale.
Also, results will be translated to your locale.

Your locale is obtained from Telegram, which sends it to us with each request in the form of a locale code (eg. "es-ES").
Telegram usually obtains that locale code from your Operating System language (eg. Android, iOS, Ubuntu, Windows) or Telegram Client language.
If no locale code is sent for you, we use english (ie. "en-US") as default.

So, the bot will be working in the language of your Operating System or Telegram Client.
To change that, you should change that language so that Telegram sends us another locale code.

Please, note that others will see your posted results from this bot on the language they were presented to you.
So if you have your Operating System language set to a different language than you speak with others in Telegram, that might annoy your (or them).
Please, [create a issue](https://github.com/alvarogzp/clock-bot/issues/new) if you need to control the language in which the results are sent.

### Definition of inexact search as used in clock-bot

* If the query matches exactly the field, it is added
* If the query starts with the field, it is added with a lower priority
* If the query is contained in the field, or every individual word in the query are contained in the field, it is added with a even lower priority.

Then, the result from all inexact searches performed are returned sorted by priority, and by the order they were added for results with the same priority.
Finally, duplicates are removed.