# Titre : Numération et calculs
***
## Lien au référentiel :
- Représentation des données : valeurs et types de base
    -
- Représentation des données : types construits
    -
- Point historique quant à la numération
- Langage et programmation 
***
## Situation pédagogique :

 Début d'année de première, au préalable les élèves auront pris en main l'environnement interactif des Jupyter Notebook afin d'être capable à minima :
- de créer ses propres notes de cours et de rendre compte dans ce format (Markdown) ;
    > A partir d'une série de bloc-notes les élèves découvrent (ou redécouvrent) le fonctionnement d'un environnement Jupyter en local (Anaconda) et distant (JupyterHub et/ou Microsoft Azure Notebook ou Google Colaboratory) et l'appliquent à la rédaction de compte-rendus personnels d'activité.
- d'y exécuter des scripts en programmation Python3 basique :
    > Rappels synthétiques des notions de programmation en Python3 (d'algorithmie) normalement vu en classe de seconde (Séquences d'instructions, variable, entrée (input()), sortie (print()), alternative (if…: elif…: else…:), boucle (for et while), fonction, liste…).

##### Durée estimée de 3 à 5 heures selon les besoins...   
***
## **<u>Activité 0 : Que sais-je en numération ? :</u>** 
 Avant la fin d'une séance de la séquence préalable, réalisation d'un état des lieu de ce que sait le groupe en terme de numération par un questionnement :
- Savez-vous compter ?
- Si oui, expliquez moi (comme si vous deviez le faire à un enfant qui ne le sait pas…)(notion d'algorithme) ?
    > L'objectif est de se rappeler le système de numération décimal, son fonctionnement en position, et de faire émerger un peu de vocabulaire: chiffre, nombre, unité, rang, base, coefficient, puissance… 
- Connaissez-vous d'autres systèmes ? As-t'on toujours compté comme ça (en base 10) ?
    > Initiation d'une carte mentale partagée (Mindomo) pour collecter les réponses et lancement de l'activité suivante de recherche pour l'enrichir...
  
***
## **<u>Activité 1 : Recherche :</u>** recherche rapide sur Internet de quelques différents systèmes de numération de façon individuelle

  A partir des exemples proposés suivants les élèves mènent leurs recherches afin de pouvoir exposer rapidement (défi de 180s) un système de numération à la classe  :
- [Un condensé de pratiques](http://maths.spip.ac-rouen.fr/IMG/pdf/semaine_des_maths_2014.pdf) ;
- [Les différents systèmes](http://www.maths-rometus.org/mathematiques/maths-et-nombres/histoire-de-la--numeration.asp#id1120) ;
- [La numérisation de l'information](http://info.blaisepascal.fr/isn-information-numerique).
> Cette activité initiée en classe sera à finaliser en dehors pour la prochaine séance.

> On veillera à répartir les thèmes de recherches de sorte à couvrir un maximum de systèmes différents et à raison de deux deux systèmes par élèves.

> Il s'agit de mettre en évidence la notion de l'écriture simplifiée dans une base B (exemple de symboles autres que les chiffres au fil des civilisations : maya, mesopotamien, romain, décimal, chinois…

> Il faut arriver à les faire réfléchir sur la *numération de position* et la *numération additive*
***
## **<u>Activité 2 débranchée </u>** : Problématique : "comment calculez vous ?"
- petit exposé sur les méthodes de codage trouvées et synthèse sous forme de carte heuristique ;
- retour sur le codage en général dans une base B et établissement de son expression simplifiée ;
- le codage en base 2 "principe des cartes 5 blanches à retourner" (découverte des valeurs de chacune des cartes et de leur disposition ordonnée, les puissances de 2..., recherche de la valeur sous forme de cartes de la valeur 13 par exemple

- réflexion sur la méthode pour y arriver -> méthode soustractive. Ecrire l'algorithme.
- réflexion sur un autre méthode -> méthode par divisions entières successives. Ecrire l'algorithme. 
***
## **<u>Activité 3 branchée : </u> découverte du codage en binaire et de l'addition binaire** :
- Implémenter un convertisseur décimal -> binaire en binôme chacun selon une des méthodes, vérifier que chacun de vos script produit le même résultat la méthode python bin() produit.
- 
Problématique  : " Une machine doit faire un calcul élémentaire, comment réalise-t-elle cette opération ? " <br/><br/>
Sous jupyter, nous sommes sous interpreteur python et nous allons pas à pas comprendre comment est réalisée l'opération suivante :   * 23 + 56 (le résultat affiché est 79)<br/>
  * <i>Premier temps :</i> les nombres entiers naturels <br/>
    * Etude de la numération binaire, nous limiterons le codage sur 8 bits, principe de la conversion d'un entier de la base 10 vers la base 2 en spécifiant les différentes étapes (soit les divisions successives, soit à l'aide des puissances de 2). Nous pouvons envisager de produire de petits algorithmes (se servir des exemples ([algorithme universel de passage dans une base ](https://openclassrooms.com/fr/courses/1155761-du-decimal-au-binaire)) adaptés aux deux méthodes précitées. Nous avons un support d'activités à, l'adresse : [activités débranchées et algorithmes de conversion](http://culturemath.ens.fr/content/tour-de-magie-binaire).<br/>
     * Cela se corse : <b>opération d'addition binaire</b>. Après avoir codé le 23 -> (00010111) et 56 -> (00111000), il s'agit de les additionner et apprentissage de l'addition binaire (00010111)+(00111000)=(01001111)

  * <i>Second temps :</i> les entiers relatifs -> Justification du fait qu'un calculateur ne peut effectuer de soustraction <br/>
    * Le codage se fera sur  8 bits dont un bit de signe, algorithme prenant en compte la recherche de l'opposé du nombre positif en générant le complément restreint (CR = Complément à 1) puis l'addition de la valeur 1 pour obtenir le complément à 2. Méthode Si X = 00111101, on peut écrire que X + CR(X) = 2<sup>8</sup>-1, après manipulation de formule, on trouve que le complément vrai (CV -> Complément à 2) = 2<sup>8</sup>-X
    * Cela se corse : opération d'addition binaire avec un nombre négatif  * 56 + (-23) (le résultat affiché est +33)<br/>. Après avoir codé 56 -> (00111000), il s'agit de coder -23 en complément à 2. Compléter l'algorithme permettant d'obtenir le complément à 2 d'un nombre négatif.<br/>
    * Comment peut on faire pour détecter une erreur de signe ?<br/>
  * <i>Troisième temps : </i>Activité débranchée :  la multiplication binaire <br/>  
    * Le cas de la multiplication par 2 fait l'objet d'une petite recherche entre pairs sur l'exemple suivant 1011 * 1101 -> étude des décalages et des additions partielles. 
    * Etude d'un algorithme sur papier pour un multiplication sur 4 bits
***  
## **<u>Activité 4  :</u> La base 16 et son application sur l'écriture des entiers** <br/>
  * Adaptation de l'algorithme de conversion (int('0x00A2',16), hex(34) en python). 
  * Codage des nombres en binaire -> table ASCII et étude du contenu d'un fichier texte en activité débranchée.<br/>
***
## **<u>Activité 5 :</u> Les nombres décimaux : notion de précision** <br/>
  * <i>Premier temps:</i> Ecriture d'un nombre décimal en base 10 (par exemple 45,23)
  * <i>Second temps:</i> Adaptation au binaire (décalages vers la droite ou la gauche), compléter l'algorithme de conversion de la partie fractionnaire sur le notebook
  * <i>Troisième temps: </i> effectuer l'opération 0.3 + 0.4, que remarquez vous ? Justifier le résultat. Si le codage se fait sur 8 bits pour la partie entière et de 3 bits pour la partie fractionnaire, quelle précision a-t-on ?
***
## **<u>Activité 6  :</u> Les nombres à virgule flottante** <br/>
  * Etude en groupe du document suivant : [formatage des nombres](https://www.iro.umontreal.ca/~monnier/1215/notes-floats.pdf)
  * Etude d'un nombre en simple précision à la norme IEEE 754 : constitution (signe, mantisse (partie entière sous-entendue), exposant -> pourquoi le décalage). Coder 15,235 en format simple précison<br/>
***
## **<u>Activité 7 :</u> La numération babylonienne** <br/>
  * Etude en groupe des documents suivants : 
    * [le principe de la numération babylonnienne](http://culturemath.ens.fr/nodeimages/images/Compter.pdf) 
    * [numération babylonnienne](https://www.dcode.fr/nombres-babyloniens)
  * Travail de codage situé sur le notebook<br/>
