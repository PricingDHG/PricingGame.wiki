# Wiki : Pricing Game

## Construction des bases de données

La base transmise par Arthur Charpentier a été découpée en deux parties : 80%, 20%. La première partie de la base (80%) sert de base d'apprentissage afin de construire nos modèle de pricing. L'autre partie de la base est utilisée comme base test servant à comparer l'intégralité des modèles construit.  
Chaque modèle est construit sur une base d'apprentissage différente en découpant la base d'apprentissage globale en 80%, 20% de façon aléatoire.  
Nous pouvons résumer notre propos via le schéma suivant : 

<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/Base.jpg" width="500">

## Phase 1 : Jusqu'au 20 septembre

### Construction du modèle

A la fin de la phase une, notre modèle était un GLM fréquence/coût moyen. Le modèle est construit via le code 01-GLM_MODELLING.

### Comparaison avec les prédictions de nos concurrents

A la fin de la première phase, deux prédictions de nos concurrents nous ont été transmises. Ci dessous une comparaison de notre modèle avec ceux de nos concurrents.

* DGH : Notre première prédiction  
* pred_c1 : Concurrent 1   
* pred_c2 : Concurrent 2 

<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/Pred1.png" width="500">

<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/Pred2.png" width="500">

## Phase 2 : Jusqu'au 20 octobre

### Construction du modèle

<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/MODELE.jpg" width="500">

### Comparaison avec les prédictions du GLM

* DGH : Modèle GLM
* PP_pred_blend : Modèle Blend
<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/Pred3.png" width="500">
