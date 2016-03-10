This project started with a simple vision: to be able to copy any text into a program, translate it systematically, see words light up as they are translated, describe inflections grammatically, and get some help in remembering the words. From this basic set of features, some elements followed easily, while others have demanded more consideration. The demarcations, what to include and what to leave out, have shifted during the early stages of development.

Lexeme is built to be language-agnostic, which means there's a huge set of grammar rules, variations and exceptions that could potentially be a candidate for implementation. So it has been important to find a sweet spot, and to focus on the broad strokes rather than details, on commonalities rather than specifics of individual languages.

This document aims to define the terms used within the project, and the reasoning behind them. We'll start with the most important term, which has given name to the project.

## Lexeme

During the early stages of design and development, my definition of _lexeme_ and the actual linguistic definition of the term quickly drifted apart. My definition became increasingly confused. I wanted to leave semantics out of the lexeme concept, but still include the relationship between lexeme and inflection. To my mind, everything related to semantics would be handled by the _translation_ concept. So, my defintion was something like "a particular sequence of letters to which you can relate multiple inflections and translations". Later, I introduced the concept of multi-word lexemes (also unheard of in linguistics).

As design progressed, it became clear that I needed to revert back to the actual definition of a lexeme, which is a unit of meaning, coupled to a lexical category. It's an abstract container for what we normally call a "word". It's abstract in the sense that it is _not_ a particular sequence of letters, but an atomic unit of meaning with many possible forms (inflections). Eat, ate, eaten, eating all belong to the same lexeme. Drink, drank and drunk belongs to another. However, the noun drink is a _separate_ lexeme from the verb drink &ndash; the lexical category is part of the definition of a lexeme.

The set of lexemes in a language are sometimes said to be represented by the words in the dictionary. While correct, this definition may lead you to think that the dictionary spelling is what makes it a lexeme (which is not true). The standard form of words you find in a dictionary has its own term: _lemma_. A lemma is one of many concrete forms of the abstract lexeme.

## Compound

Another issue with lexemes are that they are single words, with no spaces or hyphens. Many words, especially in English, are so called _compounds_ &ndash; two or more words that gets their meaning together. Most of the time, you can infer the meaning of the compound from its parts, but not always. Compounds are a real difficulty 

I sometimes included spaces in my lexeme concept, to allow for compound words or expressions. 
In a minimal sense, a lexeme is the combination of meaning + lexical category (part of speech).

## Multiword expression