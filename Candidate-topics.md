* Lyric translation from english to other language with meaningful sentences

* Domain specific language to simplify integration of certain NLP tasks into applications.

* Document classification/recommendation methods that gives more control to its user.
  * For instance, we can split a single twitter timeline into multiple stream grouped by topic
  * Or we can filter out uninteresting tweets from certain timeline
  * Other features like account, retweet/share, like, conversation context could be used
    * Which means we have an opportunity to build a model upon this functionalities
  * We need to crawl data from twitter/facebook/...

* [SIGMORPHON 2016 Shared Task: Morphological Reinflection](http://ryancotterell.github.io/sigmorphon2016/)
  * Well-defined problem
  * Dataset and a baseline implementation are given

* Transliteration system between languages
  * [Stanford Phrasal: A Phrase-Based Translation System](http://nlp.stanford.edu/phrasal/)
  * [Hangulize](http://hangulize.org/)

* [Language Identification](https://en.wikipedia.org/wiki/Language_identification)
  * Identify which language is used for a given document
  * Well-defined problem with easy-to-find dataset (Wikipedia)
  * Still has a room to improve

* [Predict closed questions on Stackoverflow](https://www.kaggle.com/c/predict-closed-questions-on-stack-overflow)

-------------------

* [Wikipedia page for NLP categories](https://en.wikipedia.org/wiki/Template:Natural_Language_Processing)

* Similar projects, might be useful for evaluation of our project scope/size
  * [CS224d: Deep Learning for Natural Language Processing](http://cs224d.stanford.edu/reports.html)
  * [CS 229 Machine Learning Final Projects, Autumn 2013](http://cs229.stanford.edu/projects2013.html)

* [Stanford's Deep Learning for Natural Language Processing course](http://cs224d.stanford.edu/).
  * Applying deep learning to NLP becomes a quite hot trend recently, though someone need to be familiar with machine learning techniques.

* [Narrative generation](http://xenia.media.mit.edu/~mueller/storyund/storyres.html)

* Choose some NLP systems tightly coupled to a specific language and generalize it.

------------------




* Is is possible to apply NLP techniques to a programming language implementation?
  * Some topics could be benefited from NLP techniques
    * Parsing incomplete/incorrect code
    * Use natural language information (comment, function/class name ...) for static analysis
  * Though not sure about whether a PL can be considered as "a language other than English"

* Automatic synthesizing of a constructed language
  * Consider that given time frame is short, full construction seems to be infeasible
  * Need to focus on a specific structure like phonetic/morphological ...
  * Can be used for testing how a particular NLP technique works well in unknown language

* Identifying the geographic of a person based on his sentence formation. 

* Augmenting procedural content generation using NLP techniques, somewhat related to narrative generation
  * Automatic generation of a natural language dialog with user-given constraints
  * ex. Rule-based quest line generation is not that hard, but it usually lacks of plausible dialogs


* [Develop a scoring algorithm for student-written short-answer responses.](https://www.kaggle.com/c/asap-sas)
  * The problem is that we don't have data set other than English
