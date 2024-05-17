

```yaml
Key : frequency
Term frequency
Rule: 
tf : 
    - nom: term frequency
    - intuition: appearance corr. Rpz in document
    - equation: freq/nb_max in a document

idf:
    - nom: inverse document frequency
    - intuition :
    - equation : log(N/ni) = log(max_doc/apparition_doc)

tf-idf:
    - nom: weightening scheme
    - intuition: combinaison
    - equation: tf * idf
```

Term frequency: le nombre de fois qu'un terme apparaît dans un document sur le nombre de terme total du document.


