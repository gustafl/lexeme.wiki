Lexeme is built as a web application with a number of offline features. For local data storage, the **Web Storage** standard will be used, in the **Local Storage** flavor. This allows for 2&nbsp;500&nbsp;000 double byte characters to be persisted on the user's harddisk. There will be three kinds of records within this application; one for each core table in the database:

* Lexeme
* Inflection
* Translation

Records are stored in serialized JSON format, with heavily abbreviated property names for efficiency. The total capacity, including all for lexemes, inflections and translations is roughly 25&nbsp;000, which should be more than enough for even the most diligent user.

## Lexeme

Lexeme records will contain the following kinds of data (parentheses marks the data source):

* Lexical category ID (DOM)
* Language code (DOM)
* Spelling (user)
* Pronounciation (user)
* Grammatical category ID (DOM)
* Grammeme ID (DOM)

Here's an example of a lexeme record:

```json
{
    "lcid": "3",
    "la": "fr",
    "sp": "avant",
    "pr": "avɑ̃",
    "gc": [
        {
            "gcid": "1",
            "grid": "2"
        }
    ]
}
```

Uglified, this would be a string of less than 100 double bytes, for a lexeme with one grammatical category (which is most common).

```json
{"lcid":"3","la":"fr","sp":"avant","pr":"avɑ̃","gc":[{"gcid":"1","grid":"1"}]}
```

## Inflection

Inflection records will contain the following data:

* Lexeme spelling (user)
* Spelling (user)
* Pronounciation (user)
* Grammatical category ID (DOM)
* Grammeme ID (DOM)

Here's an example inflection:

```json
{
    "ls": "avant",
    "sp": "avant",
    "pr": "avɑ̃",
    "gc": [
        {
            "gcid": "1",
            "grid": "2"
        },
        {
            "gcid": "6",
            "grid": "7"
        }
    ]
}
```

The length of inflections will vary more (since their number of grammatical categories vary more). Few inflections will be more than 150 double bytes.

```json
{"ls":"avant","sp":"avant","pr":"avɑ̃","gc":[{"gcid":"1","grid":"2"},{"gcid":"6","grid":"7"}]}
```

## Translation

Translation records will contain the following data:

* Lexeme spelling (user)
* Language (DOM)
* Translation (user)
* Translation comment (user)

Here's an example translation:

```json
{
    "ls": "avant",
    "la": "en",
    "tr": "before",
    "td": "The antonym is après."
}
```

The uglified translation will hardly ever be longer than 100 double bytes.

```json
{"ls":"avant","la":"en","tr":"before","td":"The antonym is après."}
```
