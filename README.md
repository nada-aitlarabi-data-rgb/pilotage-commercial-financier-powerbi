# Pilotage Commercial & Financier (S1)

Tableau de bord décisionnel sous *Power BI* (Power Query, modélisation relationnelle, DAX) couvrant le pilotage commercial, l'encaissement, les dépenses et la liquidité sur la période *Janvier – Juin*.

## Synthèse exécutive
* *CA Net :* 124,01 MDH
* *CA Encaissé :* 92,58 MDH
* *Dépenses engagées :* 100,27 MDH
* *Trésorerie nette :* -7,68 MDH (liée à *31,43 MDH* restant à recouvrer)
* *Indicateurs clés :* 12K recettes actives, panier moyen de *8,27 KDH, taux d'annulation de **20 %, objectif 6 mois de **21 616 314* (taux d'atteinte global *573,68 %* — objectifs 6 mois sous-estimés, à recalibrer pour S2).

## Architecture du rapport
* *Menu / Accueil :* portail de navigation avec identité visuelle (or mat #C9A227, ardoise/noir, blanc) et filigrane.
* *Dashboard :* vue consolidée des KPIs financiers, trésorerie et suivi des objectifs.
* *Analyse par Produit :* performance par catégorie/référence, concentration marché (Maison connectée 17,99 %, Ordinateurs 16,45 %, pic en avril) et classement Top/Flop.
* *Analyse par Commercial :* suivi de la performance individuelle et atteinte des objectifs.
* *À propos / Méthode :*
  * Source des données : Données synthétiques S1
  * Modélisation : Faits (Recettes, Depenses) reliées en 1:* aux Dimensions (*Calendrier*, Produits, Clients, Commerciaux) + table MESURES
  * DAX : SUMX, DIVIDE, séparation solde comptable / trésorerie réelle, mise en forme conditionnelle
  * Limite : Distribution uniforme, objectifs à recalibrer

## Recommandations prioritaires
* Accélérer le recouvrement des *31,43 MDH* en cours pour résorber le déficit de trésorerie.
* Auditer les causes du taux d'annulation (*20 %*) et harmoniser les seuils de mise en forme conditionnelle avant diffusion finale.
* *Produits :* capitaliser sur *Lampe N2, **Montre E1* et *Laptop B1* ; revoir le prix/stock du Flop 5 (*Lampe T1, **Écran P1, **Caméra C2*).
