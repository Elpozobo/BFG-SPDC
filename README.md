# SPDC – Gestion opérationnelle

Application web (une seule page HTML, sans installation) : suivi du matériel, des blocs, des aptitudes NES/NEO, du suivi médical, du stock BFG, et création de fiches de plongée avec signatures et export PDF.

## Publier sur GitHub Pages
1. Créer un dépôt (privé de préférence) et y déposer `index.html` et `README.md`.
2. Réglages > Pages > Source : branche `main`, dossier `/ (root)`.
3. L'adresse s'affiche après quelques minutes.

## Version autonome (cette version)
- Les données de départ sont celles du fichier Excel d'origine, intégrées dans `index.html` (constante `SEED`).
- Les modifications sont enregistrées **uniquement dans le navigateur** de la personne : **pas de partage entre utilisateurs**, pas de gestion de droits (tout le monde est administrateur).
- Pour la collaboration et les droits par rôle, il faut un back-end (par ex. Supabase, hébergé en Europe) : les appels `db.doc(...)` du code sont à remplacer.

## Attention
Les données contiennent des dates de suivi médical et un inventaire de matériel : ne pas publier un dépôt ou un site public sans autorisation de la hiérarchie / du référent protection des données.
