# Binary independance retrieval

[test](test)
 
Dépend de bayes 

![images/bir_formula.png](images/bir_formula.png)

Se renseigner à nouveau sur la loi de Bayes.

être malade: 1/100
fiabilité: 99/100

M: être malade
T: test

| M | T | res |   |
|---|---|-----|---|
| v | v | v   |   |
| v | f | f   |   |
| f | v | f   |   |
| f | f | v   |   |

![proba](images/diagrams/arbre_de_proba.png)

                   p(H)*p(a)*p(a|H) 
P(a|H) = -------------------------------------------
         p(H)*p(a)*p(a|H) + p(not H)*p(a)*p(a|not H)
		 

                p(a|H) 
P(a|H) = ----------------------
           p(a|H) + p(a|not H)
	
########################################

               p(H)p(E|H)
p(H|E) = ------------------------------
		 p(H)p(E|H) + P(not H)p(E|not H)
					 
[exercice_BRI](exercice_BRI)

prod(dj, q)/norm(d)*norm(q)


C'est quoi le nombre de term d'index ?
probabilité de pertinance

[odd_ratio](odd_ratio)
