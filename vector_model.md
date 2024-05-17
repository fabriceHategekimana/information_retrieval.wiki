The <b><i>vector model</b></i> represents documents and queries as vectors. The dimensionality of each vector is fixed, so that we can compare similarity of each document $d_{j}$ and each query $q_{l}$ based on the <b><i>cosine of the angle</b></i> between two vectors that represent them. It is expressed according to following rules
\begin{equation}
sim(d_{j},q_{l})=\frac{\langle\vec{d_{j}},\vec{q_{l}}\rangle}{||\vec{d_{j}}||\cdot||\vec{q_{l}}||}.
\end{equation}
