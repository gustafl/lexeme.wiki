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

## NEW DESIGN

Grand idea: Store everything locally. Use only batch transfers to server. We need super-fast response times when querying the lexicon, (both in the manual highlight and auto-highlight scenarios), so local storage is the way to go. The user should be able to sync local storage with server. Ideally, this should happen automatically behind the scenes at certain intervals, while network is available. This also allows us to make use of the already prepared local storage specification!

Basic function from scratch (virgin user + first document):

1. User highlights a word.
2. Local storage is queried automatically. Alternative spellings are considered different lexemes/inflections. There may be zero, one or more hits in local storage. Start with perfect hits. In the future, return near-hits too.
3. If there are zero hits: Show a popup with the option to create a new word. If the user clicks it, generate a new GUID, surround the selection with a `<span>` with a `data-id` attribute, and create a new local storage record. Show a pristine form and let the user register the word. All changes are saved directly to local storage. There is no save button. The record for the current word is updated repepatedly with each form change.
4. If there is one or more hits: Show a popup with one or more suggestions of previously registered words, plus one option to register a new word.
5. If the user selects an existing word from the popup, that word is displayed in the form. Each word is identified by a GUID, used as key in local storage.
6. If the user clicks a highlighted word, that word is displayed in the form, thanks to the `data-id` attribute on the `<span>` element. Changes to the form are saved directly to local storage. This is how you update a record.
7. The form contains a "remove this word" option too. Removing the word also removes the highlight.

### The form

Here follows a list of the form elements:

1. Spelling: The selected word is displayed at the top of the form in a big bold font.
2. selects whether the word is a lexeme (root) or an inflection