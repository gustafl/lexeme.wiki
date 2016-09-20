After a month of intense development, this project reached a dead end. The reason was insufficient specification. On this page, I'll attempt to describe the initial vision of Lexeme, the hurdles that halted its progress, and then come up a solution in order to proceed.

1. The vision

In Lexeme, a user can take any text and start translating it word by word. The user marks the word in the text, adds its translation(s) in one or more languages, and describes the word using a number of radio-buttons. Lexeme then remembers the word and highlights it at every occurence, both in the current text and in any subsequent texts that is loaded.

2. Problems

2.1 The homograph problem

Before long, I identified the problem of homographs. Sometimes, neither spelling nor grammatical properties are enough to distinguish lexemes. Some words can only be distiguished by their meaning. This is problematic, because when words are highlighted automatically (using their spelling as selection criteria), some words will undoubtedly be linked to the wrong lexeme.

Moreover, the same errors would recur every time a given text is loaded, unless there's a mechanism to save the text in the application along with lexeme mappings. One of the initial ideas of the application was to let the loaded text be merely raw material for collecting lexemes. I still think this is a good philosophy. Having to save the texts themselves with lexeme mappings would depart from this idea.

2.1.1 Solution

The user must be presented with a way to map a new or previously registered lexeme or inflection to an already highlighted word. If there are multiple previously registered lexemes or inflections for a highlighted word, the user should be presented with a list of them. Switching from one to another must be quick and easy.

One way to keep track of different homonyms would be to have one form tab for each registered lexeme matching the currently selected word, plus one tab for registering a new lexeme. Typically, the form would have one tab, but whenever two or more homonyms are registered, multiple tabs appear. Each tab is named after the lexeme and colored according to its lexical category.



It would be useful to have a view that highlights homonyms to more easily spot them in the text. 

always with the option of clear the automatically mapped lexeme, and register another. For convenience, there must also be a way to view all words with multiple registered meanings.

2.2 The multi-user problem

I imagine Lexeme as a site where people can collaborate when learning languages. At times, I have envisioned a central dictionary to which the users maps the words they find in the text. On the other hand, another central idea has been that each users has his own dictionary (the mental lexicon idea).




To proceed, I need to specify in how Lexeme can allow multiple users to gain from each other's work.


`LoadText.html`
`The user loads a text.`
`The whole text is sent to the server.`
`At the server, the text divided into words. This is done using`
  `some form of background processing.`
`The server makes a list of all words in the text and sorts the`
  `list in frequency order.`
`Then each word is compared to the user's lexicon. For each match`
  `the word (or words, if there are multiple matches), the matching`
  `word is sent to the client.`
`When the client receives the word, it looks up the matching word`
  `in the text and highlights it. If there are multiple matches,`
  `each match will appear as a separate tab in the form.`
`If the first tab doesn't match the actual meaning of the word,`
  `the user can select the next tab, or the next, or the always `
  `present new word tab.`
`Tabs are sorted in lexical category order (nouns, verbs, adjectives,`
  `pronouns...)`
`When the user changes tab, the highlight of the word also changes.`
