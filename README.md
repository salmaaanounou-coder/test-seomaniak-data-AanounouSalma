Prédiction de la conversion marketing (`RandomForestClassifier`)
1- la problématique 
Problème abordé Nous disposons d’un échantillon de données 
constitué de 8 000 prospects issus de campagnes marketing digitales. 

2- l'objectif
L'idée est de prédire, à partir du profil et du comportement de chaque visiteur, s'il va convertir ou pas. Cette prédiction permet à l’équipe marketing de se concentrer sur les prospects les plus prometteurs et d’optimiser l’allocation du budget publicitaire.
3. Résultats
Le modèle calcule la probabilité de conversion de chaque prospect et détermine les leviers comportementaux et de fidélité les plus déterminants dans sa décision.
- Ces résultats permettent en pratique de cibler au premier plan les profils les plus acheteurs et de réorienter les investissements vers les canaux les plus performants.

4. Métriques
L’évaluation du modèle sur le jeu de test, qui représente 20 % des données, se fait à partir des indicateurs suivants :
- Exactitude : 0,8769, ce qui reflète la proportion globale de prédictions correctes.
- F1‑score et rapport de classification : 0.9344, ce qui montre un bon équilibre entre précision et rappel pour la détection des conversions.

5. Limites
Risque de corrélation entre variables: certaines variables du dataset, notamment `ConversionRate`, doivent être interprétées avec précaution pour éviter tout (data leakage) en production.
- Dépendance aux données historiques : à chaque évolution des canaux marketing, des offres ou du comportement des utilisateurs, il faut réentraîner le modèle régulièrement.
- Validation métier : les tests terrain, comme les A/B testing par exemple, doivent compléter les performances statistiques pour mesurer le gain réel sur le chiffre d’affaires et le coût d’acquisition.
