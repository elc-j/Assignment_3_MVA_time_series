# Assignment 3 – ML for TS

Dans ce dossier, installer les dépendances puis ouvrir le notebook.

~~~bash
uv sync
uv run jupyter lab
~~~

Ouvrir **Assignment_3_MVA.ipynb**, sélectionner le noyau Python de l'environnement du projet et exécuter toutes les cellules. La calibration DTMF peut prendre quelques dizaines de secondes. Les figures PDF sont enregistrées dans le dossier **figures/**.

Le notebook charge les données locales. Les étiquettes de test ont servi à vérifier les deux séquences après le décodage. Le réglage utilise uniquement les données d'entraînement.

## Rapport

Compléter les noms et adresses dans **report.tex**. Compiler avec pdfLaTeX deux fois pour actualiser les renvois aux figures. Sur Overleaf, sélectionner **report.tex** comme document principal. Renommer le PDF et le notebook selon la consigne de dépôt.

## Données cartographiques et météorologiques

Les deux CSV de Molène contiennent les mesures de température horaires en kelvins et les coordonnées des stations extraites avec le chargeur load_molene_meteo_dataset de loadmydata 0.0.11. [Données Molène sur data.gouv.fr](https://www.data.gouv.fr/fr/datasets/projections-climatiques-sur-la-zone-large-molene-sur-un-mois/)

Le contour des côtes est un extrait régional de Natural Earth à l'échelle 1:10 millions. [Natural Earth Coastline](https://www.naturalearthdata.com/downloads/10m-physical-vectors/10m-coastline/)
