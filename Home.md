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

L'assureur 4 semble avoir utilisé un modèle GLM semblable au nôtre. Les prédictions de notre GLM sur la base test fournie sont proches de celle de notre concurrent. 

<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/Pred2.png" width="500">

L'assureur 6 semble avoir utilisé un modèle CART ou Random Forest pour construire ses prédictions. En effet, sur le graphique ci-dessus nous pouvons voir apparaître clairement les segments de client de notre concurrent.
## Phase 2 : Jusqu'au 20 octobre

### Construction du modèle

Lors de la seconde phase du challenge nous avons construit en plus de notre modèle GLM de départ 4 autres modèles basés sur des algorithme différent :  
* GLM Tweedie
* Random Forest
* eXtrem Gradient Boosting
* eXtra Tree

Comme nous l'avons dit précédemment chaque modèle a sa propre base d'apprentissage et de test. Cette solution a été adoptée afin de décorréler nos modèles entre eux afin de les mélanger par la suite.  
Le mélange de modèle a été construit via un GLM, nous représentons sur le schéma suivant la part attribuée à chaque modèle dans le modèle global.

<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/MODELE.jpg" width="500">

### Comparaison avec les prédictions du GLM

Nous représentons ci-dessous une comparaison entre le modèle GLM soumis lors de la phase 1 et le modèle mélange soumis lors de la phase 2.  
Notre modèle mélange vient compresser nos prédictions qui ne sont plus désormais comprises entre 18 et 240 contrairement au GLM entre 7 et 400.

* DGH : Modèle GLM
* PP_pred_blend : Modèle Blend
<img src="https://github.com/PricingDHG/PricingGame/blob/master/10-IMG/Pred3.png" width="500">
