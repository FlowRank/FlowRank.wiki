# Documentation technique

Cette page décrit l’architecture et l’exécution **en local** avec Docker du projet applicatif **FlowRank** (dépôt code source distinct de ce wiki).

## Variables d’environnement

1. Copier le fichier d’exemple à la racine du dépôt applicatif :  
   `.env.example` → `.env`

Le fichier `.env.example` sert de **modèle versionné** : il documente les clés attendues sans exposer de secrets. Le fichier `.env` est **ignoré par Git** (secrets et réglages machine) et est consommé par Docker Compose via `env_file`.

Contenu actuel documenté dans l’exemple :

- **PostgreSQL** : `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` (utilisés par le service `postgres` et le healthcheck).
- **Front (Vite)** : `VITE_DEV_PROXY_TARGET` — URL du backend pour le proxy de dev. Avec `compose.dev.yaml`, la valeur attendue est typiquement `http://backend:5000` (nom de service Docker). Sans Docker, viser le port exposé du backend (ex. `http://127.0.0.1:5002`).

En production (`compose.prod.yaml`), le front statique est servi par **nginx** qui proxifie `/api/` vers `http://backend:5000/` ; la variable `VITE_DEV_PROXY_TARGET` ne concerne que le mode développement Vite.

---

## Architecture

Le dépôt FlowRank est organisé en **trois briques** orchestrées par Docker Compose :

| Composant | Technologie | Rôle |
|-----------|---------------|------|
| **frontend** | React 19, TypeScript, Vite 7, Tailwind 4 | UI ; en dev serveur Vite (HMR), en prod build statique + nginx |
| **backend** | Python 3.12, FastAPI, uvicorn (prod) | API HTTP (port **5000** dans le conteneur) |
| **postgres** | PostgreSQL **17** (image Alpine) | Base de données ; données persistantes dans un volume Docker nommé `database` |

Routage API côté front :

- En **développement**, Vite proxy les requêtes préfixées par `/api` vers `VITE_DEV_PROXY_TARGET` (voir `front/vite.config.ts`).
- En **production**, `front/nginx.conf` envoie `/api/` vers le service `backend:5000`.

À ce stade du dépôt analysé, l’application FastAPI expose une route racine de démonstration ; **aucune connexion applicative à PostgreSQL** n’apparaît encore dans le code backend — le service base est prêt dans Compose pour l’évolution du projet.

---

## Exécution locale (Docker)

### Mode développement

À la racine du dépôt FlowRank :

```bash
docker compose -f compose.dev.yaml up -d --build
```

- Front : **http://localhost:5173**
- Backend en local : **http://localhost:5002** (mappage `5002:5000` vers le port d’écoute interne du conteneur)

### Mode production (images « prod » en local)

Toujours à la racine du dépôt, pour lancer la stack définie dans `compose.prod.yaml` (build statique + nginx pour le front, uvicorn pour le back) :

```bash
docker compose -f compose.prod.yaml up -d --build
```

- Front en local : **http://localhost** (port **80**)
- Backend : **http://localhost:5001** (mappage `5001:5000`)

Garde un fichier `.env` à la racine (comme en dev), notamment pour Postgres (`POSTGRES_*`).

---

## Mise en place d'un environement de développement propre

Pour mettre en place un environement de développement propre, vous pouvez suivre les étapes suivantes :

TODO: Ajouter les étapes pour mettre en place un environement de développement propre.
**EN COURS DE RÉDACTION**

## Fichiers Compose

### Services communs

- **frontend**, **backend**, **postgres** avec volume nommé `database` pour les données PostgreSQL.
- **Healthchecks** : `curl` sur le backend à `http://localhost:5000/` ; `pg_isready` sur PostgreSQL avec `${POSTGRES_USER}` et `${POSTGRES_DB}` (variables injectées depuis `.env`).

### `compose.dev.yaml` (développement)

- Cible Docker **development** pour le front et le back.
- **Volumes** :
  - Front : montage `./front:/front` **et** volume anonyme sur `/front/node_modules/`. Cela évite d’écraser les `node_modules` installés dans l’image par ceux du Mac/Windows (souvent incompatibles binaires natifs) tout en gardant le code source synchronisé pour le HMR.
  - Back : `./back:/back` pour le code à chaud.
- `env_file: .env` sur **frontend**, **backend** et **postgres**.
- Ports : `5173` (Vite), `5002` → `5000` (API).

### `compose.prod.yaml` (production)

- Cible **production** pour le front (nginx + fichiers `dist`) et le back (image finale légère + `uvicorn`).
- Le **frontend** n’a pas de `env_file` dans ce fichier : la config runtime pertinente est nginx + réseau Docker.
- Le backend garde `env_file: .env` et un montage `./back:/back` (pratique en local pour modifier le code backend sans reconstruire l’image à chaque fois).
- Ports : `80` (HTTP front), `5001` → `5000` (API).

---

## Front (paquet manager et Docker)

### Paquet manager : **pnpm**

- Déclaré dans `front/package.json` (`packageManager`) et utilisé dans `front/Dockerfile` via **Corepack** (`corepack prepare pnpm@…`).
- Lockfile : `pnpm-lock.yaml` — à committer.

### Ajouter une dépendance proprement

Depuis le dossier `front/` :

```bash
pnpm add <paquet>
# ou pour une devDependency :
pnpm add -D <paquet>
```

Puis reconstruire l’image avec la commande `docker compose -f compose.<env>.yaml build frontend` (dev ou prod).

### Détail import sur le volume `node_modules`

Le volume `node_modules` qui est monté sur le conteneur frontend dans le fichier `compose.dev.yaml` peut sembler étrange puisque il est englobé dans le montage `./front:/front`. Son role est d'isoler les `node_modules` du conteneur et de l'host pour éviter les conflits de version entre les `node_modules` du conteneur et de l'host qui peuvent différer.

### Différences dev / prod dans `front/Dockerfile`

| Étape | Développement (`target: development`) | Production (`target: production`) |
|--------|----------------------------------------|-----------------------------------|
| Base | Node 20 Alpine, installation deps avec `pnpm install --frozen-lockfile`, sources copiées | Même base puis **build** `pnpm run build` |
| Commande | `pnpm dev --host 0.0.0.0` (serveur Vite) | Image **nginx** ; copie de `dist/` + `nginx.conf` |
| Rôle | HMR, proxy Vite vers l’API | Fichiers statiques + reverse proxy `/api/` vers le backend |

A noter que le routing est géré par le frontend. En dev, Vite proxy les requêtes préfixées par `/api` vers `VITE_DEV_PROXY_TARGET` (voir `front/vite.config.ts`). En prod, `front/nginx.conf` envoie `/api/` vers le service `backend:5000`.

---

## Backend (paquet manager et Docker)

### Gestionnaire : **uv** (Astral)

- Projet défini dans `back/pyproject.toml` (package `back-flowrank`, Python **3.12**).
- Lockfile : `uv.lock` — à committer.
- Groupes de dépendances : **`dev`** (mypy, ruff), **`prod`** (uvicorn). Le Dockerfile invoque `uv sync` avec les bons `--group` / `--no-group` selon l’étape.

### Ajouter une dépendance

Depuis `back/` (avec uv installé localement) :

```bash
uv add <paquet>
# dépendances de dev :
uv add --dev <paquet>
# dépendances de prod :
uv add --group prod <paquet>
```

Mettre à jour `uv.lock` avec la commande `uv sync`.
Reconstruire l'image avec la commande `docker compose -f compose.<env>.yaml build backend` (dev ou prod).

### Différences dev / prod dans `back/Dockerfile`

| | **development** | **production** |
|---|-----------------|------------------|
| Dépendances | Sync **avec** le groupe `dev` | Étape intermédiaire `production-deps` : sync **avec** `prod`, **sans** `dev` |
| Image finale | Basée sur l’image uv Python Alpine | Image **`python:3.12-alpine`** ; copie de `/usr/local/` depuis `production-deps` |
| Commande | `fastapi dev app/app.py --host 0.0.0.0 --port 5000` | `uvicorn app.app:app --host 0.0.0.0 --port 5000` |
| `APP_ENV` | `dev` | `prod` |

---

## Note sur les dépendances

Les dépendances que vous aller installer sur votre machine pour que l'IDE comprenne le code que vous modifier et vous permette de voir les erreurs et les warnings de votre code sont complétement décorélées des dépendances qui se trouve dans les conteneurs qui executent le code de l'application. Attention a ne pas les confondre.s

## Base de données

- **Image** : `postgres:17-alpine`.
- **Persistance** : volume Docker `database` → `/var/lib/postgresql/data`.
- **Configuration** : principalement via `.env` (`POSTGRES_*`), lu par le service `postgres` dans les deux fichiers Compose.
- **Sauvegardes / migrations** : non présentes dans l’arborescence analysée ; à prévoir (pg_dump, Alembic, etc.) quand le backend utilisera réellement la base.
