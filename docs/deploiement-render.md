# Déployer YOBALEMAsn sur Render

Le fichier [`render.yaml`](../render.yaml) (racine du dépôt) décrit tout le déploiement (« Blueprint ») :

| Élément Render | Nom | Contenu |
|---|---|---|
| Base PostgreSQL 16 | `yobalemasn-db` | base `covoiturage` ; PostGIS activé par la migration V1, schéma créé par Flyway au démarrage |
| Service web Docker | `yobalemasn-api` | API Spring Boot, image construite par `backend/Convoiturage/Dockerfile`, profil `prod` |
| Service web Python | `yobalemasn-ia` | service de prix FastAPI (`uvicorn app.main:app`), santé sur `/sante` |
| Site statique | `yobalemasn` | Angular (`npx ng build`, configuration de production) ; `/api/*` relayé vers l'API |

Région : Francfort (la plus proche du Sénégal). Tout est en offre **gratuite**.

## Mise en route

1. Fusionner la branche dans `main` (Render lit `render.yaml` sur la branche choisie).
2. Render → **New → Blueprint** → dépôt `DevByDoulo/Covoiturage`, branche `main`.
3. Render demande les variables marquées `sync: false`. Minimum conseillé :
   - `ADMIN_EMAIL`, `ADMIN_PASSWORD` (12 caractères minimum), `ADMIN_TELEPHONE` (+221…) : premier administrateur ;
   - `SPRING_MAIL_USERNAME` + `SPRING_MAIL_PASSWORD` (Gmail : mot de passe d'application) : **sans e-mail, aucun code
     de vérification n'arrive** (le SMS est seulement simulé et, en `prod`, le code n'est pas écrit dans les journaux).
     La connexion **par téléphone** (`/api/auth/telephone/*`, toujours par SMS) ne fonctionnera qu'avec un vrai
     fournisseur SMS branché dans `SmsSender` ;
   - le reste (Google, Maps, Apple, Wave, PayDunya, Firebase) peut rester vide : la fonctionnalité est alors désactivée.
4. Vérifier les adresses obtenues. Si Render a ajouté un suffixe (nom déjà pris), remplacer les trois URL en tête de
   `render.yaml` partout dans le fichier, pousser, puis **Manual Sync** du Blueprint.
5. Tester : `https://yobalemasn-api.onrender.com/actuator/health` → `{"status":"UP"}`,
   `https://yobalemasn-ia.onrender.com/sante`, puis le site `https://yobalemasn.onrender.com`.

Les déploiements suivants sont automatiques à chaque fusion dans `main` (l'API ne se reconstruit que si `backend/`
change).

## Après le premier déploiement

- **Connexion Google** : `frontend/src/environments/environment.prod.ts` a `googleClientId: ''`. Y mettre l'ID client
  Web, ajouter `https://yobalemasn.onrender.com` aux origines autorisées dans Google Cloud, et la même valeur dans
  `GOOGLE_CLIENT_ID` côté API.
- **Push FCM** : Render → `yobalemasn-api` → Environment → **Secret Files** → `firebase.json` (clé du compte de
  service), puis `FIREBASE_CREDENTIALS_PATH=/etc/secrets/firebase.json`.
- **Wave / PayDunya** : déclarer les webhooks `https://yobalemasn-api.onrender.com/api/paiements/webhooks/wave` et
  `…/paydunya`.
- **Appli mobile** : `--dart-define=API_URL=https://yobalemasn-api.onrender.com/api` et
  `SITE_URL=https://yobalemasn.onrender.com`.
- **Apple** : possible maintenant (HTTPS + domaine), voir `connexion-apple` dans `fonctionnalites.md`.

## Limites de l'offre gratuite

- Les services s'endorment après 15 minutes sans visite : la première requête prend ~1 minute. Le service IA endormi
  dépasse le délai de 2 s : le prix est alors calculé par la formule (comportement prévu).
- **Fichiers non conservés** (photos, documents, messages vocaux) : le disque est effacé à chaque redéploiement. Pour
  les garder, passer `yobalemasn-api` en offre payante, décommenter le bloc `disk` et mettre
  `STOCKAGE_REPERTOIRE=/var/data/uploads`.
- La base gratuite est **supprimée au bout de 30 jours** : passer `plan: basic-256mb` pour une démonstration durable.
- 512 Mo de mémoire pour l'API : la JVM est limitée à 75 % (`JAVA_TOOL_OPTIONS` dans le Dockerfile).
- Les limites anti-abus sont en mémoire : une seule instance de l'API (pas de mise à l'échelle horizontale).
