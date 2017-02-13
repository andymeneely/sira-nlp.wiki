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

The Yngve and Frazier algorithms calculate a measure of syntactic complexity -- the relative difficulty in which it takes a reader to parse a sentence. Our implementations of these algorithms are based on and verified by those described in Roark <em>et al</em><sup> [1](#f1)</sup>.

These algorithms are similar in that they traverse the tree structure of a sentence's syntax and assign scores to the branches. They differ in how they assign those scores. For further details, consult Roark <em>et al</em><sup> [1](#f1)</sup>.

### Content Density

Content density is the ratio of [open-class words to closed-class words](https://en.wikipedia.org/wiki/Part_of_speech#Functional_classification). Word classes are determined by the part-of-speech tags assigned by the Berkeley Parser. The categorization of POS tags and the algorithm used to
calculate content density is based on the work of Roark <em>et al</em><sup> [2](#f2)</sup>.

### Idea (Proposition) Density


---
## Sentiment


#### Footnotes

<a name="f1">[1]</a> [Roark, B., Mitchell, M., Hosom, J. P., Hollingshead, K., & Kaye, J. (2011). Spoken language derived measures for detecting mild cognitive impairment. IEEE transactions on audio, speech, and language processing, 19(7), 2081-2090.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3244269/)