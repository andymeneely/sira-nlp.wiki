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

The Yngve and Frazier algorithms calculate a measure of syntactic complexity -- the relative difficulty in which it takes a reader to parse a sentence. Our implementations of these algorithms is based on the those described in:

[Roark, B., Mitchell, M., Hosom, J. P., Hollingshead, K., & Kaye, J. (2011). Spoken language derived measures for detecting mild cognitive impairment. IEEE transactions on audio, speech, and language processing, 19(7), 2081-2090.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3244269/)

These algorithms are similar in that they traverse the tree structure of a sentence's syntax and assign scores to the branches. They differ in how they assign those scores. Our implementations have been verified using the inputs and outputs described in <em>Roark et. al.</em>

### Content Density

### Idea (Proposition) Density

---
## Sentiment