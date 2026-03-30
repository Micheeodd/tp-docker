# tp-docker-image — résumé et notes rapides

Résumé court
- Taille image `tp-docker:classic` : 1.62 GB
- Taille image `tp-docker:multistage` : 318 MB

Pourquoi le multistage réduit fortement le poids
- Séparation build / runtime : toutes les dépendances et outils nécessaires pour builder (compilateurs, dépendances dev, cache npm, etc.) restent dans l'étape de build et ne sont pas copiés dans l'image finale. Résultat : on n'embarque que ce qui est nécessaire pour exécuter l'app.
- Copies ciblées et nettoyage : l'image multistage copie seulement les artefacts (server.js, dossier public, node_modules de production) et nettoie caches temporaires, ce qui évite d'accumuler couches volumineuses (apt, caches npm, fichiers temporaires).

Amélioration recommandée pour la production
- Utiliser une image runtime minimale pour la dernière étape (ex. `gcr.io/distroless/nodejs:20` ou `node:20-slim`) et s'assurer que `NODE_ENV=production` est défini lors de l'installation des dépendances pour exclure les dépendances de développement.

Commandes utiles
- Voir les images et tailles : `docker images | grep tp-docker`
- Lancer (port par défaut 3000) : `docker run --rm -p 3000:3000 tp-docker:multistage`
- Si le port 3000 est occupé : `docker run --rm -p 3001:3000 tp-docker:multistage`

Note sur les conflits de port / Docker
- Si Docker ne répond plus après avoir tué un processus lié à Docker, redémarrer Docker Desktop (UI ou `osascript -e 'tell application "Docker" to quit' && open -a Docker`) avant de relancer les commandes `docker`.
