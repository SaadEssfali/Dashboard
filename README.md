<div align="center">

# Dash21

**Tableau de bord léger pour une infrastructure auto-hébergée (homelab).**

Accédez à tous vos services depuis une seule page, avec découverte automatique des hôtes Nginx Proxy Manager, état en direct et statistiques système.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![NextUI](https://img.shields.io/badge/NextUI-2-000000)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
[![Licence MIT](https://img.shields.io/badge/Licence-MIT-blue.svg)](LICENSE)

</div>

---

## Fonctionnalités

- **Découverte automatique via Nginx Proxy Manager (NPM)** : récupère les proxy hosts actifs via l'API NPM et en fait des tuiles cliquables. Le nom, l'icône et la description sont déduits du sous-domaine (Portainer, Nextcloud, Plex, Grafana, Proxmox, Pi-hole, Gitea…).
- **Configuration statique de secours** : si NPM n'est pas configuré ou injoignable, les services sont lus depuis `src/config/services.json`.
- **Indicateur d'état en direct** : chaque service est « pingé » côté serveur (requête `HEAD`, timeout de 5 s ; les réponses 401/403 sont considérées comme « en ligne »).
- **Moniteur système** : charge CPU, RAM utilisée/totale et uptime de la machine hôte (via `systeminformation`) dans la barre de navigation.
- **Statistiques NPM** : nombre de proxy hosts actifs et de certificats SSL expirant dans les 30 prochains jours.
- **Recherche Spotlight** : `Ctrl+K` / `⌘K` pour filtrer et ouvrir rapidement une application, `Échap` pour fermer.
- **Icônes personnalisables** : recherche dans la bibliothèque [selfh.st/icons](https://github.com/selfhst/icons) ou saisie d'une URL d'image ; les surcharges sont enregistrées dans `data/icons.json`.
- **Panneau de paramètres** : saisie de l'URL et des identifiants NPM depuis l'interface, avec test de connexion avant enregistrement.
- **Thème clair / sombre** avec `next-themes`.
- **Image Docker multi-étapes** basée sur `node:20-alpine` et la sortie `standalone` de Next.js.

## Stack technique

| Technologie | Rôle |
|---|---|
| [Next.js 16](https://nextjs.org/) (App Router) | Framework React, pages et routes API |
| React 19 / TypeScript 5 | UI et typage |
| [NextUI 2](https://nextui.org/) | Composants d'interface |
| [Tailwind CSS 3](https://tailwindcss.com/) | Styles utilitaires |
| [Framer Motion](https://www.framer.com/motion/) | Animations |
| [Lucide React](https://lucide.dev/) et [Simple Icons](https://simpleicons.org/) | Icônes et logos de marques |
| [systeminformation](https://systeminformation.io/) | Statistiques système |
| next-themes, zustand, lodash.debounce | Thème, état, recherche |
| Docker / Docker Compose | Déploiement |

## Architecture

```
Dashboard/
├── src/
│   ├── app/
│   │   ├── page.tsx              # Page d'accueil (TopBar + grille + Spotlight)
│   │   ├── layout.tsx, providers.tsx
│   │   └── api/
│   │       ├── services/         # Liste des services (NPM ou config statique)
│   │       ├── status/           # Ping d'une URL (up / down)
│   │       ├── system/           # CPU, RAM, uptime
│   │       ├── npm/              # Statistiques Nginx Proxy Manager
│   │       ├── settings/         # Lecture / enregistrement de la config NPM
│   │       └── icons/            # Surcharges d'icônes + recherche selfh.st
│   ├── components/               # AppCard, ServiceGrid, TopBar, SpotlightSearch,
│   │                             # SystemMonitor, NPMIntegration, SettingsModal,
│   │                             # EditIconModal, ThemeSwitcher
│   ├── config/services.json      # Services statiques de secours
│   └── lib/npm-client.ts         # Client API NPM (token, hosts, stats)
├── data/                         # Données persistées (npm.json, icons.json)
├── Dockerfile
└── docker-compose.yml
```

Le front appelle les routes `/api/*` ; c'est le serveur Next.js qui interroge NPM, ping les services et lit les métriques de l'hôte.

## Prérequis

- Node.js 20+ et npm (exécution depuis les sources)
- ou Docker / Docker Compose
- Optionnel : une instance [Nginx Proxy Manager](https://nginxproxymanager.com/) pour la découverte automatique

## Installation et lancement

### Depuis les sources

```bash
git clone https://github.com/SaadEssfali/Dashboard.git
cd Dashboard
npm install
npm run dev        # http://localhost:3000
```

Build de production :

```bash
npm run build
npm start
```

### Avec Docker Compose

Le fichier `docker-compose.yml` fourni utilise l'image `saadessfali/homelab-os:latest`, expose le port `3000` et monte un volume pour `/app/data`. Renseignez vos propres valeurs NPM avant de lancer :

```bash
docker compose up -d
```

Pour construire l'image localement :

```bash
docker build -t dash21 .
docker run -d -p 3000:3000 -v dash21_data:/app/data dash21
```

## Configuration

### Nginx Proxy Manager

La connexion à NPM se configure de deux façons :

1. **Variables d'environnement** : `NPM_API_URL`, `NPM_API_EMAIL`, `NPM_API_PASSWORD`.
2. **Interface** : bouton Paramètres dans la barre de navigation. Les valeurs sont testées puis enregistrées dans `data/npm.json`, qui a priorité sur les variables d'environnement.

> `data/npm.json` stocke vos identifiants NPM : gardez ce fichier hors de Git (ajoutez `data/` à votre `.gitignore`).

### Services statiques

Sans NPM, éditez `src/config/services.json` :

```json
{
  "services": [
    {
      "name": "Portainer",
      "url": "https://portainer.local.lan",
      "icon": "portainer",
      "description": "Container Management"
    }
  ]
}
```

Le champ `icon` correspond à un slug [Simple Icons](https://simpleicons.org/).

## Pistes d'amélioration

- Chiffrer les identifiants NPM enregistrés dans `data/`
- Restreindre la route `/api/status` aux URLs des services connus
- Ajout manuel de services depuis l'interface, en complément de NPM

## Licence

Distribué sous licence MIT. Voir le fichier [LICENSE](LICENSE).

## Auteur

**Saad Essfali** — [github.com/SaadEssfali](https://github.com/SaadEssfali)
