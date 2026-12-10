BENFERDI VÊTEMENTS HOMMES — PROTOTYPE DE TEST

CONTENU
- index.html : application
- manifest.json : installation PWA
- sw.js : cache de base pour ouverture hors connexion

IMPORTANT
Ceci est un prototype local de test, pas une application de production.
Les données sont stockées dans le navigateur de chaque téléphone. Il n'y a PAS de synchronisation entre appareils.
Le PIN 0000 et la remise à zéro sont uniquement des fonctions de démonstration, non sécurisées pour une boutique réelle.
La caméra native dépend du navigateur. La détection Code 128 via BarcodeDetector n'est pas disponible sur toutes les versions de Safari iPhone. La saisie manuelle reste disponible. La génération/affichage des codes utilise JsBarcode via CDN et nécessite internet lors du premier chargement.
Ne pas enregistrer de vraies ventes, dettes ou données de clients.

INSTALLATION GRATUITE AVEC GITHUB PAGES
1. Sur le PC, extraire le ZIP.
2. Aller sur https://github.com et créer un compte gratuit / se connecter.
3. Cliquer New repository.
4. Nom : benferdi-app ; choisir Public ; créer.
5. Cliquer Add file > Upload files.
6. Ouvrir le dossier extrait et déposer index.html, manifest.json, sw.js et README.txt (les fichiers directement, pas un dossier parent).
7. Cliquer Commit changes.
8. Dans le dépôt : Settings > Pages.
9. Dans Build and deployment, choisir Deploy from a branch.
10. Branch : main ; Folder : /(root) ; Save.
11. Attendre la publication, puis ouvrir l'adresse affichée par GitHub Pages. Elle ressemble à https://VOTRE-NOM.github.io/benferdi-app/

INSTALLER SUR ANDROID
1. Ouvrir l'adresse publiée dans Chrome.
2. Menu ⋮ > Install app ou Add to Home screen.
3. Confirmer.

INSTALLER SUR IPHONE
1. Ouvrir la même adresse dans Safari.
2. Bouton Partager > Add to Home Screen > Add.

TESTS
1. Ajouter un modèle et choisir quantité 2.
2. Ouvrir Étiquettes et imprimer les deux étiquettes (ou imprimer en PDF).
3. Scanner si le navigateur le permet, sinon saisir le code BEN000001.
4. Enregistrer une vente comptant.
5. Ajouter un autre article et faire une vente à crédit avec nom, téléphone et échéance.
6. Ouvrir Dettes et tester un encaissement partiel.
7. Tester Télécharger la sauvegarde.
8. Tester remise à zéro uniquement avec des données fictives.

LIMITATIONS À RÉSOUDRE AVANT USAGE RÉEL
- Authentification et permissions employé sécurisées côté serveur.
- Synchronisation serveur entre appareils et conflits hors ligne.
- Lecteur caméra compatible iOS/Android fiable.
- Gestion complète des retours, fournisseurs, achats, consignment, dépenses et rapports.
- Sauvegarde automatique, restauration testée et historique d'audit.
- Sécurité du PIN et de la remise à zéro.
