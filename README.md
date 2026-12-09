# Prédiction de la conversion marketing (`RandomForestClassifier`)
1. Problème traité
Nous disposons d’un jeu de données comprenant 8 000 prospects provenant de campagnes marketing digitales. Le but est de prédire, à partir du profil et du comportement de chaque visiteur, s’il va convertir ou non. Cette prédiction aide l’équipe marketing à mettre en avant les prospects les plus prometteurs et à orienter le budget publicitaire de façon plus efficace.

2. Approche
- Exploration des données (EDA) : je vérifie la structure des données, je m’assure qu’aucune valeur manquante n’est présente, puis j’analyse les variables importantes telles que le taux de conversion, les canaux d’acquisition, et le temps passé sur le site.
- Préparation des données : je choisis les variables explicatives clés, notamment `Age`, `Gender`, `Income`, `CampaignChannel`, `CampaignType`, `AdSpend`, `ClickThroughRate`, `ConversionRate`, `WebsiteVisits`, `PagesPerVisit`, `TimeOnSite`, `SocialShares`, `EmailOpens`, `EmailClicks`, `PreviousPurchases` et `LoyaltyPoints`. Ensuite, j’encode les variables catégorielles avec `pd.get_dummies` et je divise le jeu en un train de 80 % et un test de 20 % de façon stratifiée.
- Modélisation : je entraîne un modèle `RandomForestClassifier` afin de saisir les interactions et les relations non linéaires entre les variables.

3. Résultats
- Le modèle estime la probabilité de conversion pour chaque prospect et identifie les leviers comportementaux et de fidélité les plus influents dans la prise de décision.
- En pratique, ces résultats aident à cibler d’abord les profils les plus susceptibles d’acheter et à réorienter les investissements vers les canaux les plus performants.

4. Métriques
L’évaluation du modèle sur le jeu de test, qui représente 20 % des données, se base sur les indicateurs suivants :
- Accuracy : 0.8769, ce qui reflète la proportion globale de prédictions correctes.
- F1‑score et rapport de classification : 0.9344, indiquant un bon équilibre entre précision et rappel pour la détection des conversions.

5. Limites
- Risque de variables corrélées : certaines variables du dataset, notamment `ConversionRate`, doivent être interprétées avec prudence afin de prévenir toute fuite d’information (*data leakage*) en production.
- Dépendance aux données historiques : chaque évolution des canaux marketing, des offres ou du comportement des utilisateurs impose un réentraînement régulier du modèle.
- Validation métier : les performances statistiques doivent être complétées par des tests terrain, par exemple des A/B testing, afin de mesurer le gain réel sur le chiffre d’affaires et le coût d’acquisition.
