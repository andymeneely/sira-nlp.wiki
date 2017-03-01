# Analyses

## &#9658; Lexical

### &#9733; TF-IDF

Widely used in the field of information retrieval<sup> <b>[`[5]`](#f5)</b></sup>, `TF-IDF` is a way to measure the relative importance of a term (word) within a document by normalizing the term's frequency (`TF`) in that document by its frequency in the larger corpus of documents to which that document belongs (inverse document frequency, `IDF`). In our data, a single code review is a document and the corpus is the collection of all code reviews.

There are a number of ways to calculate `TF-IDF`. We have used the approach implemented by the [TextCollection](http://www.nltk.org/api/nltk.html#nltk.text.TextCollection) class of [NLTK](http://www.nltk.org/) to compute the `TF-IDF` metric. In this approach, the `TF-IDF` of a term `t` in a document `d` is computed using the formula <code>TF-IDF<sub>(t,d)</sub> = TF<sub>(t,d)</sub> x DF<sub>(t)</sub></code>, where <code>TF<sub>(t,d)</sub></code>, the term frequency, is the ratio of the frequency of the term `t` (in document `d`) to the total number of terms in `d` and <code>DF<sub>(t)</sub></code>, the document frequency, is the natural logarithm of the ratio of the number of documents in the corpus to the number of documents containing the term `t`.

As with the inquisitiveness metric, we used NLTK to tokenize messages in code reviews, but we perform a key preprocessing of the tokens before computing the `TF-IDF`: we map each token to its base form, or lemma. We compute the `TF-IDF` of lemmas instead of tokens in order to account for morphological variation (i.e., the endings we add to words to express different grammatical functions); the words <em>compiles, compiling</em> and <em>compiled</em>, for instance, are all forms of the lemma <em>compile</em>.

---
## &#9658; Syntactic Complexity

Software engineers participating in a code review are required to process a considerable amount of information in reviewing a piece of code. The structural complexity of the language used in code review messages could lead a developer to misunderstand a comment and consequently introduce a spurious change. The <em>syntactic complexity</em> group of metrics is aimed at quantifying the complexity that may be in code review messages.

A variety of metrics have been proposed to quantify the syntactic complexity of natural language sentences. While some of these metrics focus simply on sentence or utterance length<sup> <b>[`[20]`](#f20)</b></sup> or on part of speech information, others use information about the structure of sentences that can be extracted from syntactic parses or trees. In particular, there are several parse-based measures of complexity relying on the assumption that deviations from a given language's typical branching structure (in the case of English, right branching) are indicative of higher complexity<sup> <b>[`[8]`](#f8),[`[14]`](#f14)</b></sup>. In our study, we use three measures of syntactic complexity to quantify the complexity of code review messages: `(1)` Yngve score `(2)` Frazier score, and `(3)` propositional density. We describe the three metrics in greater detail below. The implementation of these metrics, which are adaptations of the algorithms described in Roark <em>et al.</em><sup> <b>[`[1]`](#f1)</b></sup> and Brown <em>et al.</em><sup> <b>[`[19]`](#f19)</b></sup>, have been borrowed from the [Speech Processing &amp; Linguistic Analysis Tool (SPLAT)](https://github.com/meyersbs/SPLAT/).

### &#9733; Yngve

The Yngve score<sup> <b>[`[8]`](#f8)</b></sup> is a measure of syntactic complexity that is based on cognitive load<sup> <b>[`[9]`](#f9),[`[10]`](#f10)</b></sup>, specifically on the limited capabilities of the working memory<sup> <b>[`[11]`](#f11),[`[12]`](#f12),[`[13]`](#f13)</b></sup>. The Yngve score is computed using the tree representation of a sentence obtained by syntactically parsing the sentence. The tree is scanned using a pushdown stack in a top-down, right-to-left order. For every level of the tree, branches are labeled starting with 0 for the rightmost branch and incrementing by 1 as the parse progresses toward the left branch. Each word is then assigned a word score by summing up the labels for each branch in the path from the root node to the word (leaf node) as seen in Figure~\ref{fig:complexity}. See prior literature from Yngve<sup> <b>[`[8]`](#f8)</b></sup> and Roark <em>et al.</em><sup> <b>[`[1]`](#f1)</b></sup> for more information.

We used the Stanford CoreNLP in conjunction with NLTK to obtain syntactic parse trees for code review messages. In this study we use the mean Yngve score over all words in a sentence. The Yngve score is then averaged for each sentence in a message and for each message in a code review. In the figure below, the solid branches show the assigned Yngve score.

![](https://writelatex.s3.amazonaws.com/zbcrrztnsdkn/uploads/2163/10187489/1.svg)

### &#9733; Frazier

The Frazier score is similar to the Yngve score with one key distinction: while Yngve score is a measure of the the breadth a syntactic tree, Frazier score measures of the depth of the tree<sup> <b>[`[1]`](#f1)</b></sup>. The Frazier score emphasizes embedded clauses (sub-sentences) based on the notion that the number of embedded clauses is associated with greater complexity<sup> <b>[`[14]`](#f14),[`[15]`](#f15),[`[16]`](#f16),[`[17]`](#f17)</b></sup>.

The algorithm to compute the Frazier score of a sentence is similar to that used to compute its Yngve score. Starting with the leftmost leaf node, each branch leading up to the root of an embedded clause (sentence node) is labeled as 1, with the exception of the branch on the uppermost level of the tree that leads directly to the sentence node, which is labeled as 1.5. This process is repeated for every leftmost leaf node. Labeling stops when the path upward from the leaf node reaches a node that is not the leftmost child of its parent, as shown with dotted lines in the above figure.

---
## &#9658; Information Content

### &#9733; Inquisitiveness

Uncovering security flaws in a software system involves a speculative thought process. A reviewer must consider the possibility that even the most unlikely scenario could have an impact on the piece of code being reviewed. The inquisitiveness metric (henceforth called <em>q-density</em>) is an attempt to quantify this speculative type of conversation in code reviews.

Q-density is estimated by counting the number of questions in a code review message. We have used a na&iuml;ve approach to estimate the value of this metric by the frequency of the symbol `?` in the message text. The assumption here is that the number of questions in a message is correlated with the number of occurrences of `?`. We validated this assumption by manually counting the number of questions in a sample of 399 code review messages obtained by random stratified sampling of messages with zero, one, and more than one occurrences of the symbol `?`. In the manual analysis, we not only looked for the `?` symbol but also read the contents of the messages to consider sentences that are phrased as a question but were not terminated by `?`. For instance, here is an excerpt from a message that contains a question (terminated by `?`) and a sentence that is phrased as a question but without being terminated by `?`: <em>"I'm not sure ... immutable. Is it OK ... is called? If it's OK, why we don't ... of MIDIHost"</em>. We used Spearman's rank correlation co-efficient (`ρ`) to quantify the correlation between the manually estimated number of questions and the number of occurrences of the symbol `?`. We found a strong, statistically significant (`p-value < 0.01`), positive correlation with `ρ = 0.93`.

In our approach to calculating q-density, we used [NLTK](http://www.nltk.org/) to tokenize the data (i.e. break up sentences into words, separating out punctuation marks) and to compute the frequency of `?`. In the manual analysis of the 399 code review messages, we found that the q-density tends to over-estimate the actual number of questions in cases when a single question is terminated with multiple question marks or when a URL is incorrectly terminated at the `?` by the [NLTK](http://www.nltk.org/) tokenizer. Q-density also misses questions if they are not terminated by `?`. We, however, found only a few instances of these cases in our manual analysis.

We chose to use the seemingly simplistic approach rather than more sophisticated approaches such as regular expressions or syntactic parse trees because, unlike traditional natural language, messages contained in code reviews tend to be informal and, sometimes, fragmented. Furthermore, the notion of a question in code review messages tends to go beyond the message itself, requiring additional context such as the line of source code that the sentence in a message is associated with.

The number of questions is likely to be positively correlated with the size of the message. We accounted for this likelihood by expressing the metric as inquisitiveness per sentence in the message. We used [Stanford CoreNLP](https://github.com/stanfordnlp/CoreNLP) to split a message into sentences to count the number of sentences.

### &#9733; Propositional Density

The propositional density metric (often referred to as p-density) is a socio-linguistic measure of the number of assertions in a sentence. For example, Chomsky's famous sentence "<em>colorless green ideas sleep furiously</em><sup> <b>[`[18]`](#f18)</b></sup>" makes two assertions: `(1)` colorless green ideas sleep, and `(2)` they do it furiously.

Part-of-speech tags and word order are used to determine likely propositions, and  a series of rules is applied to determine how many propositions are expressed in a sentence<sup> <b>[`[19]`](#f19)</b></sup>}. After propositions have been identified, p-density is simply the ratio of the number of expressed propositions in a sentence to the number of words in that sentence.

| <b>Sentence</b>                                         | <b>Yngve</b> | <b>Frazier</b> | <b>P-density</b> |
|:--------------------------------------------------------|:------------:|:--------------:|:----------------:|
| This CL will add a new H264 codec to the SDP negotiation when H264 high profile is supported.        | 2.056        | 0.722          | 0.278            |
| There is a 3.9% decrease in initial load time observed. | 1.500        | 0.750          | 0.200            |
| fixed as spec says                                      | 0.750        | 1.500          | 0.750            |
| lgtm then                                               | 0.500        | 1.750          | 0.500            |

Although sentence length can serve as a proxy for syntactic complexity, we chose to use more sophisticated metrics because these metrics take the structure of the sentence into consideration. We did, however, assess the correlation between our complexity metrics, aggregated at the message level, and message length, expressed as number of words. We found a statistically significant (`p-value < 0.01`) positive correlation (`Spearman's ρ = 0.69`) between Yngve score and message length. We normalized the Yngve score metric using message length to account for this correlation. The other two syntactic complexity metrics, Frazier score and propositional density, were not significantly correlated with message length in our data.

---
## &#9658; Sociolinguistic

### &#9733; Sentiment

Conversations about the security of a software system tend to have a non-neutral sentiment<sup> <b>[`[6]`](#f6)</b></sup>. The <em>sentiment</em> group of metrics is an attempt to capture the sentiment associated with code review messages. Each of the sentiment metrics is calculated as the proportion of sentences in a code review message exhibiting that sentiment. We used proportion of sentences, rather than the actual number of sentences, to control for message size.

We used the sentiment analysis model<sup> <b>[`[7]`](#f7)</b></sup> from the [Stanford CoreNLP](https://github.com/stanfordnlp/CoreNLP) to identify the sentiment expressed in sentences. The model uses information about words and their relationships to classify sentences into one of five sentiment classes: very positive, positive, neutral, negative, and very negative. In our study, we merge very negative and negative into a single negative class and very positive and positive into a single positive class. Furthermore, we do not consider the neutral sentiment in the analysis of the sentiment metrics. In effect, we only consider the positivity (proportion of positive sentiment sentences) and negativity (proportion of the negative sentiment sentences) in the analysis.

### &#9733; Formality

<em>Forthcoming...</em>

### &#9733; Politeness

<em>Forthcoming...</em>

### &#9749; Footnotes

&#128195; <a name="f1">`[1]`</a> [Roark, B., Mitchell, M., Hosom, J. P., Hollingshead, K., & Kaye, J. (2011). Spoken language derived measures for detecting mild cognitive impairment. IEEE transactions on audio, speech, and language processing, 19(7), 2081-2090.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3244269/pdf/nihms337885.pdf)

&#128195; <a name="f2">`[2]`</a> [Roark, B., Mitchell, M., & Hollingshead, K. (2007, June). Syntactic complexity measures for detecting mild cognitive impairment. In Proceedings of the Workshop on BioNLP 2007: Biological, Translational, and Clinical Language Processing (pp. 1-8). Association for Computational Linguistics.](https://ohsu.edu/xd/research/centers-institutes/orcatech/academic/upload/Syntactic-complexity-measures-for-detecting-Mild-Cognitive-Impairment.pdf)

&#128195; <a name="f3">`[3]`</a> [Roark, B., Hosom, J. P., Mitchell, M., & Kaye, J. A. (2007). Automatically derived spoken language markers for detecting mild cognitive impairment.](http://www.cslu.ogi.edu/people/hosom/pubs/roark_ICTA07-alzheimers_2007.pdf)

&#128195; <a name="f4">`[4]`</a> [Brown, C., Snodgrass, T., Kemper, S. J., Herman, R., & Covington, M. A. (2008). Automatic measurement of propositional idea density from part-of-speech tagging. Behavior research methods, 40(2), 540-545.](http://ai1.ai.uga.edu/caspr/BrownSnodgrassKemperHermanCovington2008.pdf)

&#128195; <a name="f5">`[5]`</a> [Salton, G., Buckley, C.: Term-weighting approaches in automatic text retrieval. Information Processing & Management 24(5), 513–523 (1988)](http://www.sciencedirect.com/science/article/pii/0306457388900210)

&#128195; <a name="f6">`[6]`</a> [Pletea, D., Vasilescu, B., Serebrenik, A.: Security and emotion: Sentiment analysis of security discussions on github. In: Proceedings of the 11th Working Conference on Mining Software Repositories. pp. 348–351. MSR 2014, ACM, New York, NY (2014)](http://dl.acm.org/citation.cfm?id=2597117)

&#128195; <a name="f7">`[7]`</a> [Socher, R., Perelygin, A., Wu, J.Y., Chuang, J., Manning, C.D., Ng, A.Y., Potts, C.: Recursive Deep Models for Semantic Compositionality Over a Sentiment Treebank. In: Proceedings of the 2013 Conference on Empirical Methods in Natural Language Processing. Association for Computational Linguistics (October 2013)](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.383.1327&rep=rep1&type=pdf)

&#128195; <a name="f8">`[8]`</a> [Yngve, V.H.: A model and an hypothesis for language structure. vol. 104, pp. 444–466. American Philosophical Society (1960)](http://www.jstor.org/stable/985230)

&#128195; <a name="f9">`[9]`</a> [Sweller, J., Chandler, P.: Evidence for cognitive load theory. Cognition and instruction 8(4), 351–362 (1991)](http://www.tandfonline.com/doi/abs/10.1207/s1532690xci0804_5)

&#128195; <a name="f10">`[10]`</a> [Mayer, R.E., Moreno, R.: Nine ways to reduce cognitive load in multimedia learning. Educational psychologist 38(1), 43–52 (2003)](http://www.tandfonline.com/doi/abs/10.1207/S15326985EP3801_6)

&#128195; <a name="f11">`[11]`</a> [Miller, G.: Human memory and the storage of information. IRE Transactions on Information Theory 2(3), 129–137 (1956)](http://ieeexplore.ieee.org/abstract/document/1056815/)

&#128195; <a name="f12">`[12]`</a> [Baddeley, A.: Recent developments in working memory. Current opinion in neurobiology
8(2), 234–238 (1998)](http://www.sciencedirect.com/science/article/pii/S0959438898801451)

&#128195; <a name="f13">`[13]`</a> [Baddeley, A.: Working memory and language: An overview. Journal of communication
disorders 36(3), 189–208 (2003)](http://www.sciencedirect.com/science/article/pii/S0021992403000194)

&#128195; <a name="f14">`[14]`</a> [Frazier, L.: Syntactic complexity. In: Dowty, D.R., Karttunen, L., Zwicky, A.M. (eds.) Natural language parsing, pp. 129–189. Cambridge University Press (CUP) (1985)](https://scholar.google.com/scholar?hl=en&as_sdt=0,33&cluster=7140502041401728978)

&#128195; <a name="f15">`[15]`</a> [Frazier, L.: Sentence processing: A tutorial review. (1987)](http://psycnet.apa.org/index.cfm?fa=search.displayRecord&uid=1987-98557-025)

&#128195; <a name="f16">`[16]`</a> [Frazier, L.: Syntactic processing: evidence from dutch. Natural Language & Linguistic Theory 5(4), 519–559 (1987)](https://link.springer.com/article/10.1007/BF00138988)

&#128195; <a name="f17">`[17]`</a> [Frazier, L., Taft, L., Roeper, T., Clifton, C., Ehrlich, K.: Parallel structure: A source of facilitation in sentence comprehension. Memory & Cognition 12(5), 421–430 (1984)](https://link.springer.com/article/10.3758%2FBF03198303?LI=true)

&#128195; <a name="f18">`[18]`</a> [Chomsky, N.: Syntactic structures. Mouton (1957)](https://scholar.google.com/scholar?hl=en&as_sdt=0,33&cluster=8465835827695232082)

&#128195; <a name="f19">`[19]`</a> [Brown, C., Snodgrass, T., Kemper, S.J., Herman, R., Covington, M.A.: Automatic measurement of propositional idea density from part-of-speech tagging. Behavior Research Methods 40(2), 540–545 (2008)](https://link.springer.com/article/10.3758/BRM.40.2.540)

&#128195; <a name="f20">`[20]`</a> [Miller, J.F., Chapman, R.S.: The relation between age and mean length of utterance in morphemes. Journal of Speech, Language, and Hearing Research 24(2), 154–161 (1981)](http://jslhr.pubs.asha.org/article.aspx?articleid=1783746)