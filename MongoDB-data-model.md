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

```bson
{
    "_id": ObjectId("..."),
    "userId": ObjectId("..."),
    "lexemeId": ObjectId("..."),
    "translation": "före",
    "language": "sv"
}
```

It would be elegant to skip the translation type and just use lexeme documents for translations too, but this would be too restrictive. Dictionary translations don't always consist of lists of lexemes. Translations often need to be more elaborate.