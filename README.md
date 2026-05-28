# Vitae Web

Monorepo del frontend de **Vitae** — app para crear y gestionar hojas de vida con plantillas personalizables.

## Stack

- **Nuxt 4** + Vue 3
- **Pinia** — gestión de estado
- **Tailwind CSS 4**
- **Turborepo** — monorepo pipeline
- **pnpm** workspaces

## Estructura

```
vitae-web/
├── apps/
│   └── web/          → Nuxt 4 app
├── packages/
│   ├── ui/           → componentes compartidos
│   └── config/       → eslint, tsconfig base
└── .github/workflows/
    ├── ci.yml        → lint + typecheck + tests
    └── deploy.yml    → deploy a Vercel (main)
```

## Comandos

```bash
pnpm install        # instalar dependencias
pnpm dev            # desarrollo local
pnpm build          # build producción
pnpm lint           # linting
pnpm typecheck      # typecheck
pnpm test           # tests
```

## Variables de entorno

Copia `.env.example` a `.env` y completa los valores:

```bash
cp .env.example .env
```

## Ramas

| Rama | Propósito |
|---|---|
| `main` | Producción (protegida) |
| `develop` | Integración |
| `feat/*` | Nuevas features |
| `fix/*` | Bug fixes |
| `chore/*` | Configs, deps |

## Convención de commits

```
feat(scope): descripción
fix(scope): descripción
chore(scope): descripción
docs(scope): descripción
test(scope): descripción
```
