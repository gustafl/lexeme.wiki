Each user's lexicon is stored separately. Each word (inflection) gets its own document in the database.

## Lexeme

```bson
{
    "_id": ObjectId("..."),
    "userId": ObjectId("..."),
    "spelling": "avant",
    "pronounciation": "avɑ̃",
    "lexicalCategory": 3,
    "language": "fr"
}
```

## Inflection

```bson
{
    "_id": ObjectId("..."),
    "userId": ObjectId("..."),
    "lexemeId": ObjectId("..."),
    "spelling": "avant",
    "pronounciation": "avɑ̃"
}
```

## Translation

It would be elegant to skip the translation type and just use lexeme or inflection documents for translations too, but it's not realistic. Dictionaries doesn't always have a set of lexemes as a translation. Some translations are more elaborate, using multiple words.

```bson
{
    "_id": ObjectId("..."),
    "userId": ObjectId("..."),
    "lexemeId": ObjectId("..."),
    "translation": "före",
    "language": "sv"
}
```
