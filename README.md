# ESME Executive Education – site de présentation et de préinscription

Site statique (HTML, CSS, JavaScript), prêt pour GitHub Pages.

## Fichiers
- `index.html` : page de présentation (thématiques, inter, intra, POEI, contact)
- `formation.html` : fiche de chaque formation (programme, sessions, tarifs TTC)
- `inscription.html` : formulaire de préinscription (envoi automatique par e-mail, recherche INSEE)
- `sessions.html` : calendrier complet des sessions 2027
- `formations.js` : données des 48 formations (programmes, sessions, tarifs HT)

## Mise en ligne sur GitHub Pages
1. Créer un dépôt et y déposer tous les fichiers à la racine.
2. Settings > Pages > Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Le site est en ligne à l'adresse indiquée par GitHub après une à deux minutes.

## Activer l'envoi automatique des préinscriptions (une seule fois)
Le formulaire envoie les demandes à executive-education@esme.fr via le service gratuit FormSubmit.
1. Une fois le site en ligne, envoyer une préinscription de test.
2. FormSubmit envoie un e-mail d'activation à executive-education@esme.fr : cliquer sur le lien « Activate Form ».
3. Toutes les demandes suivantes arrivent automatiquement dans cette boîte.

Facultatif : après activation, FormSubmit fournit un identifiant aléatoire qui remplace l'adresse e-mail dans le code
(ligne `SEND=` de `inscription.html`), pour ne pas exposer l'adresse aux robots.

Si l'envoi échoue (service indisponible), le formulaire propose automatiquement l'envoi par la messagerie du visiteur.

## Recherche INSEE
Sur la page de préinscription, la saisie du nom ou du SIRET interroge l'API Recherche d'entreprises
(recherche-entreprises.api.gouv.fr, données Sirene de l'INSEE, gratuite et sans clé) et remplit
raison sociale, SIRET, adresse, code postal, ville et code NAF.
