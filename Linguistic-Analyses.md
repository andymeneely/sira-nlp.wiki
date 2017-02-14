# Linguistic Analyses

---
## TF-IDF

Term-Frequency-Inverse-Document-Frequency is the measure of how important a word is within a document, relative to the entire corpus of documents. There are many different ways to calculate TF-IDF. The formula we have decided to use is as follows:

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{TF-IDF}&space;=&space;\text{TF}&space;\times&space;log(\text{DF})" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{TF-IDF}&space;=&space;\text{TF}&space;\times&space;log(\text{DF})" title="\text{TF-IDF} = \text{TF} \times log(\text{DF})" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{TF}&space;=&space;\frac{\text{Frequency&space;of&space;Word&space;in&space;Document}}{\text{Number&space;of&space;Words&space;in&space;Document}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{TF}&space;=&space;\frac{\text{Frequency&space;of&space;Word&space;in&space;Document}}{\text{Number&space;of&space;Words&space;in&space;Document}}" title="\text{TF} = \frac{\text{Frequency of Word in Document}}{\text{Number of Words in Document}}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{DF}&space;=&space;\frac{\text{Number&space;of&space;Documents&space;in&space;Corpus}}{\text{Number&space;of&space;Documents&space;Containing&space;Word}&plus;1}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{DF}&space;=&space;\frac{\text{Number&space;of&space;Documents&space;in&space;Corpus}}{\text{Number&space;of&space;Documents&space;Containing&space;Word}&plus;1}" title="\text{DF} = \frac{\text{Number of Documents in Corpus}}{\text{Number of Documents Containing Word}+1}" /></a>

---
## Complexity

### Yngve & Frazier

The Yngve and Frazier algorithms calculate a measure of syntactic complexity -- the relative difficulty in which it takes a reader to parse a sentence. Our implementations of these algorithms are based on and verified by those described in Roark <em>et al</em><sup> [`[1]`](#f1),[`[2]`](#f2)</sup>.

These algorithms are similar in that they traverse the tree structure of a sentence's syntax and assign scores to the branches. They differ in how they traverse the syntax trees and assign those scores. For further details, consult Roark <em>et al</em><sup> [`[1]`](#f1),[`[2]`](#f2)</sup>.

### Content Density & Idea (Proposition) Density

Content density is the ratio of [open-class words to closed-class words](https://en.wikipedia.org/wiki/Part_of_speech#Functional_classification), while idea density (or p-density) is the ratio of expressed [propositions](https://en.wikipedia.org/wiki/Proposition) to total words. In both metrics, word classes are determined by the part-of-speech tags assigned by the Berkeley Parser, the categorization of POS tags, and the algorithm used is based on the work of Roark <em>et al</em><sup> [`[2]`](#f2),[`[3]`](#f3)</sup>.

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{Content&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Open-Class&space;Words&space;in&space;Document}}{\text{Number&space;of&space;Closed-Class&space;Words&space;in&space;Document}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{Content&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Open-Class&space;Words&space;in&space;Document}}{\text{Number&space;of&space;Closed-Class&space;Words&space;in&space;Document}}" title="\text{Content Density} = \frac{\text{Number of Open-Class Words in Document}}{\text{Number of Closed-Class Words in Document}}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=\text{Idea&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Expressed&space;Propositions&space;in&space;Document}}{\text{Number&space;of&space;Total&space;Words&space;in&space;Document}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\text{Idea&space;Density}&space;=&space;\frac{\text{Number&space;of&space;Expressed&space;Propositions&space;in&space;Document}}{\text{Number&space;of&space;Total&space;Words&space;in&space;Document}}" title="\text{Idea Density} = \frac{\text{Number of Expressed Propositions in Document}}{\text{Number of Total Words in Document}}" /></a>

Determining what constitutes a proposition in English is far from straightforward. It requires a lot of dictionary lookups, list traversals, and inefficient looping to compare each word in the document to a set of 37 rules, which can be explored in the CPIDR<sup> [`[4]`](#f4)</sup> [source code](http://ai1.ai.uga.edu/caspr/CPIDR-3.2-as-separate-files.zip), or as reimplemented in [SPLAT](https://github.com/meyersbs/SPLAT/blob/master/splat/complexity/idea_density.py).

<b>Note: </b>Neither content- nor idea-density are measures of <em>`syntactic`</em> complexity. Content-density is a simple measure of <em>`lexical`</em> complexity based purely on word frequencies. Idea-density is more of a measure of <em>`semantic`</em> complexity, as it essentially measures how many assertions the speaker is making.

---
## Sentiment


#### Footnotes

<a name="f1">`[1]`</a> [Roark, B., Mitchell, M., Hosom, J. P., Hollingshead, K., & Kaye, J. (2011). Spoken language derived measures for detecting mild cognitive impairment. IEEE transactions on audio, speech, and language processing, 19(7), 2081-2090.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3244269/pdf/nihms337885.pdf)

<a name="f2">`[2]`</a> [Roark, B., Mitchell, M., & Hollingshead, K. (2007, June). Syntactic complexity measures for detecting mild cognitive impairment. In Proceedings of the Workshop on BioNLP 2007: Biological, Translational, and Clinical Language Processing (pp. 1-8). Association for Computational Linguistics.](https://ohsu.edu/xd/research/centers-institutes/orcatech/academic/upload/Syntactic-complexity-measures-for-detecting-Mild-Cognitive-Impairment.pdf)

<a name="f3">`[3]`</a> [Roark, B., Hosom, J. P., Mitchell, M., & Kaye, J. A. (2007). Automatically derived spoken language markers for detecting mild cognitive impairment.](http://www.cslu.ogi.edu/people/hosom/pubs/roark_ICTA07-alzheimers_2007.pdf)

<a name="f4">`[4]`</a> [Brown, C., Snodgrass, T., Kemper, S. J., Herman, R., & Covington, M. A. (2008). Automatic measurement of propositional idea density from part-of-speech tagging. Behavior research methods, 40(2), 540-545.](http://ai1.ai.uga.edu/caspr/BrownSnodgrassKemperHermanCovington2008.pdf)