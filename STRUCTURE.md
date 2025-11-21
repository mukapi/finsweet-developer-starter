# Structure du Projet

Guide rapide pour comprendre l'architecture du Finsweet Developer Starter.

## Arborescence

```
├── src/                    # Code source
│   ├── index.ts            # Point d'entrée principal
│   └── utils/              # Fonctions utilitaires
│
├── bin/                    # Scripts de build
│   ├── build.js            # Compile TS → JS (esbuild)
│   └── live-reload.js      # Reload auto en dev
│
├── dist/                   # Fichiers compilés (généré)
│
├── tests/                  # Tests E2E (Playwright)
│
├── .github/workflows/      # CI/CD GitHub Actions
│   ├── ci.yml              # Lint + tests sur PR
│   └── release.yml         # Déploiement npm
│
└── .changeset/             # Gestion des versions
```

## Fichiers de config

| Fichier | Rôle |
|---------|------|
| `package.json` | Dépendances et scripts npm |
| `tsconfig.json` | Configuration TypeScript |
| `eslint.config.js` | Règles de linting |
| `.prettierrc` | Règles de formatage |
| `playwright.config.ts` | Configuration des tests |

## Commandes essentielles

```bash
pnpm dev      # Démarre le serveur de dev (localhost:3000)
pnpm build    # Compile pour la production
pnpm lint     # Vérifie le code
pnpm test     # Lance les tests
```

## Workflow de développement

1. **Développer** : Modifier les fichiers dans `src/`
2. **Tester** : `pnpm dev` → importer le script dans Webflow
3. **Versionner** : `pnpm changeset` avant de merger
4. **Déployer** : Merge sur master → déploiement auto npm

## Ajouter un nouveau fichier

Modifier `ENTRY_POINTS` dans `bin/build.js` :

```javascript
const ENTRY_POINTS = [
  'src/index.ts',
  'src/contact.ts',    // Nouveau fichier
  'src/animations.ts', // Autre fichier
];
```

## Importer dans Webflow

```html
<!-- Dev -->
<script defer src="http://localhost:3000/index.js"></script>

<!-- Prod (après déploiement npm) -->
<script defer src="https://cdn.jsdelivr.net/npm/@ton-package/dist/index.js"></script>
```
