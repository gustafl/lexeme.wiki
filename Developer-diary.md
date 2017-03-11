## 2017-03-11

I've started looking at this project again after a hiatus of almost a year. I have a full-time job and not much time or energy for hobby projects, so progress will be slow. But hopefully I can overcome some of the hurdles I found last time. Most of the hurdles where due to poor specification, which in turn was due to the complexity of the domain. I'm breaking new ground with this project, so there's nothing to copy from.

In the last few days, I have considered context menus as a way of dealing with the homonym problem. I've learned that it's possible to make a dynamic and elegant context menu and to have it work flawlessly in modern web browsers. This is very promising.

## 2016-03-16

The work on this project has turned into a study of linguistics over the past few days. First syntax, now morphology. Progress is slow on the surface, but I'm making important progress on the design. For instance, today I coined the term _unit of learning_, which will be central to the whole design.

## 2016-03-13

Still no new code. I spent the day reading up on _syntax_. Will finish tomorrow. I've realized I need more linguistic grounding to cover all bases, so I've turned to an excellent linguistics textbook I bought last year (_Language Files_). I'll finish the syntax chapter tomorrow. I should probably read the morphology and semantics chapters too.

## 2016-03-11

For the last two nights, I have made good progress on the overall design. I started on a [document](https://github.com/gustafl/lexeme/wiki/Linguistic-terms) where I bring up some relevant linguistic terms and how they are (or will be) implemented in Lexeme. I also added the notion of [alternative spellings and pronounciations](https://github.com/gustafl/lexeme/issues/114), which prompted a big change in the core of the data model. I've designed five new tables for the model (not yet implemented or described in the database specification). And most importantly, my thinking on how to handle disambiguous words has progressed to the point where I think I got a workable solution.

The most important task right now is to finish the document on linguistic terms, to make sure everything fits together now. I'm currently back to **61%** completion for the 0.1.0 release, with 21 open issues.

## 2016-03-10

Today I wrote my first unit tests for this project. First I planned to have one set of test files (`.html` + `.js`) for each source `.js` file, but then decided to have everything in one large set of test files to begin with. I'm not sure how many tests I can come up with. I also made changes to the folder structure, so there is now a `src` folder above the `client` and `server` folders. Side-by-side with the `src` folder is the `test` folder, which mirrors the first. This arrangement seem to be common among more established projects.

## 2016-03-09

Today's check-in features two proper JavaScript modules &ndash; one for the auto-highlighter (as planned), and one for the word-counting code. I realized that I needed the latter to do the benchmarking for the first. I also need to get saving and loading lexemes to local storage to work correctly before making this important benchmark.

## 2016-03-08

The pace has slowed down considerably during the last few days. I read up on the [DOM Traversal](https://www.w3.org/TR/DOM-Level-2-Traversal-Range/traversal.html) API with `NodeIterator` and `TreeWalker`, and got one working solution for the auto-highlighter. Performance is no problem when highlighting the most common word (roughly 4-5% of all words) in a long text. But I need to make some benchmarks where I highlight _all_ words, because this will sometimes be the case when an accomplished user (with a large dictionary) loads a document.

Today I have read up on testing client-side JavaScript using **QUnit**. I read the [intro](http://qunitjs.com/intro/) article, and watched the relevant PluralSight material. I also studied the _Module Pattern_ and _Revealing Module Pattern_, and hope to use the latter when adding the new highlighting functionality to the source. Both the testing and structuring work actually belongs to version 0.2.0, but the JavaScript is now approaching 1500 lines in one big source file, so it's becoming a bit hard to manage already. Next:

* ~~Add the highlighting code to the project &ndash; this time in a modularized form.~~
* Write a set of unit tests to the highlighting code.
* Develop a benchmark where every word is highlighted in frequency (or fully random) order.
* Play around with highlighting code to see if it can be improved further.

## 2016-03-03

The crisis continues. Today I've been working on the auto-highlighter. The problem is so ridiculously complex that I've have nothing to show for all the time spent. The difficulty lies in traversing a tree while modifying it at the same time. I've looked for similar algorithms on the web, but haven't found any that match my needs. I hope I'm not trying to solve an impossible problem.

## 2016-03-02

The project is having a crisis. What seemed like a good solution for inflections turned out to be too shallow. The problems that may arise with different word forms really overwhelmed me today. I could dumb it down to the point where I can finish the 0.1.0 relase within days, but I know I would have to throw out that solution later. I should keep looking for a solution that covers everything elegantly. There must be a way of separating the different meanings the same set of characters can have, while still providing a clear and simple GUI.

The core question is whether to regard what I have chosen to call a _lexeme_ simply as a unique set of characters, regardless of meaning. If so, meaning would be dealt with only on the translation side. But I now believe this is insufficient, and could lead to unintuitive behaviour. I believe I need to let the lexeme carry its meaning -- which in practice means handling homographs and other such examples as _separate_ lexemes (which they are) rather than the same. Needless to say, this change have some fundamental implications to the application.

There is still a nagging fear that there simply is no elegant solution to be found &ndash; that the best solution is not good enough. Not clear and simple enough. That would make me give up on this project. Simplicity is a requirement.

I currently have no new ideas on how to handle inflections. Instead, I spent today working on a information popup that will appear when you hover over a highlighted word. This popup may become part of the solution for inflections. I also made some preliminary work for the auto-highlighting code.

## 2016-03-01

The translation and inflection features have remained almost untouched since the beginning of the project. Over the last two days I finally completed the translation feature, and today came up with a design for the inflection feature that works well with the rest of the application. I've started implementing it, and will finish tomorrow hopefully. After that, I have the five remaining local storage methods to write. After finding a few minor bugs (unnoticeable to the user) I'm back to **71%** completion.

## 2016-02-28

Today I finally nailed the issues regarding state persistence of selections and highlights. Bugs were cropping up here and there, and they all related to a few globals, which I've now tamed and defined with precision. The problem of highlighing and "unhighlighting" words turned out to be quite complex, but I seem to have solved it now. With this, the basic workflow of

1. select word
1. select lexical category
1. fill in grammatical categories
1. save
1. repeat

feels pretty stable, for the first time. Next up is finishing the _Add translation_ and _Add inflection_ features. I'm currenly at **76%** complete.

## 2016-02-27

Today I felt tired and didn't manage to do much. I implemented the `saveLexeme()` method and prepared for the rest of the local storage mechanism. I added some more grammar data to the database and realized that MongoDB may be a better database for this application. But I'll stick to MySQL until 0.2.0 at least.

## 2016-02-26

I made some great progress today. I rewrote the code for loading the buttons again &ndash; this time caching the data necessary to load the buttons in local storage . This one task required substantial changes in the stored procedure, the REST API and the client-side code. But it had to be done sooner or later, and with this change, the application feels more production-ready. I also managed to close the old issue of designing the checkbox-type buttons. I'm still coming up with new issues that need to be included in the 0.1.0 release, however, so I'm still only around **70%** complete.

## 2016-02-24

Today was rather unproductive, and I may have introduced new bugs while I made some uncomfortable changes in the code. The major things that happened today:

* I moved the `data-selected` attribute from the `fieldset` to the `button` element.
* I discovered how to restore a text selection made by the user.
* I improved color handling in the stylesheets.
* I came up with the idea of caching the grammatical properties of a language in local storage.

## 2016-02-23

The 0.1.0 release is currently at **65%** finished -- higher than ever. Plenty of progress today, despite being rather tired.

* I did some general code improvements.
* I started a PluralSight course on how to structure JS code.
* I decided against persisting word position data between sessions, and use the auto-highlighter throughout.
* I decided to use **Web Storage** (the **Local Storage** flavor).
* I defined the format for local storage in the wiki.

So I'm quite happy with today's progress. I will start implementing local storage tomorrow. The auto-highlight feature is also prioritized.

## 2016-02-22

Again, I seem to be loosing ground... Today I added 8 new issues, all in the 0.1.0 release. I postponed the data storage research and spent this day trying to get the basic workflow going. And I'm definitely closer today than yesterday, even though I'm still finding bugs. I started working on the auto-hightlight feature (issue #52). It's challenging, but I hope it won't take too long. Apart from fixing bugs, auto-hightlight is the highest priority right now. After that, I'll go back to looking at alternatives for saving data.

## 2016-02-21

Yesterday, I began to doubt this project. I solved the issue regarding dynamic loading of form buttons, but this longwinded issue has been draining my motivation. After solving the problem yesterday, progress was slow. So I'm very happy to say that I've made some _great_ progress today!

* I implemented all aspects of selecting text, down to the smallest detail.
* I implemented highlighting text.
* I came up with a great solution for how to handle compound words.
* I found a perfectly valid reason to drop Internet Explorer support.

Despite this, the **0.1.0** release is seemingly further away today than several days ago. For every issue I close, I add a number of new ones. Hopefully, I will run out of new ideas soon, so the balance can be reversed.

The goal for tomorrow is to evaluate a number of technologies for local data storage.

## 2016-02-19

Today I didn't come nearly as far as I had wanted. I diverted a bit from the plan and watched one half of the PluralSight course on **Chrome Developer Tools**. It was well worth it and just what I needed for the task at hand. I _did_ a complete overhaul of the `scripts.js` file as planned, but the damn buttons still don't work! I solved the button border issue, but the toggling of buttons on the form is _impossibly_ complex. Feels like the project hasn't moved for 2-3 days due to this issue. If it can't be solved, I'm giving up on the whole project, because the design is great and won't change.

## 2016-02-18

I didn't come quite as far today as I had hoped. Buttons are loaded alright now, but their click handlers are wrecked somehow. Not sure why, but I need to take a good look at the `scripts.js` file and make sure things happen in the right order. Hopefully, I will have it sorted out tomorrow, because I'm impatient to continue with other issues. The goal for tomorrow is

1. ~~an overhaul of the `scripts.js` file to make buttons come alive,~~
1. ~~make word highlighting work (no persistence), and~~
1. design and implement the checkbox/toggle mechanism.

## 2016-02-17

I came about as far as I expected today. I did some updates to the database and REST API, and then I had my first real AJAX experience. And what an experience! The current implementation has one AJAX call that prepares a set of other AJAX calls, that returns in any order, from which I need to build an ordered form... Maybe I'm over-complicating things; maybe I could make it all in one call? In any case, it's going well, and I really look forward to see it working tomorrow. Yes, that is the target for tomorrow: get the dynamic form builder code working.

## 2016-02-16

I'm very happy with how the buttons turned out. Without planning it, I've developed a stylish framework for radio button selections in forms. I still have to figure out how to make checkboxes and perhaps default selections, but the radio button mechanism I've created feels both novel and intuitive. It probably deserves its own GitHub project.

## 2016-02-15

Everything is now committed to the project and I've started adding tasks to the issues list. Today I've been working on lexeme category selection in the GUI, and the form in general. After discarding **jQuery UI** I came up with an innovative layout and function for the form, involving large animated buttons. It still needs some work, but I'm proud of the overall concept, and hope it can be completed.

## 2016-02-14

Things start to come together now. Ideas I began sketching on months ago are now realized in code. I now have a populated database for lexemes and their inflections in place. I have a REST API to query it. Results are returned in either JSON or XML. But there are still bits and pieces which are not integrated into the project. Next up is AJAX code that will make use of the REST API.

## 2016-02-12

Hurrah! The first code commit. Only the SQL so far. The database specification is finished too.

## 2016-02-11

Things did not stand still during my abscence from the diary. Some news:

* I wrote and published a data model. I wrote the SQL while staying in Bordeaux in October, and now it's formally defined and described in a spec. At last something to show!
* I learned the DOM (again, after 15+ years). And yes, it _is_ a mess, even in its 4th incarnation! I got so frustrated reading the spec that I started a new GitHub project named DOM2020 (which will contain a JavaScript library with an idealized DOM).
* I learned the Range API and Selection API, both related to DOM.
* I continued studying JavaScript.

## 2016-01-31

This library will surely come in handy:

https://github.com/mbostock/d3/wiki/Gallery

Things to learn:

* Lodash
* async
* forever
* Redis

## 2016-01-30

I've made good progress on several fronts. I overcame the evil **gyp** issue. At least I managed to install the excellent **browser-sync** module, which has dependency to gyp, so hopefully other gyp-dependent modules will work too. Browser-sync removed the need to refresh the browser after each code change -- it watches one or more files for changes, and refreshes the browser window automatically as needed. I also made great progress in my understanding of JavaScripts special flavor of OOP. I spend much of the day with the Gulp course again, but was annoyed at all the AngularJS content. Angular is not high on the list of things to learn at the moment. Things to do:

* Get Node.js debugging in Chrome using node-inspector to work.
* Read the "this and object prototypes" book.

Things to learn:

* Chai
* Karma
* Mocha
* Sinon
* PhantomJS

## 2016-01-26

I learned how to connect to **SQL Server** using the MSSQL package. It took a while to figure out how to configure SQL Server to accept the requests. I'm happy I can now store things in my favorite database. I will continue learning **MongoDB**, but it has had low priority for a few days while I have focused on learning **Express**. I'm now aquainted with **Hapi** too. I really like it, possibly even more than Express. I've also improved my skills with **Handlebars**.

## 2016-01-24

Today I ran into a problem that made me question Windows as a viable Node platform. I was about to install the **node-inspector** package for debugging Node apps in Chrome, but [got stuck](https://github.com/nodejs/node-gyp/issues/629) on a dependency relating to **gyp**, an old Python 2.7 build-tool which is apparently used for packages with C/C++ dependencies. Lesson learned: if an NPM package has `node-gyp` or `node-pre-gyp` among its dependencies, avoid it. The problem is some critically important packages, like node-inspector, depend on them. The 'fix' is apparently to download 6 GB of stuff from Microsoft and install an 8 year old version of Python... Nah. Things seem to be much easlier on Mac/Linux. Apart from this, I continued learning **Gulp**.

## 2016-01-23

Today I made my own `.jscsrc` file. It took a long while, but I'm happy with the result and look forward to use my JSHint and JSCS files in my future projects. I also continued learning **Gulp**.

## 2016-01-22

Today I took a deep dive into **JSHint** by making my own `.jshintrc` file and learning how to use it with **Sublime Text**. Tomorrow I'll do the same with JSCS. I decided to go with **Handlebars** as my templating engine, so I hope the **express-handlebars** package will conform to the standard. I got to see how to use Handlebars on the client-side, but I don't like it. It feels weird to put markup in script tags. I experimented more with **Gulp**.

## 2016-01-21

Today I finished the PluralSight course on **Handlebars**. Handlebars looks nice, but I hate it when courses begin with a half-finished demo application, that only distracts you from what you're there to learn. I also began learning **Gulp**, **JSHint** and **JSCS**. After this, the plan is to refresh what I learned in the PluralSight **Express** course.

## 2016-01-20

I kept learning about templating engines for Node. **EJS** appears to be largely abandoned. I like **Hogan** and I'm warming up to **Jade**. I also need to try out **Handlebars**, **Plates** and **Stylus**.

## 2016-01-19

Today I finished a Course on **MongoDB** on PluralSight. Spent the rest of the day on **Express**. I mostly learned about routing. Also got acquainted with **Bower** and **Gulp**, and learned how to start from a **Bootstrap** temple with Express. More things to learn:

* oAuth
* Passport
* ~~JSHint~~
* ~~JSCS~~
* ~~Wiredep~~
* ~~Jade~~
* ~~EJS~~
* ~~Handlebars~~
* ~~Gulp-inject~~
* ~~MSSQL (NPM)~~

## 2016-01-18

Since last time I've started learning **MongoDB**. I already feel quite at home with it. I started the official web course, and I think I might be ready for certification in March. The course includes **Express** too, so I've continued learning about that too, in particular templating engines. I managed to get **Mustache** working, but don't understand how I'm supposed to do anything useful without conditionals and loops. I need to get some other templating engine working too. Things to do:

* Try more templating engines: ~~Jade~~, ~~EJS~~, ~~Hogan~~, ~~Handlebars~~ and Nunshuck.
* Finish reading the Express Guides.
* Finish reading the Getting Started With MongoDB.

## 2016-01-15

I have started learning **Express**. Today I finished a course on Express on PluralSight and read the [Semantic Versioning](http://semver.org/) specification. I also read about [package.json](https://docs.npmjs.com/files/package.json) files in NPM.

## 2015-12-04

I continued learning **Connect** today. I also studied the _Timers_ module in the Node API. Here are some JavaScript/Node libraries I should probably learn about:

* [React](https://facebook.github.io/react/)
* [Backbone.js](http://backbonejs.org/)
* [request](https://github.com/request/request)
* [Mocha](https://mochajs.org/)
* [Underscore.js](http://underscorejs.org/)

## 2015-12-03

I started learning Connect today.

* Consider re-installing Node.js using **nvm**.

## 2015-12-01

For the past two nights I have continued to study flow control in **Node.js**. I learned using **Nimble**, and looked at other flow control tools, and how to implement it yourself.

## 2015-11-29

Now I understand `JSON.parse()` and `JSON.stringify()`. I still struggle to understand how to structure the code with callbacks and events in **Node.js**. I have continued to work on the file storage and MySQL examples. I also got a little acquainted with the _Net_ module and how to use the Windows **telnet** client to interact with TCP servers. At times, I feel my **JavaScript** is lacking, and I should probably read through the _JavaScript Guide_ at MDN soon. I begin to feel at home in **Sublime Text**, and learned how to build code within the editor, so I don't have to switch back and forth to the command-line. Things to do:

* ~~Keep learning about callbacks and events in Node.js.~~
* Read the _JavaScript Guide_ at MDN.
* Read the MySQL module documentation.
* Rewrite the MySQL example with control flow.

## 2015-11-28

Today I've been working through a **Node.js** + **MySQL** example, and a file storage example. I also learned a bit about the `process` object in Node. Apart from Node, I went through a PluralSight course on **Sublime Text**. I'm growing increasingly fond of Sublime and will probably use it for everything in this project. An interesting alternative is the web based IDE **Cloud9**. Things to do:

* ~~Learn about `JSON.parse()` and `JSON.stringify()`.~~
* Read the Joyent pages on design (later).
* Study the _File System_ and _Path_ modules of the Node.js API.
* ~~Keep studying and improving the file storage example.~~
* ~~Keep studying and improving the MySQL example.~~
* Get through the _Introduction to Node.js_ course on PluralSight.

## 2015-11-26

I've been learning (or rather re-learning) **jQuery** this week. It'll come in handy when building the user interface. I've also identified a promising JavaScript API, named **Rangy**, which I will look at next. Last week, I learned a lot about **Node.js**, which I will use for the server side. It's probable that I'll use **Bootstrap** too, for the layout.