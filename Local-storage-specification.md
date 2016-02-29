Lexeme is built as a web application with a number of offline features. For local data storage, the [Web Storage](https://www.w3.org/TR/2013/REC-webstorage-20130730/) standard is used, which allows for 2&nbsp;500&nbsp;000 double byte characters to be persisted on the user's harddisk. There are four kinds of records used by this application; one for configuration and one for each of the three core tables in the Lexeme database:

* Lexeme
* Inflection
* Translation

Records are stored in serialized JSON format, with heavily abbreviated property names for efficiency. The total record capacity (lexemes, inflections and translations combined) is estimated to at least 20&nbsp;000.

## Configuration

Configuration records are used to store data relating to application and user configuration. At present, there's only one example, the language configuration that is used for grammatical category buttons.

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
