# SantéConnect · HealthTrack

Interface de suivi des mesures de santé avec espaces patient et médecin. Le dépôt contient une interface React et une partie du serveur Laravel.

![Écran de connexion de HealthTrack](preview.png)

## Lancer le frontend

Utilisez Node.js 20 ou plus récent dans une copie de travail locale.

```sh
cd frontend
npm ci
npm run dev
```

Ouvrez l’adresse affichée par Vite. Pour générer les fichiers de production, lancez `npm run build`. Le [client HTTP](frontend/src/services/api.js) utilise `http://localhost:8000/api` par défaut. Configurez `VITE_API_URL` dans `frontend/.env.local` pour changer l’API, puis redémarrez Vite.

## État du serveur

Les [routes](backend/routes/api.php) et le [code métier](backend/app/) sont consultables. Les fichiers `backend/composer.json` et `backend/artisan` manquent dans cette version. Les restaurer depuis le projet Laravel original avec sa configuration et ses dépendances avant de lancer le serveur. Sans API, les fonctions connectées, dont l’authentification et les mesures, restent indisponibles.

Utilisez uniquement des données fictives pour les démonstrations.
