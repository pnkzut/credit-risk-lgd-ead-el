# Modélisation LGD, EAD / CCF & Calcul de l'Expected Loss (EL)

Projet complet de modélisation du risque de crédit sous Python selon les standards bancaires (**Bâle III / IFRS 9**), réalisé sur le jeu de données réel *Lending Club* (**2 260 668 prêts**, dont **261 686 défauts clos** isolés pour l'estimation des pertes).

Ce projet complète le modèle de **Probabilité de Défaut (PD)** disponible sur [credit-risk-pd-model](https://github.com/pnkzut/credit-risk-pd-model) afin de couvrir l'intégralité de la formule réglementaire :

$$\text{Expected Loss (EL)} = \text{PD} \times \text{LGD} \times \text{EAD}$$

## Objectifs du projet
- Isoler les défauts  (`Charged Off` et `Default`) et calculer les cibles réglementaires **EAD**, **CCF** et **LGD nette** (après frais de recouvrement).
- Entraîner et évaluer deux modèles de régression pour prédire le **CCF** et la **LGD** à partir des caractéristiques connues à l'octroi.
- Agréger les prédictions sur un portefeuille de test pour estimer la **Perte Totale en dollars** et simuler l'**Expected Loss (EL)**.

## Méthodologie
1. **Définition réglementaire des cibles :**
   - `EAD` = Capital prêté (`loan_amnt`) − Capital déjà remboursé (`total_rec_prncp`).
   - `CCF` = `EAD` / `loan_amnt` (borné entre 0 et 1).
   - `LGD` = 1 − (`recoveries` − `collection_recovery_fee`) / `EAD` (borné entre 0 et 1).
2. **Préparation des données :** Traitement des 62 valeurs manquantes de `dti` par la médiane, encodage ordinal de `grade` (A à G), extraction numérique de `term` et *One-Hot Encoding* de `home_ownership` et `purpose`.
3. **Validation sans fuite de données :** Séparation stricte **Train (80 % — 209 332 prêts) / Test (20 % — 52 334 prêts)**.
4. **Modélisation :** Régressions linéaires sur le CCF et la LGD, puis évaluation de la calibration financière globale.

## Résultats obtenus (sur 52 334 défauts en jeu de Test)
| Indicateur | Valeur réelle | Valeur prédite |
| :--- | :---: | :---: |
| **CCF moyen** | 69,95 % | 69,81 % |
| **LGD moyenne** | 91,13 % | 91,13 % |
| **EAD Totale** | 585 019 176 $ | 584 406 572 $ |
| **Perte Totale (EAD × LGD)** | 533 796 822 $ | 532 602 011 $ |

- **Écart d'estimation global sur la perte totale : -0,22 %**
- **Taux de récupération** : 32,45 % de perte totale (`LGD = 100 %`) et 67,55 % avec au moins une récupération partielle (LGD moyenne de 86,88 % sur ce sous-groupe).

## Simulation de l'Expected Loss (EL)
En combinant la **PD moyenne de 8,07 %** (issue du projet *Home Credit*) avec les prédictions moyennes de ce modèle :
- **Taux de Perte Attendue (`PD × LGD`)** : **7,35 %**
- **EL moyenne par prêt** : **821,23 $**
- **EL Totale (52 334 prêts)** : **42 978 015 $**

## Visualisations
![Bilan LGD EAD EL](bilan_lgd_ead_el.png)

## Technologies utilisées
- **Python** (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)
- **Jupyter Notebook** (VS Code)
