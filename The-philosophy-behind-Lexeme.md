## No collective lexicon

Lexeme has an unusal design in that every user's lexicon is completely isolated from everyone else's lexicon -- even if they both study the same language. A user's lexicon does _not_ reference words in a standard or collective lexicon. Nor are the words a user registers validated against anything. A user's lexicon is simply that user's best attempt at capturing words from a foreign language and translating and desribing them grammatically. A user's lexicon represents that user's _mental lexicon_ -- the words and inflections learned so far.

In early drafts of the program, there were ideas of a collective lexicon for each language. This could be a standard lexicon, or it could be a compiled sum of all user lexicons based on the same language. Both of these solutions raises many more problems than they solve, so the idea of a collective lexicon was scrapped early in the design.

Bringing a normative lexicon into the application would also make the task of translating and describing words by oneself feel like wasted effort. Letting each user create their own lexicon, with no links or mappings to external sources, is a more enlightening and rewarding experience. Users will learn more from registering each word by themselves, instead of simply looking them up.

There are of course drawbacks to this design too:
* One obvious drawback is that users may store bad data: non-standard spellings, capitalizations, hyphenations and so on. Users may divert from the source text, or the source text itself may be wrong. But as long as good sources are used, this won't happen much.
* There will be wasteful overlap between user lexicons. If a thousand users are translating text from French, the server will soon have the beginnings of a thousand French lexicons in storage. But that's okay. The amounts of data will be very limited, even for the most diligent users.