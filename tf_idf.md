The <b><i>tf-idf</b></i> is a weight used in information retrieval and text mining. This weight is a statistical measure used to evaluate how important a word is for a document in a collection or corpus. The importance increases proportionally to the number of times a word appears in the document but is offset by the frequency of the word in the corpus. Variations of the <b><i>tf-idf</b></i>  weighting scheme are often used by search engines as a central tool in scoring and ranking a documents relevance given a user query.
Next, we extract the most informative words from documents based on the <b><i>term frequency-inverse documents frequency </i></b>(tf-idf) weighting scheme.
Using the <b><i>term frequency</b></i> $tf_{ij}$ and the <b><i>inverse document frequency</b></i>  $idf_{i}$ as described above, we obtain the most used term-weighting scheme in text
retrieval defned as
\begin{equation}
w_{ij}= tf_{ij} \cdot idf_{i}.
\end{equation}
