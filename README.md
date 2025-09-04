# Seguros de Coche (React + Netlify + Mailgun)

## Instalación y uso
```bash
npm ci || npm i
npm run dev
npm run build
```

## Despliegue Netlify
- Build command: `npm run build`
- Publish dir: `dist`
- Base directory: raíz de este proyecto (o ajusta si está en subcarpeta)
- Variables: `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, `FROM_EMAIL`
- Habilita Netlify KV + Scheduled Functions.

## CI (GitHub Actions)
El workflow `build` verifica que `src/main.tsx` exista y que el build pase con Node 18.
```bash
npm run build:ci
```