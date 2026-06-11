# Portail d'intégration associé · Kairos

Portail web autonome destiné aux nouveaux associés du réseau Kairos : découverte du réseau, outils de pilotage (plan d'affaires, suivi CA, pipeline), modules de formation (posture, prospection, SPIN, négociation, LinkedIn, scénarios terrain) et références.

## Contenu

- `index.html` : le portail complet, en un seul fichier (HTML, CSS et JavaScript inclus, aucune dépendance serveur).

## Mise en ligne avec GitHub Pages

1. Créer un dépôt sur GitHub (par exemple `kairos-portail-associe`), de préférence privé si le contenu est interne.
2. Déposer les fichiers de ce dossier à la racine du dépôt (`index.html` et `README.md`).
3. Dans le dépôt : Settings → Pages → Source : choisir `Deploy from a branch`, branche `main`, dossier `/ (root)`, puis Save.
4. Après une à deux minutes, le portail est accessible à l'adresse `https://<votre-compte>.github.io/<nom-du-depot>/`.

Note : GitHub Pages rend le site accessible publiquement à toute personne disposant du lien, même si le dépôt est privé (Pages privé nécessite un plan GitHub Enterprise). Pour un usage strictement interne, privilégier un partage du fichier `index.html` via Talkspirit ou un hébergement maîtrisé.

## Mise à jour

Remplacer `index.html` par la nouvelle version puis valider le commit : la page publiée se met à jour automatiquement.

## Points techniques

- Fichier 100 % autonome : fonctionne aussi en ouverture locale directe dans un navigateur.
- Les simulateurs (plan d'affaires, BP, suivi CA, pipeline, scorecard) gardent leurs données le temps de la session uniquement ; chaque outil propose un bouton Copier pour exporter son état.
- Police chargées via Google Fonts : une connexion internet améliore le rendu typographique mais n'est pas indispensable.
