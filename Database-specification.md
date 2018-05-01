<!-- !numberedheadings -->

# 1\. Database

The database store each user's lexemes, inflections and translations. Each lexeme or inflection relates to a number of grammatical properties. Apart from storing words and their grammatical properties, the database also keeps track of which properties are relevant for each language.

![Lexeme database](http://gustaf.us/dev/lexeme/lexeme_db.png)

Data is organized in 13 tables.

* `grammatical_category`
* `grammeme`
* `inflection`
* `inflection_grammatical_category`
* `language`
* `language_grammatical_category`
* `language_grammeme`
* `lexeme`
* `lexeme_grammatical_category`
* `lexical_category`
* `translation`
* `user`
* `user_log`

These tables may be grouped into four categories:

* Core tables
    * `lexeme`
    * `inflection`
    * `translation`
* Metadata tables
    * `language`
    * `lexical_category`
    * `grammatical_category`
    * `grammeme`
* Mapping tables
    * `lexeme_grammatical_category`
    * `inflection_grammatical_category`
    * `language_grammatical_category`
    * `language_grammeme`
* User tables
    * `user`
    * `user_log`

## 1.1\. Software

The application under development currently uses **Microsoft SQL Server 2017**.

# 2\. Tables

## 2.1\. grammatical_category

Both lexemes and inflections may have grammatical categories, such as gender or number. This table stores the categories themselves, while the `grammeme` table stores their possible values. Grammatical categories come in at least three variations:

1. Named enumerations, like the grammatical category _number_, with the grammemes _singular_ and _plural_.
2. Unnamed enumerations, like the grammatical category for _proper_ and _common nouns_. Here, _proper_ and _common_ are grammemes of an unnamed category.
3. Named properties, like _mass noun_ (e.g. grass or hair). These are booleans rather than enumerations.

In the first case (which is the most common) the name of the grammatical category is stored in the `name` field, and the grammemes are stored in the `grammeme` table (which has a reference to this table). In the second case, the `name` field is `NULL`, but the grammemes are stored with the same ID reference to this table. In the third case, the `name` field is used while the `grammeme` table is not.

Different languages have different sets of grammatical categories, and therefore, this table also links to the `language` table, via a mapping table.

The `subgroup` column is used to distinguish between grammatical categories relating to lexemes and those relating to inflections. The complete list of values for this column are:

Value | Definition
---|:--
0 | Undefined
1 | Categories that describe the lexeme only
2 | Categories that describe the inflection only
3 | Categories that describe both

## 2.2\. grammeme

Grammemes are the values of grammatical categories. Most often, there will be an enumeration of values for each grammatical category. Grammemes belonging to the same grammatical category are grouped using the `grammatical_category` field (which is a reference to `grammatical_category.id`). Some grammatical categories have no grammemes.

## 2.3\. inflection

Inflections are the variants of a word. The noun _houses_ is an inflection of the root word _house_. The verb _ran_ is an inflection of the root word _run_. In a sense, the root is just another variant of the word, but in this model roots are stored separately in the `lexeme` table. Each inflection refer back to its root using the `lexeme` field (which maps to lexeme.id`). Each inflection is stored with its spelling and pronounciation (using the [IPA](http://www.internationalphoneticalphabet.org/ipa-charts/ipa-symbols-chart-complete/)).

## 2.4\. inflection_grammatical_category

This is a mapping table describing the many-to-many relationship between inflections and grammatical categories. One inflection may have many grammatical categories and one grammatical category may be shared by many inflections.

## 2.5\. language

This table hosts the languages used for lexemes (and by extension inflections). Languages are stored in two forms: as title-cased names (e.g. "English"), and as two-letter [ISO 639-1](https://www.loc.gov/standards/iso639-2/php/code_list.php) codes (e.g. "en").

## 2.6\. language_grammatical_category

This mapping table keeps track of which grammatical categories are relevant to which languages.

## 2.7\. language_grammeme

This mapping table keeps track of which grammatical categories are relevant to which languages.

## 2.8\. lexeme

The lexeme table is the most central, due to its number of relations. Words are stored like in a dictionary, in their root form. Each word is stored with its language, lexical category, spelling and pronounciation (using the [IPA](http://www.internationalphoneticalphabet.org/ipa-charts/ipa-symbols-chart-complete/)). Alternative spellings of the root are considered inflections and stored in the `inflection` table.

## 2.9\. lexeme_grammatical_category

This is a mapping table describing the many-to-many relationship between lexemes and grammatical categories. Contrary to some lingustic models, this model argues that lexemes themselves (not only their inflections) have grammatical categories. For instance, the grammatical category _gender_ is not a property of the inflection, but of the lexeme. One lexeme may have many grammatical categories and one grammatical category may be shared by many lexemes.

## 2.10\. lexical_category

Lexical categories (also known as _parts of speech_) is the basic classification of words into nouns, verbs, adjectives, etc. The set of lexical categories is assumed to be the same for every language.

* nouns
* pronouns
* adjectives
* determiners
* verbs
* adverbs
* prepositions
* conjunctions
* interjections

## 2.11\. translation

Each lexeme may have multiple translations in one or more languages. Synonym translations in one language are stored in separate records.