<!-- !numberedheadings -->

# 1\. Database

The purpose of this database is to store lexemes and their inflections in multiple languages. Each lexeme or inflection relates to a number of grammatical properties. Apart from storing words and their grammatical properties, the database also keeps track of which properties are relevant for each language.

![Lexeme database](http://gustaf.us/dev/lexeme/lexeme_data_model.png)

Data is organized in 11 tables.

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

These tables may be grouped into three categories:

![Lexeme database table groups](http://gustaf.us/dev/lexeme/lexeme_data_model_groups.png)

Next image is a simplified view showing table relations without the fields:

![Lexeme database table relation](http://gustaf.us/dev/lexeme/lexeme_data_model_relations.png)

## 1.1\. Software

The application under development currently uses **MySQL 5.7.11**.

## 1.2\. Collation

The collation is `utf8mb4`. Note that the `utf8` collation in MySQL does [not](https://dev.mysql.com/doc/refman/5.5/en/charset-unicode-utf8mb4.html) support the full range of Unicode (in particular, characters outside the basic multilingual plane are lost). Since this is a multi-language application, having full Unicode support is critical.

```SQL
CREATE DATABASE `lexeme` DEFAULT CHARACTER SET utf8mb4 DEFAULT COLLATE utf8mb4_unicode_ci;

USE `lexeme`;
```

# 2\. Tables

The following abbriviations are used below:

* NN = not null
* UN = unsigned
* AI = auto-increment
* PK = primary-key
* UQ = unique

## 2.1\. grammatical_category

### 2.1.1\. Fields

| Name             | Type        | NN | UN | AI | PK | UK |
|------------------|-------------|:--:|:--:|:--:|:--:|:--:|
| id               | tinyint(3)  | X  | X  | X  | X  |    |
| name             | varchar(50) | X  |    |    |    |    |
| lexical_category | tinyint(3)  | X  | X  |    |    |    |

### 2.1.2\. SQL

```SQL
CREATE TABLE `grammatical_category` (
  `id` tinyint(3) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  `lexical_category` tinyint(3) unsigned NOT NULL,
  PRIMARY KEY (`id`),
  KEY `lexical_category_fk_idx` (`lexical_category`),
  CONSTRAINT `grammatical_category_lexical_category_fk` FOREIGN KEY (`lexical_category`) REFERENCES `lexical_category` (`id`)
);
```

### 2.1.3\. Description

Grammatical categories come in at least three variations:

1. Named enumerations, like the grammatical category _number_, with the grammemes _singular_ and _plural_.
2. Unnamed enumerations, like the grammatical category for _proper_ and _common nouns_. Here, _proper_ and _common_ are grammemes of an unnamed category.
3. Named properties, like _mass noun_ (e.g. grass or hair). These are booleans rather than enumerations.

In the first case (which is the most common) the name of the grammatical category is stored in the `name` field, and the grammemes are stored in the `grammeme` table (which has a reference to this table). In the second case, the `name` field is left blank, but the grammemes are stored with the same ID reference to this table. In the third case, the `name` field is  used while the `grammeme` table is not.

Of course, different languages have different sets of grammatical categories and grammemes. These two tables are language-agnostic. In theory, there is a fixed set of grammatical categories to put in this table. In practice, the set will vary depending on which linguist you ask.

## 2.2\. grammeme

### 2.2.1\. Fields

| Name                 | Type        | NN | UN | AI | PK |
|----------------------|-------------|:--:|:--:|:--:|:--:|:--:|
| id                   | tinyint(3)  | X  | X  | X  | X  |    |
| grammatical_category | tinyint(3)  | X  | X  |    |    |    |
| name                 | varchar(50) | X  |    |    |    |    |

### 2.2.2\. SQL

```SQL
CREATE TABLE `grammeme` (
  `id` tinyint(3) unsigned NOT NULL AUTO_INCREMENT,
  `grammatical_category` tinyint(3) unsigned NOT NULL,
  `name` varchar(50) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `grammatical_category_fk_idx` (`grammatical_category`),
  CONSTRAINT `grammeme_grammatical_category_fk` FOREIGN KEY (`grammatical_category`) REFERENCES `grammatical_category` (`id`)
);
```

### 2.2.3\. Description

Grammemes are the values of grammatical categories. Most often, there will be an enumeration of values for each grammatical category. Grammemes belonging to the same grammatical category are grouped using the `grammatical_category` field (which is a reference to `grammatical_category.id`). Some grammatical categories have no grammemes.

As with grammatical categories, there is a theoretical set of grammemes available for the world's languages, but it's unlikely that this table will contain them all.

## 2.3\. inflection

### 2.3.1\. Fields

| Name           | Type         | NN | UN | AI | PK |
|----------------|--------------|:--:|:--:|:--:|:--:|:--:|
| id             | int(10)      | X  | X  | X  | X  |    |
| lexeme         | int(10)      | X  | X  |    |    |    |
| spelling       | varchar(100) | X  |    |    |    |    |
| pronounciation | varchar(100) |    |    |    |    |    |

### 2.3.2\. SQL

```SQL
CREATE TABLE `inflection` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `lexeme` int(10) unsigned NOT NULL,
  `spelling` varchar(100) NOT NULL,
  `pronounciation` varchar(100),
  PRIMARY KEY (`id`),
  KEY `lexeme_fk_idx` (`lexeme`),
  CONSTRAINT `inflection_lexeme_fk` FOREIGN KEY (`lexeme`) REFERENCES `lexeme` (`id`)
);
```

### 2.3.3\. Description

Inflections are the variants of a word. The noun _houses_ is an inflection of the root word _house_. The verb _ran_ is an inflection of the root word _run_. In a sense, the root is just another variant of the word, but in this model roots are stored separately in the `lexeme` table. Each inflection refer back to its root using the `lexeme` field (which maps to lexeme.id`). Each inflection is stored with its spelling and pronounciation (using the [IPA](http://www.internationalphoneticalphabet.org/ipa-charts/ipa-symbols-chart-complete/)).

## 2.4\. inflection_grammatical_category

### 2.4.1\. Fields

| Name                 | Type         | NN | UN | AI | PK | UQ |
|----------------------|--------------|:--:|:--:|:--:|:--:|:--:|
| inflection           | int(10)      | X  | X  |    | X  |    |
| grammatical_category | tinyint(3)   | X  | X  |    | X  |    |

### 2.4.2\. SQL

```SQL
CREATE TABLE `inflection_grammatical_category` (
  `inflection` int(10) unsigned NOT NULL,
  `grammatical_category` tinyint(3) unsigned NOT NULL,
  PRIMARY KEY (`inflection`,`grammatical_category`),
  KEY `inflection_fk_idx` (`inflection`),
  KEY `grammatical_category_fk_idx` (`grammatical_category`),
  CONSTRAINT `inflection_grammatical_category_grammatical_category_fk` FOREIGN KEY (`grammatical_category`) REFERENCES `grammatical_category` (`id`),
  CONSTRAINT `inflection_grammatical_category_inflection_fk` FOREIGN KEY (`inflection`) REFERENCES `inflection` (`id`)
);
```

### 2.4.3\. Description

This is a mapping table describing the many-to-many relationship between inflections and grammatical categories. One inflection may have many grammatical categories and one grammatical category may be shared by many inflections.

## 2.5\. language

### 2.5.1\. Fields

| Name | Type        | NN | UN | AI | PK | UQ |
|------|-------------|:--:|:--:|:--:|:--:|:--:|
| id   | tinyint(3)  | X  | X  | X  | X  |    |
| name | varchar(50) | X  | X  |    | X  |    |
| code | varchar(5)  | X  | X  |    | X  | X  |

### 2.5.2\. SQL

```SQL
CREATE TABLE `language` (
  `id` tinyint(3) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  `code` varchar(5) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `code_idx` (`code`)
);
```

### 2.5.3\. Description

This table hosts the languages used for lexemes (and by extension inflections). Languages are stored in two forms: as title-cased names (e.g. "English"), and as two-letter [ISO 639-1](https://www.loc.gov/standards/iso639-2/php/code_list.php) codes (e.g. "en").

## 2.6\. language_grammatical_category

### 2.6.1\. Fields

| Name                 | Type         | NN | UN | AI | PK | UQ |
|----------------------|--------------|:--:|:--:|:--:|:--:|:--:|
| language             | tinyint(3)   | X  | X  |    | X  |    |
| grammatical_category | tinyint(3)   | X  | X  |    | X  |    |

### 2.6.2\. SQL

```SQL
CREATE TABLE `language_grammatical_category` (
  `language` tinyint(3) unsigned NOT NULL,
  `grammatical_category` tinyint(3) unsigned NOT NULL,
  PRIMARY KEY (`language`,`grammatical_category`),
  KEY `language_fk_idx` (`language`),
  KEY `grammatical_category_fk_idx` (`grammatical_category`),
  CONSTRAINT `language_grammatical_category_grammatical_category_fk` FOREIGN KEY (`grammatical_category`) REFERENCES `grammatical_category` (`id`),
  CONSTRAINT `language_grammatical_category_language_fk` FOREIGN KEY (`language`) REFERENCES `language` (`id`)
);
```

### 2.6.3\. Description

This mapping table keeps track of which grammatical categories are relevant to which languages.

## 2.7\. language_grammeme

### 2.7.1\. Fields

| Name     | Type         | NN | UN | AI | PK | UQ |
|----------|--------------|:--:|:--:|:--:|:--:|:--:|
| language | tinyint(3)   | X  | X  |    | X  |    |
| grammeme | tinyint(3)   | X  | X  |    | X  |    |

### 2.7.2\. SQL

```SQL
CREATE TABLE `language_grammeme` (
  `language` tinyint(3) unsigned NOT NULL,
  `grammeme` tinyint(3) unsigned NOT NULL,
  PRIMARY KEY (`language`,`grammeme`),
  KEY `language_fk_idx` (`language`),
  KEY `grammeme_fk_idx` (`grammeme`),
  CONSTRAINT `language_grammeme_grammeme_fk` FOREIGN KEY (`grammeme`) REFERENCES `grammeme` (`id`),
  CONSTRAINT `language_grammeme_language_fk` FOREIGN KEY (`language`) REFERENCES `language` (`id`)
);
```

### 2.7.3\. Description

This mapping table keeps track of which grammatical categories are relevant to which languages.
## 2.8\. lexeme

### 2.8.1\. Fields

| Name             | Type          | NN | UN | AI | PK | UQ |
|------------------|---------------|:--:|:--:|:--:|:--:|:--:|
| id               | int(10)       | X  | X  | X  | X  |    |
| language         | tinyint(3)    | X  | X  |    |    |    |
| lexical_category | tinyint(3)    | X  | X  |    |    |    |
| spelling         | varchar(100)  | X  |    |    |    |    |
| pronounciation   | varchar(100)  |    |    |    |    |    |

### 2.8.2\. SQL

```SQL
CREATE TABLE `lexeme` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `language` tinyint(3) unsigned NOT NULL,
  `lexical_category` tinyint(3) unsigned NOT NULL,
  `spelling` varchar(100) NOT NULL,
  `pronounciation` varchar(100),
  PRIMARY KEY (`id`),
  KEY `language_fk_idx` (`language`),
  KEY `lexical_category_fk_idx` (`lexical_category`),
  CONSTRAINT `lexeme_language_fk` FOREIGN KEY (`language`) REFERENCES `language` (`id`),
  CONSTRAINT `lexeme_lexical_category_fk` FOREIGN KEY (`lexical_category`) REFERENCES `lexical_category` (`id`)
);
```

### 2.8.3\. Description

The lexeme table is the most central, due to its number of relations. Words are stored like in a dictionary, in their root form. Each word is stored with its language, lexical category, spelling and pronounciation (using the [IPA](http://www.internationalphoneticalphabet.org/ipa-charts/ipa-symbols-chart-complete/)). Alternative spellings of the root are considered inflections and stored in the `inflection` table.

## 2.9\. lexeme_grammatical_category

### 2.9.1\. Fields

| Name                 | Type         | NN | UN | AI | PK | UQ |
|----------------------|--------------|:--:|:--:|:--:|:--:|:--:|
| lexeme               | int(10)      | X  | X  |    | X  |    |
| grammatical_category | tinyint(3)   | X  | X  |    | X  |    |

### 2.9.2\. SQL

```SQL
CREATE TABLE `lexeme_grammatical_category` (
  `lexeme` int(10) unsigned NOT NULL,
  `grammatical_category` tinyint(3) unsigned NOT NULL,
  PRIMARY KEY (`lexeme`,`grammatical_category`),
  KEY `lexeme_fk_idx` (`lexeme`),
  KEY `grammatical_category_fk_idx` (`grammatical_category`),
  CONSTRAINT `lexeme_grammatical_category_grammatical_category_fk` FOREIGN KEY (`grammatical_category`) REFERENCES `grammatical_category` (`id`),
  CONSTRAINT `lexeme_grammatical_category_lexeme_fk` FOREIGN KEY (`lexeme`) REFERENCES `lexeme` (`id`)
);
```

### 2.9.3\. Description

This is a mapping table describing the many-to-many relationship between lexemes and grammatical categories. Contrary to some lingustic models, this model argues that lexemes themselves (not only their inflections) have grammatical categories. For instance, the grammatical category _gender_ is not a property of the inflection, but of the lexeme. One lexeme may have many grammatical categories and one grammatical category may be shared by many lexemes.

## 2.10\. lexical_category

### 2.10.1\. Fields

| Name | Type        | NN | UN | AI | PK | UQ |
|------|-------------|:--:|:--:|:--:|:--:|:--:|
| id   | tinyint(3)  | X  | X  | X  | X  |    |
| name | varchar(50) | X  |    |    |    |    |

### 2.10.2\. SQL

```SQL
CREATE TABLE `lexical_category` (
  `id` tinyint(3) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(50) NOT NULL,
  PRIMARY KEY (`id`)
);
```

### 2.10.3\. Description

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

### 2.11.1\. Fields

| Name        | Type         | NN | UN | AI | PK | UQ |
|-------------|--------------|:--:|:--:|:--:|:--:|:--:|
| id          | tinyint(3)   | X  | X  | X  | X  |    |
| lexeme      | int(10)      | X  | X  |    |    | X  |
| language    | tinyint(3)   | X  | X  |    |    | X  |
| translation | varchar(100) | X  |    |    |    | X  |

### 2.11.2\. SQL

```SQL
CREATE TABLE `translation` (
  `id` tinyint(3) unsigned NOT NULL,
  `lexeme` int(10) unsigned NOT NULL,
  `language` tinyint(3) unsigned NOT NULL,
  `translation` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `lexeme_language_translation_idx` (`lexeme`,`language`,`translation`),
  KEY `lexeme_fk_idx` (`lexeme`),
  KEY `language_fk_idx` (`language`),
  CONSTRAINT `translation_language_fk` FOREIGN KEY (`language`) REFERENCES `language` (`id`),
  CONSTRAINT `translation_lexeme_fk` FOREIGN KEY (`lexeme`) REFERENCES `lexeme` (`id`)
);
```

### 2.11.3\. Description

Each lexeme may have multiple translations in one or more languages. Synonym translations in one language are stored in separate records.