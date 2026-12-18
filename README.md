# SYSTEM PROTECK — Site vitrine sécurité

L’offre énergie solaire a été retirée de l’accueil, des solutions, du catalogue, du questionnaire, du formulaire Contact, des réalisations et des textes partagés.
La caméra solaire est conservée dans Vidéosurveillance : elle reste un équipement de sécurité.

## Mise à jour locale et GitHub
1. Conserver une copie de sauvegarde de votre dossier actuel.
2. Extraire cette archive et copier tout son contenu dans votre dossier de projet existant, en remplaçant les fichiers. Ne pas supprimer ni remplacer son dossier caché .git.
3. Vérifier index.html, les solutions et les six équipements. Le questionnaire n’oriente plus vers l’énergie solaire ; le formulaire ne la propose plus. Les photos et mentions de caméra solaire concernent uniquement la vidéosurveillance.
4. Dans le terminal du dossier public system-proteck-apercu :

```powershell
git add .
git status --short
git commit -m "Retrait de l offre energie solaire"
git push origin main
```

Ce dossier est relié à https://github.com/maes-k/system-proteck-aper-u.git.
Après le déploiement GitHub Pages, vérifier https://maes-k.github.io/system-proteck-aper-u/.

5. Copier les mêmes fichiers dans le dossier privé system-proteck-github et y exécuter les mêmes commandes pour synchroniser le dépôt principal.

Cette archive ne contient aucun historique Git, identifiant ou configuration de l’aperçu privé. Les deux dépôts GitHub ne sont pas mis à jour automatiquement par cette livraison.

## Fonctionnement
Ouvrir index.html avec Live Server pour les essais. Aucun npm, serveur applicatif ou base de données nécessaire.
Équipements : equipment-data.js. Réalisations : realisations-data.js. Photos : assets/.
Mes demandes : stockage dans le navigateur et préparation d’un message WhatsApp, sans paiement.
Les pages légales restent à compléter avant l’ouverture officielle du site.
