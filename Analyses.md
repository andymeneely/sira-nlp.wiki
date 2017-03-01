# Analyses

---
## Inquisitiveness

Forthcoming...

---
## TF-IDF

Widely used in the field of information retrieval<sup> <b>[`[5]`](#f5)</b></sup>, `TF-IDF` is a way to measure the relative importance of a term (word) within a document by normalizing the term's frequency (`TF`) in that document by its frequency in the larger corpus of documents to which that document belongs (inverse document frequency, `IDF`). In our data, a single code review is a document and the corpus is the collection of all code reviews.

There are a number of ways to calculate `TF-IDF`. We have used the approach implemented by the [TextCollection](http://www.nltk.org/api/nltk.html#nltk.text.TextCollection) class of [NLTK](http://www.nltk.org/) to compute the `TF-IDF` metric. In this approach, the `TF-IDF` of a term `t` in a document `d` is computed using the formula <code>TF-IDF<sub>(t,d)</sub> = TF<sub>(t,d)</sub> x DF<sub>(t)</sub></code>, where <code>TF<sub>(t,d)</sub></code>, the term frequency, is the ratio of the frequency of the term `t` (in document `d`) to the total number of terms in `d` and <code>DF<sub>(t)</sub></code>, the document frequency, is the natural logarithm of the ratio of the number of documents in the corpus to the number of documents containing the term `t`.

As with the inquisitiveness metric, we used NLTK to tokenize messages in code reviews, but we perform a key preprocessing of the tokens before computing the `TF-IDF`: we map each token to its base form, or lemma. We compute the `TF-IDF` of lemmas instead of tokens in order to account for morphological variation (i.e., the endings we add to words to express different grammatical functions); the words <em>compiles, compiling</em> and <em>compiled</em>, for instance, are all forms of the lemma <em>compile</em>.

---
## Complexity

### Yngve & Frazier

The Yngve and Frazier algorithms calculate a measure of syntactic complexity -- the relative difficulty in which it takes a reader to parse a sentence. Our implementations of these algorithms are based on and verified by those described in Roark <em>et al</em><sup> <b>[`[1]`](#f1),[`[2]`](#f2)</b></sup>.

These algorithms are similar in that they traverse the tree structure of a sentence's syntax and assign scores to the branches. They differ in how they traverse the syntax trees and assign those scores. For further details, consult Roark <em>et al</em><sup> <b>[`[1]`](#f1),[`[2]`](#f2)</b></sup>.

### Content Density & Idea (Proposition) Density

Content density is the ratio of [open-class words to closed-class words](https://en.wikipedia.org/wiki/Part_of_speech#Functional_classification), while idea density (or p-density) is the ratio of expressed [propositions](https://en.wikipedia.org/wiki/Proposition) to total words. In both metrics, word classes are determined by the part-of-speech tags assigned by the Berkeley Parser, the categorization of POS tags, and the algorithm used is based on the work of Roark <em>et al</em><sup> <b>[`[2]`](#f2),[`[3]`](#f3)</b></sup>.

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{Content&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Open-Class&space;Words&space;in&space;Document}}{\text{Number&space;of&space;Closed-Class&space;Words&space;in&space;Document}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{Content&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Open-Class&space;Words&space;in&space;Document}}{\text{Number&space;of&space;Closed-Class&space;Words&space;in&space;Document}}" title="\text{Content Density} = \frac{\text{Number of Open-Class Words in Document}}{\text{Number of Closed-Class Words in Document}}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{Idea&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Expressed&space;Propositions&space;in&space;Document}}{\text{Number&space;of&space;Total&space;Words&space;in&space;Document}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{Idea&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Expressed&space;Propositions&space;in&space;Document}}{\text{Number&space;of&space;Total&space;Words&space;in&space;Document}}" title="\text{Idea Density} = \frac{\text{Number of Expressed Propositions in Document}}{\text{Number of Total Words in Document}}" /></a>

Determining what constitutes a proposition in English is far from straightforward. It requires a lot of dictionary lookups, list traversals, and inefficient looping to compare each word in the document to a set of 37 rules, which can be explored in the CPIDR<sup> <b>[`[4]`](#f4)</b></sup> [source code](http://ai1.ai.uga.edu/caspr/CPIDR-3.2-as-separate-files.zip), or as reimplemented in [SPLAT](https://github.com/meyersbs/SPLAT/blob/master/splat/complexity/idea_density.py).

<b>Note: </b>Neither content- nor idea-density are measures of <em>`syntactic`</em> complexity. Content-density is a simple measure of <em>`lexical`</em> complexity based purely on word frequencies. Idea-density is more of a measure of <em>`semantic`</em> complexity, as it essentially measures how many assertions the speaker is making.

---
## Sentiment

Forthcoming...

#### Footnotes

<a name="f1">`[1]`</a> [Roark, B., Mitchell, M., Hosom, J. P., Hollingshead, K., & Kaye, J. (2011). Spoken language derived measures for detecting mild cognitive impairment. IEEE transactions on audio, speech, and language processing, 19(7), 2081-2090.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3244269/pdf/nihms337885.pdf)

<a name="f2">`[2]`</a> [Roark, B., Mitchell, M., & Hollingshead, K. (2007, June). Syntactic complexity measures for detecting mild cognitive impairment. In Proceedings of the Workshop on BioNLP 2007: Biological, Translational, and Clinical Language Processing (pp. 1-8). Association for Computational Linguistics.](https://ohsu.edu/xd/research/centers-institutes/orcatech/academic/upload/Syntactic-complexity-measures-for-detecting-Mild-Cognitive-Impairment.pdf)

<a name="f3">`[3]`</a> [Roark, B., Hosom, J. P., Mitchell, M., & Kaye, J. A. (2007). Automatically derived spoken language markers for detecting mild cognitive impairment.](http://www.cslu.ogi.edu/people/hosom/pubs/roark_ICTA07-alzheimers_2007.pdf)

<a name="f4">`[4]`</a> [Brown, C., Snodgrass, T., Kemper, S. J., Herman, R., & Covington, M. A. (2008). Automatic measurement of propositional idea density from part-of-speech tagging. Behavior research methods, 40(2), 540-545.](http://ai1.ai.uga.edu/caspr/BrownSnodgrassKemperHermanCovington2008.pdf)

<a name="f5">`[5]`</a> [Salton, G., Buckley, C.: Term-weighting approaches in automatic text retrieval. Information Processing & Management 24(5), 513–523 (1988)](http://www.sciencedirect.com/science/article/pii/0306457388900210)