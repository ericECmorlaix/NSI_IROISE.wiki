# ``Titre : Numération et calculs
- **Activité de recherche** : recherche rapide sur Internet de **3** différents systèmes de numération de façon individuelle

  exemples : <br/>
[Un condensé de pratiques](http://maths.spip.ac-rouen.fr/IMG/pdf/semaine_des_maths_2014.pdf)<br/>
[Les différents systèmes](http://www.maths-rometus.org/mathematiques/maths-et-nombres/histoire-de-la-numeration.asp#id1120)<br/>
[La numérisation de l'information](http://info.blaisepascal.fr/isn-information-numerique)<br/>
IL s'agit de mettre en évidence la notion de l'écriture simplifiée dans une base B (exemple de symboles autres que les chiffres au fil des civilisations : maya, mesopotamien, romain, décimal, chinois... <br/>
Il faut arriver à les faire réfléchir sur la *numération de position* et la *numération additive*<br/>

- **Activité débranchée** : Problématique : "comment calculez vous ?"
  
__Partie 1__ : petit exposé sur les méthodes de codage trouvées et synthèse sous forme de carte heuristique. 
Retour sur le codage en général dans une base B et son expression simplifiée.<br/>
__Partie 2__ : le codage en base 2 "principe des cartes 4 blanches à retourner" (découverte des valeurs de chacune des cartes et de leur disposition ordonnée, les puissances de 2..., recherche de la valeur sous forme de cartes de la valeur 13 par exemple, réflexion sur la méthode pour y arriver -> méthode soustractive)<br/>

- **Activité 2** : Problématique  : " Une machine doit faire un calcul élémentaire, comment réalise-t-elle cette opération ? " <br/>
Sous jupyter, nous sommes sous interpreteur python et nous allons pas à pas comprendre comment est réalisée l'opération suivante :   * 23 + 56 (le résultat affiché est 79)<br/>
<u>Premier temps :</u> les nombres entiers naturels <br/>
  * Etude de la numération binaire, nous limiterons le codage sur 8 bits, principe de la conversion d'un entier de la base 10 vers la base 2 en spécifiant les différentes étapes (soit les divisions successives, soit à l'aide des puissances de 2). Nous pouvons envisager de produire de petits algorithmes (se servir des exemples ([algorithme universel de passage dans une base ](https://openclassrooms.com/fr/courses/1155761-du-decimal-au-binaire)) adaptés aux deux méthodes précitées. Nous avons un support d'activités à, l'adresse : [activités débranchées et algorithmes de conversion](http://culturemath.ens.fr/content/tour-de-magie-binaire).<br/>
* Cela se corse : opération d'addition binaire. Après avoir codé le 23 -> (00010111) et 56 -> (00111000), il s'agit de les additionner et apprentissage de l'addition binaire (00010111)+(00111000)=(01001111)

<u>Second temps :</u> les entiers relatifs, justification du fait qu'un calculateur ne peut effectuer de soustraction <br/>
Le codage se fera sur  8 bits dont un bit de signe, algorithme prenant en compte la recherche de l'opposé du nombre positif en générant le complément restreint (CR = Complément à 1) puis l'addition de la valeur 1 pour obtenir le complément à 2
Méthode Si X = 00111101, on peut écrire que X + CR(X) = 2<sup>8</sup>-1, après manipulation de formule, on trouve que le complément vrai (CV -> Complément à 2) = 2<sup>8</sup>-X
  * Cela se corse : opération d'addition binaire. Après avoir codé le 23 -> (00010111) et 56 -> (00111000), il s'agit de les additionner et apprentissage de l'addition binaire (00010111)+(00111000)=(01001111) -> opérateur arithmetique logique "OU" noté `|` qui va prendre chaque bit (on peut dresser la table de vérité du OU). Cela se corse si nous avons une opération plus complexe -> Si nous avions à effectuer l'opération 23+56+25 (que faire ds retenues ?). L'opérateur "OU" et son application en python dans les structures conditionnelles (x>1)or(x<10) -> réponse False ou True.
  * Vient ensuite le temps de la multiplication binaire -> opérateur "ET". Nous partons d'un exemple simple (3 x 2) -> 0011 * 0010 = 0110 (on peut dresser la table de vérité du ET). L'opérateur "ET" et son application en python dans les structures conditionnelles (x>=1)and(x<10) -> réponse False ou True. Le cas de la multiplication par 2 fait l'objet d'une petite recherche entre pairs -> extension multiplication par une puissance de 2. On peut envisager d'étendre à la division d'une valeur binaire par une puissance de 2. Extension à l'algorithme permettant de multiplier deux nombres binaires (décalages)
  * L'opérateur "non" en python (not True -> False)
- **Activité 3** : La base 16 et son application écriture des entiers, adaptation de l'algorithme de conversion (int('0x00A2',16), hex(34) en python). Codage des nombres en binaire -> table ASCII
- **Activité 4** : Les nombres négatifs : complément à 2 (application des opérateurs précédents)



