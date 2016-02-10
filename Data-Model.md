![Lexeme data model](http://gustaf.us/dev/lexeme/lexeme_data_model.png)

# 1. Database

Word data is stored in an SQL database with 8 tables:

* `GrammaticalCategory`
* `Grammeme`
* `Inflection`
* `Inflection-GrammaticalCategory`
* `Language`
* `Lexeme`
* `Lexeme-GrammaticalCategory`
* `LexicalCategory`

The RDBMS is **MySQL**. The collation is **utf8mb4**.

## 1.1 Overview

Words are stored in lexical (dictionary) form and inflection forms. The lexical form is stored in the `Lexeme` table, and inflections are stored in the `Inflection` table. Each lexeme is stored with its spelling, pronounciation (using phonetics), language and lexical category (also known as _parts of speech_). Inflections are also stored with their spelling and pronounciation, plus a reference to the lexeme they based on.

Both lexemes and inflections may have grammatical categories (e.g. case, tense, number, or person), most of which have multiple values. The categories are stored in the `GrammaticalCategory` table, and their values are stored in the `Grammeme` table.

# 2. Tables



## GrammaticalCategory