# SYSTEM PROTECK — Version vitrine du 18 décembre 2026

## Version livrée
Cette archive contient exactement les pages, scripts, styles et images de l’aperçu privé validé, avec les changements « Mes demandes », « Demander » et les mentions visuelles conservées uniquement dans Nos équipements.
Les fichiers du site se trouvent directement à la racine de cette archive.

## Ouvrir sur votre ordinateur
Extraire l’archive dans un nouveau dossier, puis ouvrir ce dossier dans VS Code.
Ouvrir index.html avec l’extension Live Server (recommandé pour vérifier le stockage de Mes demandes sur toutes les pages).
Aucune installation npm, aucun fichier .env, aucune base MySQL et aucun serveur Express ne sont nécessaires.
Les anciennes données MySQL ne sont pas incluses : le site vitrine ne les utilise plus. Conserver votre ancien dossier et votre base comme sauvegarde indépendante.

## Mettre GitHub à jour sans toucher à votre ancien dossier
Garder votre ancien dossier complet intact. Ouvrir PowerShell dans un dossier parent (par exemple Documents), puis exécuter :

```powershell
git clone https://github.com/maes-k/system-proteck.git system-proteck-vitrine
cd system-proteck-vitrine
git branch --show-current
```
La branche attendue est main. Si une autre branche est affichée, arrêter et transmettre le résultat avant de poursuivre.
Si le dossier system-proteck-vitrine existe déjà, choisir un autre nom pour le nouveau clone.

Dans CE NOUVEAU CLONE uniquement, retirer les anciens fichiers suivis :

```powershell
git rm -r -- .
```
Cette commande prépare le remplacement dans le nouveau clone ; l’historique .git et l’ancien dossier de travail sont conservés.

Extraire ensuite TOUT le contenu de cette archive directement dans le nouveau clone (au même niveau que le dossier caché .git). Il doit y avoir index.html et assets dans ce dossier, sans sous-dossier supplémentaire. Confirmer le remplacement des fichiers si Windows le demande.

Ouvrir le nouveau clone dans VS Code, vérifier index.html avec Live Server, puis :

```powershell
git add .
git status --short
git diff --cached --stat
git commit -m "Passage au site vitrine statique et demandes WhatsApp"
git push origin main
```
Vérifier avant le commit qu’aucun .env, mot de passe ou fichier de base de données ne figure dans la liste.
L’authentification GitHub sera demandée si votre machine n’est pas déjà connectée. Aucun jeton ne doit être ajouté aux fichiers.
Ces commandes sont à exécuter par vous : cette livraison ne modifie pas directement votre dépôt GitHub.

## Contenus et fonctionnement
- Pages : index.html, solutions.html, boutique.html, realisations.html et contact.html.
- Informations : mentions-legales.html, confidentialite.html et conditions-commerciales.html.
- Équipements : equipment-data.js ; images : assets/.
- Réalisations : realisations-data.js.
- Mes demandes : liste locale dans le navigateur, quantités et retrait disponibles.
- WhatsApp : message de devis préparé, puis envoyé par le visiteur dans WhatsApp.
- Contact : message à relire avant envoi, aucune transmission automatique.
- Aucun paiement, suivi de commande ou espace administrateur.
- Téléphone : +225 07 99 86 34 39. WhatsApp : +225 07 12 15 34 27.

## Vérifications locales avant le push
1. Ouvrir chaque page et vérifier navigation, logo, images et footer.
2. Dans Nos équipements, utiliser recherche et filtres, puis ouvrir une fiche.
3. Vérifier la mention Exemple visuel dans la fiche uniquement.
4. Cliquer Demander, ouvrir Mes demandes, modifier une quantité et retirer un équipement.
5. Vérifier le message WhatsApp préparé et le numéro de destination sans obligation de l’envoyer.
6. Vérifier le formulaire Contact et l’affichage mobile.

## Hébergement
Publier la racine du projet (index.html et assets). Pas de commande de build.
GitHub Pages : branche main, dossier / (root), si votre compte et la visibilité du dépôt permettent Pages.
Si un hébergeur était configuré pour l’ancien serveur Node, son réglage doit être adapté à un hébergement statique ; pousser sur GitHub ne suffit pas à modifier sa configuration.
Les pages légales restent à compléter avec les informations officielles de l’entreprise et de l’hébergeur avant publication publique.

## Sauvegarde
Ne supprimer ni votre ancien dossier ni votre base de données durant la vérification. Le nouveau clone conserve l’historique du dépôt. Cette archive n’inclut aucun identifiant de connexion ni la configuration interne de l’aperçu privé.
