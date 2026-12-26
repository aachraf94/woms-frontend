# WOMS – Frontend

[![Démo](https://img.shields.io/badge/d%C3%A9mo-en%20ligne-orange)](https://sonatrachep.vercel.app/)
![Next.js 15](https://img.shields.io/badge/Next.js%2015-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
[![Licence MIT](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

Interface web du **Well Operations Monitoring System (WOMS)**, projet de spécialité : suivi des opérations d'exploration et de production pétrolière.

**Démo : [sonatrachep.vercel.app](https://sonatrachep.vercel.app/)**

## Pages

| Route | Contenu |
|---|---|
| `/dashboard` | Tableau de bord |
| `/wells` | Gestion des puits |
| `/projects` | Gestion des projets de forage |
| `/operations` | Opérations journalières |
| `/alerts` | Alertes et incidents |
| `/reports` | Analyses et reporting |
| `/documents` | Documents et rapports |
| `/map` | Carte |
| `/users`, `/admin/users` | Équipe, utilisateurs et rôles |

## Stack

- Next.js 15 (App Router), React 19, TypeScript
- Tailwind CSS et composants Radix UI
- Recharts pour les graphiques

## Lancer en local

```bash
pnpm install
pnpm dev
```

L'enregistrement des puits est simulé côté interface (`lib/services/well-service.ts`).
L'API se trouve dans le dépôt [woms-backend](https://github.com/aachraf94/woms-backend).

## Auteurs

[Achraf Abdelkebir](https://github.com/aachraf94) et [Issam Boussebata](https://github.com/ISSAM2411), projet de spécialité à l'ESI.

## Licence

[MIT](LICENSE). Pour signaler une vulnérabilité, voir [SECURITY.md](SECURITY.md).
