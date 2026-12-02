---
outline: deep
---
# La recherche dichotomique

La recherche dichotomique est une manière efficace et rapide de rechercher un élément dans une structure de données **triée** (pour nous, ce sera un tableau trié). Elle s'inspire de la recherche d'un mot dans un dictionnaire d'où son nom.

En effet, jusqu'à maintenant vous aviez peut-être l'habitude de parcourir un tableau du début jusqu'à ce que vous trouviez la valeur, et parfois jusqu'à la dernière case du tableau. Cette méthode est une recherche séquentielle, facile à écrire et à mettre en œuvre, mais n'est efficace en matière de temps d'exécution que si le tableau parcouru est très petit.

## Fonctionnement

- On dispose d’un tableau trié de valeur, et nous cherchons à déterminer si la valeur est présente dans le tableau.

- Pour cela, nous procédons par dichotomie :
    - Nous regardons l’élément qui se trouve au milieu du tableau et nous le comparons avec la valeur recherchée.
        - S’ils sont égaux alors nous avons trouvé la valeur. 
        - Si la valeur est inférieure, alors nous poursuivons la recherche dans la première moitié du tableau.
        - Si la valeur est supérieure, alors nous poursuivons la recherche dans la deuxième moitié du tableau.

- On exécute l’étape précédente tant que nous n’avons pas trouvé la valeur ou qu’il n’y a plus aucun élément dans le tableau.

Voici un exemple :
![Valeur recherchée](/images/recherche_dicho1.png)


**Première recherche**
![Comparaison milieu](/images/recherche_dicho2.png)


**Deuxième recherche**
![Comparaison moitié de droite](/images/recherche_dicho3.png)


**Troisième recherche**
![valeur trouvée](/images/recherche_dicho4.png)


### Démonstration
Téléchargez la solution : [S14C1-ExempleOptimisationRechDicho](https://github.com/imane-mez/14B-POO-A26-Exercices/blob/main/bloc3/D%C3%A9mo/Cours%2027/ExempleOptimisationRechDicho.zip)

:::