BENFERDI — VERSION AMÉLIORÉE DE TEST

FICHIERS À PUBLIER À LA RACINE DU DÉPÔT GITHUB
- index.html
- manifest.json
- sw.js
- icon-192.png
- icon-512.png
- logo.svg

AMÉLIORATIONS INCLUSES
- Nouvelle identité visuelle BENFERDI vert profond / vert vif.
- Icônes PWA 192 et 512 px et affichage standalone configuré.
- Résultat de recherche/scannage plus grand, vert lorsque l'article est disponible.
- Section DÉPENSES : montant + remarque uniquement, date automatique.
- Estimation du bénéfice brut et net à partir des ventes enregistrées, coûts d'achat et dépenses.
- Tentative de lecture caméra Code 128 via html5-qrcode, avec BarcodeDetector en secours et saisie manuelle.
- Données existantes conservées : même clé localStorage que la version précédente. Ne videz pas les données du navigateur.
- Service worker versionné pour les fichiers de l'application.

MISE À JOUR GITHUB
1. Faites d'abord une sauvegarde depuis Paramètres sur chaque appareil contenant des données.
2. Dans GitHub > dépôt benferdi-app > Add file > Upload files.
3. Téléversez les six fichiers de l’application ainsi que README.txt (remplacez les anciens fichiers homonymes).
4. Commit changes.
5. Attendez le déploiement Pages, puis fermez complètement Chrome et rouvrez le site.
6. Si l'ancienne version reste affichée, rechargez le site après quelques minutes. Ne supprimez pas les données du site.

INSTALLATION ANDROID
Ouvrez le site dans Chrome. Menu ⋮ > Installer l'application si l'option est proposée. Si Chrome ne propose que Ajouter à l'écran d'accueil, le raccourci reste possible mais ce n'est pas une installation PWA complète.

LIMITES IMPORTANTES
- Cette version reste une application locale de test. Chaque appareil garde ses propres données; pas de synchronisation entre PC, Android et iPhone.
- La caméra dépend de la compatibilité du navigateur, des permissions et du chargement du lecteur externe. Si le lecteur ne se charge pas, la saisie manuelle reste disponible.
- Le calcul du bénéfice est une estimation simple pour les articles achetés directement. Il ne gère pas encore les fournisseurs/consignations, les retours, impôts, remboursements ni les règles comptables complètes.
- Pas encore de comptes employés sécurisés, permissions côté serveur, gestion fournisseurs/consignation, retours/approbations, rapprochement caisse, audit sécurisé ni synchronisation hors ligne multi-appareils.
- Le PIN 0000 reste un verrou de démonstration. Ne pas utiliser cette version pour les opérations commerciales réelles.

TESTS RECOMMANDÉS AVANT UTILISATION
Créer des articles fictifs, faire une vente fictive, vérifier la mise à jour du stock, enregistrer une dépense test (montant et remarque), vérifier l'estimation, faire une sauvegarde. N'utilisez pas de vraies données clients ou financières.
