<b><i>Tag clouds</b></i> are visual representation of words (tags) in documents (websites). Tags will be represented by different font size based on the importance of each word (frequency). More important words appear larger in the visual representation. Generally tags are listed in alphabetical order.
The importance of a word is given by its popularity (frequency).
To compute the font size $s_{i}$ for a word $i$, we will use the formula
\begin{equation}
s_{i}= f_{max} \cdot \frac{t_{i}-t_{min}}{t_{max}-t_{min}},
\end{equation}
where $f_{max}$ is the maximum font size, $t_{i}$ is the word count, $t_{min}$ is the minimum count, and $t_{max}$ is the maximum count.
