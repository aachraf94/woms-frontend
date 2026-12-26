# WOMS – Frontend

Interface web du **Well Operations Monitoring System (WOMS)**, projet de spécialité : suivi des opérations d'exploration et de production pétrolière.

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
