DECS — Installation Pages CMS

1. Faire une sauvegarde du dépôt GitHub actuel.
2. Décompresser cette archive. Importer index.html (remplace le précédent), cms.js, .pages.yml, .nojekyll, et les dossiers content et uploads à la racine du dépôt. Ne pas supprimer logo.jpg. Les fichiers commençant par un point peuvent être masqués : créer .pages.yml et .nojekyll manuellement dans GitHub si nécessaire.
3. Commit sur main. Vérifier le déploiement GitHub Pages.
4. Aller sur https://app.pagescms.org, se connecter via GitHub, autoriser l’application pour le seul dépôt trisln/decs-website, sélectionner main.
5. Modifier un contenu puis enregistrer. Vérifier le commit et le site public.

Le site reste bilingue : renseigner les champs FR et EN. Les listes événements, publications et partenaires sont vides par défaut. Le dépôt et les médias sont publics : aucune information confidentielle. Les champs URL attendent des liens HTTPS. Pour un autre nom de dépôt ou un domaine personnalisé, ajuster media.output dans .pages.yml et migrer les chemins des médias existants si nécessaire.
Pour tester localement, lancer python -m http.server 8000 dans le dossier contenant index.html puis ouvrir http://localhost:8000 (copier logo.jpg).
