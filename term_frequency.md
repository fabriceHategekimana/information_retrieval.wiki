The **term frequency** $tf_{ij}$ is the weight of a term $t_{i}$ in a document $d_{j}$ computed according to  

\begin{equation}
tf_{ij}= \frac{freq_{ij}}{\max\limits_{k} freq_{kj}},
\end{equation}

![term_frequency_equation](images/term_frequency_equation.png)

**Vocabulary** is a set of all unique words in a corpus.

where $freq_{ij}$ is the number of occurrences of the term $t_{i}$ in the document $d_{j}$. As a result, the most frequent term $t_{\bar{i}}$ in a document $d_{j}$ always has $tf_{\bar{i}j} = 1$.  
