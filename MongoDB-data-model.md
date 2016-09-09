Each user's lexicon is stored separately. Each word (inflection) gets its own document in the database.

# Collection: UserData

## Document type: Lexeme

```bson
{
    "_id": ObjectId("..."),
    "userId": ObjectId("..."),
    "language": "fr",
    "lexicalCategory": ObjectId("..."),
    "grammaticalCategory": ObjectId("..."),
    "spelling": "avant",
    "pronounciation": "avɑ̃"
}
```

## Document type: Inflection

```bson
{
    "_id": ObjectId("..."),
    "userId": ObjectId("..."),
    "lexemeId": ObjectId("..."),
    "grammaticalCategory": ObjectId("..."),
    "spelling": "avant",
    "pronounciation": "avɑ̃"
}
```

## Document type: Translation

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

# Collection: MetaData

## Document type: Language

```bson
{
    "_id": ObjectId("..."),
    "code": "sv",
    "name": "Swedish"
}
```

## Document type: LexicalCategory

```bson
{
    "_id": ObjectId("..."),
    "name": "Adjective"
}
```

## Document type: GrammaticalCategory

```bson
{
    "_id": ObjectId("..."),
    "lexicalCategoryId": ObjectId("..."),
    "name": "Adjective"
}
```
