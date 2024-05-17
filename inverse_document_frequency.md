The inverse document frequency $idf_{i}$ is a measure of the general importance of the term $t_{i}$ in the whole corpus. It is obtained by dividing the number of all documents by the number of documents containing the term  $t_{i}$, and then taking the logarithm of that quotient as

![idf](images/idf.png)

\begin{equation}
idf_{i}= \log \frac{N}{n_{i}},
\end{equation}

where $N$ is the total number of documents, and $n_{i}$ is the number of documents in which the term $t_{i}$ appears.

Using the term frequency $tf_{ij}$ and the inverse document frequency  $idf_{i}$ as described above, we obtain the most used term-weighting scheme in text retrieval defned as

![tf_idf](images/tf_idf.png)

\begin{equation}
w_{ij}= tf_{ij} \cdot idf_{i}.
\end{equation}

A high weight $w_{ij}$ is reached by a high frequency of the term $t_{i}$ in the document $d_{j}$ and a low frequency of the term $t_{i}$ in the whole collection of documents. Hence, the weights will tend to filter out common terms that appear in many documents in the collection.
