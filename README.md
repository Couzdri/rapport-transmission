# rapport-transmission

Application web statique pour calculer le rapport de transmission moto et visualiser l’impact d’un changement de pignon/couronne.

## Déploiement sur Vercel

1. Connectez ce dépôt à Vercel en choisissant le framework "Other" (projet statique).
2. Aucun build n’est nécessaire : sélectionnez `index.html` comme point d’entrée.
3. Le fichier `vercel.json` applique des en-têtes de cache adaptés :
   - `service-worker.js` est servi sans mise en cache longue pour faciliter les mises à jour.
   - Les ressources statiques (`*.css`, `*.js`, `*.png`, `*.json`) utilisent un cache immuable longue durée.
4. Déployez : la PWA fonctionnera hors ligne grâce au service worker.
