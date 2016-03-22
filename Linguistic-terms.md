![Alert](http://gustaf.us/images/small_icons/warning.png) **This document is a work in progress.**

This project started with a simple vision: to be able to copy any text into a program, translate it systematically, see words light up as they are translated, describe inflections grammatically, and get some help in remembering the words. From this basic set of features, some elements followed easily, while others have demanded more consideration. The demarcations, what to include and what to leave out, have shifted during the early stages of development.

Lexeme is built to be language-agnostic, which means there's a huge set of grammar rules, variations and exceptions that could potentially be candidates for implementation. It has been important to find some middle ground, and to focus on commonalities rather than specifics of individual languages.

## Areas of study

The following areas of study seem most relevant to the project:

* Phonology
* Morphology
* Syntax
* Semantics
* Lexicogaphy

This document aims to define the terms used within the project, and the reasoning behind them. I'll go through each of areas of study and decide which terms are useful and relevant to the project and which are not.

## Units of learning

To fully make sense of a text in a language new to you, you need more than just a dictionary. You need some grammar knowledge, to be able recognize different inflectional forms. You need to pick apart compounded words into their constituents. You need to recognize a large number of idiomatic expressions.

Each of these needs correspond roughly to what I have choosen to call **units of learning**. I have tried to keep the list as short as possible, but we obviously we need more than one. Currently, there are four units of learning under consideration, named after equivalent linguistic terms:

* lexeme - single words (no spaces or hyphens)
* inflection - inflections of lexemes (no spaces or hyphens)
* compound - compounded lexemes (may have one space space or hyphen)
* expression (may have spaces, hyphens, apostrophes, colons and possibly other characters)

Each unit of learning has a set of properties, roughly corresponding to what you see on the form. The **unit form** (spelling + pronouncoation) is common to all four, but apart from that they all differ. For lexemes, you can select lexical category and noun classes. For inflections, can make a reference to a lexeme, and set a number of grammatical properties (which . For compounds, you see spelling pronounciaion

For things to qualify on the list, there must be a reasonable expectation to be able to round-trip expressions (i.e., the expressions you register are highlighted next time you load the document). This makes shorter expressions more likely candidates than longer expressions (due to less need of co-occurence).

These units are related to each other

Grammatical properties

The term **grammatical property** is invented for Lexeme. It roughly corresponds to grammatical categories + noun classes. But it also allow values to be hierarcical, so that grammemes are in themselves enumerations in arbitrary levels. The linguistic terms are simply not good enough, and we needed a term to encompass all grammtical properties, whether they describe the lexeme or an inflection,

Units of learning should be designed to be decoupled or independent from each other, even when there are natural relations. For instance, assuming we accept compound as a unit of learning, the user must be able to register the compound _before_ registering its constituent lexemes. Likewise, the user should be able to save the compound even without the constituents. If so, the expression is simply registered as a compound with no relations to anything, as if it were a lexeme. The user may add one or both of the constituents at a later time.

Both compounds and inflections have a relation to lexemes. Even in the case of lexeme/inflection, we need to make sure the user can register the inflection before the lexeme, or at least both at the same time. 

It should be possible to convert between units of learning. For instance, you may have mistakenly registered something as a lexeme, before realizing it is a compound. Changing from lexeme to compound should be easy, ideally just a single click.




Let's start this discussion with a complete set of data types that may appear in the form:

* spelling (a string of letters)
* pronounciation (a string of IPA letters)
* alternative spellings (zero or more alternatives to the spelling)
* alternative pronounciations (zero or more alternatives to the pronounciation)
* meaning/sense (a uniquely identified sense of a lexeme)
* lexical category
* grammatical features related to the lexeme (e.g. gender)
* translations (zero or more translations in a set of pre-defined languages)
* inflections (zero or more inflections described by language-specific grammatical features)
* constituent lexemes for compounds
* idiomatic expressions


The **basic unit of learning** in Lexeme is the combination of lemma + inflections, or in the case of compounds, lemma + bases. It's useful to be very specific about what is included in the basic unit of learning, and what is not. Here's is a list of things that we _could_ include in the definition:



## Phonology

Lexeme is mainly a tool targeted at developing reading skills, rather than listening skills. But it would be incomplete if we didn't offer a way to indicate how words are pronounced. Therefore, we have a `pronounciation` field in the database for each word, where the user may fill in an phonetic transcription. This is optional, for obvious reasons. However, if the user fills in the phonetic form, the field may be used to distinguish homographs.

In the future, there may be some integration with speech synthesis, so that you can also hear the words.

## Morphology

Morphology appears to be the area of study most relevant to Lexeme.

### Word

It's tempting to use the term _word_ rather than the more precise term _lexeme_ for the basic unit of learning. But there are several problems with the word _word_. First, the lack of precision. What does it mean to say you have added a thousand words to your mental dictionary? The difference in terms of actual lexemes may be huge, depending on the type of language you learn (in agglutinative languages, your lexeme count would be lower than in analytic languages).

One of the core ideas behind Lexeme is that the basic unit of learning is the combination of lemma + inflections, or in the case of compounds, lemma + bases. So even if we use _word_, it has to be used strictly in the meaning of lexeme. And for the languages buffs, we'd still need to make clear that we actually mean lexeme when we say _word_.

Finally, we need a common term to mean "an instance of a lexeme, inflection or compound", and this seems to be a more appropriate use of the term _word_ in Lexeme. In any case, it seems unavoidable by now that Lexeme cannot be a fully intuitive experience &ndash; it will demand some linguistic knowledge. We'll have to educate those who need on how we use the terms.

### Token

Word tokens are relevant to the word counting (statistics) part of Lexeme, when counting the total number of words in a document.

### Word type

I came accross this term in (_Introducing Morphology_, 2010). The term is used to group instances of words with the same spelling. Identical pronounciation and meaning is probably implied. In Lexeme, words with identical spelling and pronounciation are grouped under the same lexeme (or same set of disambigious lexemes). Word types are relevant to the word counting (statistics) and auto-highlighting parts of Lexeme.

### Lexeme



This list assumes that there is only one unit of learning for everything, which is hardly practical. We would use the same GUI for registering simple words like "me" and registering whole expressions like "to hear something straight from the horse's mouth". This is hardly workable, due to the so called _lexical proliferation problem_ (lots of similar entries for different person, 

 At least we need to keep expressions separate from other words, so we don't have to register every 

Apart from this, we need to figure out how the selection algoritm is going to separate the _basic_ unit of learning from _other_ units of learning (e.g. compound lexemes or idiomatic expressions). In terms of letter-by-letter syntax, can you distinguish a single-word lexeme from a compound lexeme, or an expression? 



design and development, my definition of _lexeme_ and the actual linguistic definition of the term quickly drifted apart, and my quasi-definition became increasingly confused. I wanted to leave semantics out of the lexeme concept, but still include the relationship between lexeme and inflection. To my mind, everything related to semantics would be handled by the _translation_ concept. So, my defintion was something like "a particular sequence of letters to which you can relate multiple inflections and translations". Later, I expanded my quasi-definition to include _multi-word expressions_ (see below), but this seem to be wrong too. My current understanding is that a lexeme cannot contain spaces or hyphens.

As design progressed, it became clear that I needed to revert back to the actual definition of a lexeme, which is an abstract unit of meaning, coupled to a lexical category (part of speech). It's abstract in the sense that it's _not_ a particular sequence of letters, or a particular pronounciation. Lexemes contain their inflections. Eat, ate, eaten, eating all belong to the same lexeme. Drink, drank and drunk belongs to another. But the _noun_ drink is a separate lexeme from the _verb_ drink &ndash; the lexical category is part of the lexeme.

### Lemma

The set of lexemes in a language are sometimes said to be represented by the words in the dictionary. While correct, this definition may lead you to think that the dictionary spelling is what makes it a lexeme (which is not true). The standard form of words you find in a dictionary has its own term: _lemma_. A lemma is one of many concrete forms of the abstract lexeme.

### Lexemes and words

How do lexemes relate to what we call words in everyday speech? The word _word_ use to be reserved for inflections rather than lexemes. So a lexeme is _not_ equal to a word, but each of it inflections (including the lemma) are. 

### Handling disambiguation

The thing that tricked me into thinking that my lexeme concept must be free from meaning, was that it's really _hard_ to model meaning. After all, how do you represent "an abstract unit of meaning" in a database table? Which fields would you use, and what would their potential values be? I have no idea. My idea is that the meaning of a lexeme cannot be represented exactly in text, only approached using synonyms or some complex network of related words &ndash; far too complex for what I had in mind for this project.

But it turns out it doesn't have to be modelled. In cases where disambiguity arise from lexemes sharing the same spelling, the lexemes simply need to be separated from each other by, say, a number, where each number represents one _sense_ of the lexeme. This is exactly how it works in a dictionary.

Handling disambiguation is one of the major difficulties to the field of natural language processing. I'm not even going to attempt to tackle this problem; separating disambigious lexemes will remain a task for the human user. It may even be counter-productive to resolve disambiguities automatically. This is a language learning application, and separating disambigious words is part of the process of learning languages.

### Modelling a lexeme

Armed with my improved understanding of lexemes, let's see if the current model still holds:

* `id`
* `language`
* `lexical_category`
* `spelling`
* `pronounciation`

`language` and `lexical_category` are indeed parts of a lexeme. `spelling` and `pronounciation` on the other hand, are seem out of place here. They refer to the lemma. You could be purist about it and argue that they are not part of the lexeme. But I think they are close enough and separating them would not improve anything from a system point of view. Moreover, they are analogous to the `spelling` and `pronounciation` fields in the `inflection` table.

![Alert](http://gustaf.us/images/small_icons/warning.png) **My thinking on this has changed. I now believe that we should move `spelling` and `pronounciation` out of the `lexeme` table. This is described in issue** [#114](https://github.com/gustafl/lexeme/issues/114).
 
Finally, the `id` field. Whereas I formerly believed in one spelling = one lexeme, I now accept that there may be multiple lexeme records with the same spelling, or the same pronounciation, or both. The `id` field is the basis for separating clashing lexemes. So, the current model for lexemes still holds, but we need to make sure all parts of the code can handle clashing lexemes in some useful way.

In the future, we may want to add a `derived_from` field to the lexeme table, to identify derivational relationships between lexemes. In SQL terms, this would be a foreign key pointing back to the `id` field of the same table.

## Compounds

One of the most common ways to make new words in a language is to put two (or sometimes more) words together. This is called _compounding_, and the result is a _compound word_ or simply _compound_. The constituent words of a compound are called _bases_. The meaning of a compound can usually be understood from the sum of its parts, but not always.

From Lexeme's point of view, the difference between compounds and other lexemes is that compounds _may_ have spaces or hyphens in them. So, we have three forms of compounds:

* single words, such as _textbook_ or _sunrise_
* hyphenated words, such as _spin-off_, _e-mail_, or _bull's-eye_ (note the non-letter character _'_)
* words with spaces, such as _language teacher_ or _member state_.

Through time, words with spaces often become hyphenated words, and then single words. It's not always clear in which step of this process a compound is, or in practice, which words need spaces or hyphens. Even dictionaries disagree on this sometimes.

![Alert](http://gustaf.us/images/small_icons/alert.png) **This tells us that Lexeme needs to allow registering alternative spellings (or pronounciations) to a word. When words are auto-highlighted upon loading a document, alternative spellings must be taken into account. Inflections can probably have alternative forms too. And perhaps there are alternative forms to compounds and expressions, if we choose to store them separately (see below).**

or different from the meanings of its components in isolation. The component stems of a compound may be of the same part of speech—as in the case of the English word footpath, composed of the two nouns foot and path—or they may belong to different parts of speech, as in the case of the English word blackbird, composed of the adjective black and the noun bird.

Compounds are _always_ made up of exactly two lexemes. However, those lexemes may in turn be compounds. For instance, in _washing-machine mechanic_ there are three lexemes (_wash_, _machine_, and _mechanic_) and two compounds (_washing-machine_ and _washing-machine mechanic_).

Compounds have a head constituent. This is the lexeme in the compound hat
It's important to note

As far as I can tell, compounded lexemes seem to offer no particular challenges. In general, the impression is that Lexeme doesn't need to concern itself with morphology. It deals with the grammatical level only.

Take the word "sunrise" for example, which is a compound of the noun "sun" and the verb "rise". 




Another issue with lexemes are that they are single words, with no spaces or hyphens. Many words, especially in English, are so called _compounds_ &ndash; two or more words that gets their meaning together. Most of the time, you can infer the meaning of the compound from its parts, but not always. Compounds are a real difficulty 

I sometimes included spaces in my own lexeme concept, to allow for compound words or expressions.


### Compound complexity

Sometimes, compound words are themselves compounded with other words. The result is called a _complex compound_. 




### Implementing compounds

With all the difficulties surrounding compound words, it's tempting to just ignore them. We could let Lexeme deal with single words only, with no spaces or hyphens or other non-letter characters in them. Just signal an error whenever the user makes a selection with a non-letter character in. This would certainly simplify the implementation, but it would also make Lexeme much less useful. By some estimates, compound words make up nearly half of all words in a dictionary, so I don't think we can just ignore them.

Assuming we support compounds, how shall we store them? Shall they be stored along with other lexemes, or as a separate compound class of objects? The sources I've come accross are confused as to whether compounds are lexemes. My general impression is that compounds are made up of lexemes, but are not lexemes themselves.

In languages such as English, most of those compounds will have spaces or hyphens in them.

Should a user registering a compound be required to fill in the constituent lexemes? Will the application ever need to know which lexemes a compound is made up of? I think so. It would certainly be interesting to see the constituent lexemes when you click on a highlighted compound (maybe even present them as links to the lexemes).


One important question is whether we should regard compounds as lexemes too. Some say we should.
We don't need to handle complex compounds differently from other compounds. They are simply words with even more spaces and hyphens in them.
The case of single-word compunds is easy: just treat them as other lexemes. 


From the above, we learn the following:

* Lexemes may have spaces or hyphens in them. 

## Multi-word expressions

Implement expressions later, if ever. Focus on words and accept that there will be meaningful parts of the text that can't be registered. Instead, consider adding support for morphemes. Also avoid everything related to syntax.

A second difficulty with natual language processing (apart from disambiguity) is so called _multi-word expressions_ (MWEs). By some estimates, more than half of all English lexemes in are MWEs, so we cannot simply ignore them. Lexeme must have some way of registering 'words with spaces' or expressions.

From Lexem's point of view, MWEs and compunds are indistiguishable from each other. They are both translatable units of meaning with one or more spaces and hyphens in them.


"idiosyncratic interpretations that cross word boundaries (or spaces)"



I currently see two potential problems with handling MWEs in Lexeme. The smaller of the two is


This leads me to believe that we need to handle three different containers of meaning within Lexeme: lexemes, compounds and phrases.

there could (hypotetically) be instances where one MWE partly overlaps another.

it could easily get extremely complex if we allowed highlights to overlap. In practice, this would almost never happen, and we could probably solve it simply by not letting highlights overlap (like today).

### Phrasal verbs



## Inflection

## Translation

Translations bring no particular difficulty to the application. One idea I've had from the start is that only lexemes are translated, not inflections. Maybe there _are_ instances when you want to translate an inflection, but I cannot think of any, and I figure they are at least far in between. It's better to strive for simplicity and efficiancy when registering words.

### Modelling translations

## Noun phrases

## Postposition

## Grammatical feature

This term is used in _Language Files_ in the same sense I have used _grammatical category_. Grammatical feature is a better term I think, and it further separates the term from lexical category.

### Mental lexicon

The term **mental lexicon** refers to a person's total knowledge of the words of her native language. For each word, the mental lexicon may include properties such as spelling, pronounciation, meaning, lexical category, syntactic properties, inflection patterns, level of formality. But the knowledge of a word may be incomplete; you may for example know how to spell a word, but not how to pronounce it, or you may know both of those but be unable to define the word. Every person's mental lexicon is unique, and depends on things such as age, background, and profession. But within a population of native speakers, there is enough overlap to facilitate communication.

Lexeme is partly built around the concept of a mental lexicon, although with Lexeme, the mental lexicon refers to a person's knowledge of words in a _foreign_ language. Lexeme even tries to mimic the incompleteness of mental lexicons by allowing the user to store only partial information on a word. One difference with Lexeme's mental lexicon is that the spelling of words is always known. The user makes a selection in the text, then decides whether the selection is a lexeme, a compound, an inflection or an expression. The kind of expression is the only thing required to save an expression.

Next time the user stumbles upon the word, she may know a bit more about it, and she may add new bits of metadata to it. The _completeness factor_ of a word may even be visualized using an alternative view, where the background colors of highlighting don't refer to the lexical category, but to the completeness factor. In any case, it's important to mediate that the user isn't required (or even expected) to fill in the whole form whenever a new selection is made.

## Root, stem and base

Quote from _English word-formation_ by Laurie Bauer (1983): 

A root is a form which is not further analysable, either in terms of derivational or inflectional morphology. It is that part of word-form that remains when all inflectional and derivational affixes have been removed. A root is the basic part always present in a lexeme. In the form ‘untouchables’ the root is ‘touch’, to which first the suffix ‘-able’, then the prefix ‘un-‘ and finally the suffix ‘-s’ have been added. In a compound word like ‘wheelchair’ there are two roots, ‘wheel’ and ‘chair’.

A stem is of concern only when dealing with inflectional morphology.
In the form ‘untouchables’ the stem is ‘untouchable’, although in the form ‘touched’ the stem is ‘touch’; in the form ‘wheelchairs’ the stem is ‘wheelchair’, even though the stem contains two roots.

A base is any form to which affixes of any kind can be added. This means that any root or any stem can be termed a base, but the set of bases is not exhausted by the union of the set of roots and the set of stems: a derivationally analysable form to which derivational affixes are added can only be referred to as a base. That is, ‘touchable’ can act as a base for prefixation to give ‘untouchable’, but in this process ‘touchable’ could not be referred to as a root because it is analysable in terms of derivational morphology, nor as a stem since it is not the adding of inflectional affixes which is in question.