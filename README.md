# Generateur-mot-de-passe

Générateur de mots de passe et de phrases de passe, en une seule page HTML, sans dépendance ni serveur.

## Fonctions

- **Mode caractères** : longueur de 6 à 64, majuscules, minuscules, chiffres, symboles, option pour exclure les caractères ambigus (0 O o 1 l I…). Chaque type coché apparaît au moins une fois.
- **Mode phrase de passe** : 4 à 12 mots français, séparateur au choix, majuscules et chiffre en option.
- **Préréglages** : banque, e-mail, site sans symboles, Wi-Fi, code PIN, phrase à retenir.
- **Jauge de robustesse** en bits d'entropie.
- **Historique** des 8 derniers résultats pour la session, avec copie.
- **Réglages mémorisés** dans le navigateur (`localStorage`). Les mots de passe ne sont jamais enregistrés.

Le hasard vient de `crypto.getRandomValues`, avec tirage sans biais. Rien n'est envoyé sur le réseau.

## Utilisation

Ouvrez `index.html` dans un navigateur. Pour le mettre en ligne, activez GitHub Pages sur la branche `main`.
