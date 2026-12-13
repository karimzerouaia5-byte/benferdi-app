BENFERDI — VERSION TEST SÉRIES 1.1

CONTENU
- Application web installable (PWA), logo et icônes BENFERDI.
- Gestion locale de produits, ventes, dettes, dépenses et sauvegarde JSON.
- Entrée de stock PAR SÉRIE : sélection rapide S, M, L, XL, 2XL.
- Quantité indépendante pour chaque taille, sélection multiple et tailles personnalisées (XS, 3XL, 4XL, etc.).
- Modèles de séries personnalisables et enregistrés sur l'appareil (NORMAL, LARGE, OVERSIZE…).
- Chaque pièce physique reçoit un identifiant BEN unique et un code-barres Code 128 imprimable.
- Les pièces d'une même livraison sont liées par une référence de lot.
- Résultat de scan agrandi et statut disponible / indisponible.

INSTALLATION / MISE À JOUR GITHUB PAGES
1. Sauvegardez les données depuis Paramètres sur chaque appareil.
2. Décompressez le ZIP.
3. Dans le dépôt GitHub benferdi-app, téléversez le CONTENU du dossier BENFERDI_MASTER_TEST à la racine, en remplaçant les fichiers existants.
4. Cliquez Commit changes et attendez la publication GitHub Pages.
5. Fermez complètement l'application installée puis rouvrez-la. Le service worker a une nouvelle version de cache.
6. Ne désinstallez pas l'application et n'effacez pas les données du site pour mettre à jour.

TEST RAPIDE CONSEILLÉ (DONNÉES FICTIVES)
1. Produits > nommer un modèle (ex. Polo BENFERDI), couleur noire.
2. Cliquer S → 2XL. Modifier les quantités, par exemple S=2, M=3, L=5, XL=3, 2XL=2.
3. Enregistrer la série sous NORMAL si souhaité.
4. Cliquer Créer la série et générer les codes. Le total attendu est 15 pièces.
5. Ouvrir Étiquettes et vérifier que chaque pièce possède un identifiant distinct. Imprimer une page de test.
6. Tester le scan ou la recherche manuelle avec un identifiant affiché dans l'inventaire.
7. Télécharger une sauvegarde JSON depuis Paramètres.

LIMITES / PRÉCAUTIONS
- Cette version est un prototype local de test, pas encore le système commercial final.
- Les données restent sur chaque appareil; aucune synchronisation multi-appareils ni base cloud n'est incluse.
- Les modèles de séries sont enregistrés localement sur l'appareil où ils sont créés.
- Le code PIN de remise à zéro du prototype est 0000 : ce n'est PAS une sécurité de production.
- Les fonctions complètes de comptes employés, permissions, fournisseurs/consignation, retours et inspection, rapprochement de caisse, audit sécurisé et synchronisation hors ligne restent à construire.
- Le lecteur caméra dépend des autorisations et de la compatibilité du navigateur. La recherche manuelle reste disponible.
- N'utilisez que des articles, clients et paiements fictifs pendant les tests.
