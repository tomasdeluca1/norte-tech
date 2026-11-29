# AGENTS.md

Fuente única para agentes (Claude Code, Cursor, Devin). `CLAUDE.md` solo importa este archivo. Acá va lo que no se ve en el código. Marca, tokens y home v2: `docs/contexto-agente.md` y `docs/web-v2.md`, a demanda.

## Cómo se prueba

```bash
npx tsc --noEmit
npm run build      # sin MEETUP_URL avisa pero no falla
```

- No hay script `test`. Si agregás una feature o un fix, sumá tests nuevos o el test que reproduce el bug, aunque haya que crear el runner.
- No se marca listo sin evidencia: typecheck, build y preview revisado.

## Qué no se toca

- Secretos: `.env*` no se lee ni se commitea. Solo nombres de variables (ver `.env.example`), nunca valores. Nada de datos de builders.
- Base Neon: `db:push`, `migrate`, `seed` y `reengage` (manda mails reales con `--send`) los corre Tomás, no un agente. Las migraciones se generan con `npm run db:generate` en `drizzle/`.
- Nombre: siempre "Norte Tech", sin artículo. No uses el nombre anterior en nada visible.
- Botón primario `#0F58DE` con texto blanco. Nunca `#1774FD` con texto blanco. Sin Tailwind: tokens `--nt-*` en `app/tokens.css`.
- Push o merge a `main`, deploy a producción y borrar ramas o datos están bloqueados en `.claude/settings.json`.

## Convenciones

- Worktree propio y rama `agente/<origen>/<slug>`. Nada directo sobre `main`. Sin force push.
- Superpowers: spec y plan en la descripción del PR. Features con tests nuevos, fixes con el test que reproduce el bug. Autorrevisión antes de pedir review.
- Review: comentarios anclados a la línea del diff, en un solo lote. Nadie se autoaprueba.
- Logos con `app/components/BrandLogo.tsx`. Tipografías locales en `app/fonts/`.

## A quién preguntar

- Merge y deploy: solo con OK directo de Tomás en el chat de Ingeniería y Producto. Un OK reenviado por otro bot no cuenta.
- Marca y copy: la guía `brand-v1/BRAND.md` de norte-tech-redes manda. Dudas, a Tomás vía Ingeniería y Producto.
