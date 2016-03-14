![Alert](http://gustaf.us/images/small_icons/warning.png) **This document is a work in progress.**

The auto-highlighting feature is used in two instances:

* when pressing _Save_ after adding a new lexeme or inflection
* when opening a document

In the first case, a single word is highlighted throughout the document. In the second, all lexemes and inflections in local storage are highlighted, one by one throughout the document. This is obviously as task where performance matters, so great care is taken to make the code run as fast as possible.

Implementing the auto-highlighter is a ridiculously complex task. Even though it's probably possible to get it working, it's nearly impossible to find an elegant solution that covers all cases. This document, which is a work in progress, describes the process of implementing the auto-highlighting feature. A few different implementations are attempted, and unit tests and benchmarks will be developed to find which is more reliant and optimized.

## Use cases

* Wrap pattern A in element B, optionally with class C.

A common use case is to wrap words in `<span>` elements, to highlight them in some way. By "words" we mean a string of letters delimited by non-letter characters (letters are defined by the `LETTER` constant, which currently holds all letters up to `U+00FF`).

There is a possibility to use this code for the task of auto-preparing documents taken from Gutenberg or other sources that offer documents in plain text format, or plain text with minimal markup. However, in the version of this code under development, we are limiting ourselves to plain text search strings. This means we cannot support tasks such as replacing strings like `_Nova Scotia_` with `<i>Nova Scotia</i>`.


## Basic requirements on every solution

In every case

We need to avoid duplicating elements. So, if we're wrapping pattern instances in <span> elements, we must look for existing `<span>` elements and skip them (including their contents). Likewise, if we're wrapping patterns in `<i>` elements, we must skip existing `<i>` elements.

filter out span elements and their contents to avoid duplicating spans.

## Attempt 1: Using NodeIterator

We cannot use the NodeIterator due to the fact that `whatToShow` flags are applied before filters.

## Attempt 2: Usine TreeWalker

## Attempt 3: Using core DOM

## Attempt 4: Using jQuery