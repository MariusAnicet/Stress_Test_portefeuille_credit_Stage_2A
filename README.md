# Stress-tests de portefeuille de crédit face à des chocs macro-économiques

Rapport de stage d'application 2A – ENSAI, année académique 2025/2026.

| | |
|---|---|
| **Auteur** | YABOYA Anicet Marius |
| **Organisme d'accueil** |  Direction Risques, Conformité et Contrôle permanent, service Risques de Crédits |



## Sujet du rapport

Dans le cadre du Pilier 2 de Bâle et de l'ICAAP, une banque doit réaliser chaque année des stress-tests. La norme IFRS 9 impose en parallèle des PD *forward-looking* pour le calcul des provisions. Le stage porte sur le portefeuille **Leverage Finance (LF)** : des entreprises fortement endettées (ratio de levier BCE > 4x, ou > 6x pour les *Highly Leveraged Transactions*, HLT). L'étude poursuit deux objectifs :

1. **Analyse de sensibilité** du portefeuille LF sur 5 ans, à partir d'hypothèses de croissance, via les indicateurs RAF (RWA du portefeuille / RWA de la banque) et le stock de HLT.
2. **Projection des taux de défaut (PiT) et des matrices de migration** des notations sous différents scénarios macro-économiques.

## Plan du rapport

| Section | Contenu |
|---|---|
| Remerciements, sigles, listes des tableaux et figures | Pages liminaires |
| Résumé / Abstract | Synthèse en français et en anglais |
| **1. Introduction** | Contexte (IFRS 9, ECL, PD *forward-looking*), objectifs et démarche |
| **2. Environnement du stage** | Présentation de la BPGO et du service, définitions : stress-test, Leverage Finance, ratio de levier BCE |
| **3. Données et méthodologie** | Données trimestrielles 2019 T4 – 2026 T1 (7 classes de notation), analyse de sensibilité RAF / HLT, calcul des taux de défaut à structure constante, matrices de migration, modèle de Merton-Vasicek (ASRF) et son extension au risque de migration |
| **4. Calibrage des paramètres** | Seuils de migration et corrélations (formules réglementaires Bâle II), reconstitution des facteurs systémiques historiques par cohorte, définition de la variable de « sévérité » liée à la croissance du PIB |
| **5. Résultats et discussions** | Trois scénarios (central, optimiste, pessimiste) sur 3 ans ; projection des taux de défaut, passage au PD PiT par note, projection des matrices de migration ; discussion et limites |
| **6. Conclusion** | Bilan et perspectives |
| Bibliographie, Annexes | Références, organigramme de la BPGO, tableaux de migrations, seuils, paramètres de projection |

## Méthodologie en bref

- **Modèle** : Merton-Vasicek à un facteur (*Asymptotic Single Risk Factor*). Le défaut survient lorsque la valeur de l'actif `A = √ρ·Y + √(1−ρ)·ε` passe sous un seuil calibré sur la PD moyenne de cycle ; le modèle est étendu aux migrations via des taux de migration cumulés.
- **Calibrage** : corrélations selon la formule Bâle II (corporate), facteur systémique historique par minimisation d'une distance pondérée par la structure du portefeuille.
- **Sévérité** : variable synthétique entre 0 et 1, construite sur la croissance du PIB français (stress-tests) ou sur plusieurs variables macro (IFRS 9), car l'historique est trop court pour une régression économétrique robuste.
- **Projection** : sévérité → taux de défaut projeté (transformation logistique) → PD par note → matrices de migration.

## Principaux résultats et limites

- Les PD stressées du scénario pessimiste sont nettement supérieures aux PD TTC, avec une **réaction non linéaire** aux dégradations du PIB : le portefeuille LF est structurellement vulnérable aux retournements conjoncturels.
- La matrice projetée (scénario central, T1 2027) montre une structure globalement stable avec une légère hausse des migrations vers des notes plus risquées.
- **Limites** : historique de seulement 6 arrêtés trimestriels, facteur de risque unique (PIB), granularité insuffisante du portefeuille, biais lié à la période COVID.
- **Pistes** : modèle multi-facteurs (chômage, inflation…), segmentation plus fine, neutralisation ou pondération de la période COVID, backtesting lorsque l'historique s'étoffera.

## Mots-clés

Stress-test, ICAAP, IFRS 9, ECL, PD *forward-looking*, Point-in-Time, Through-the-Cycle, matrices de migration, Merton-Vasicek (ASRF), Leverage Finance, RAF, RWA.
