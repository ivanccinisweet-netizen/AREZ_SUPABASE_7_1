AREZ 7.1 - PNPM

Esta versión evita npm, porque el error "Exit handler never called" proviene del instalador npm en Vercel.

IMPORTANTE EN VERCEL:
- Crear un proyecto nuevo desde este repositorio.
- No configurar Install Command manualmente.
- Si Vercel muestra una configuración anterior, usar:
  pnpm install --no-frozen-lockfile
- Build Command:
  pnpm run build
- Output Directory:
  dist

El archivo package-lock.json fue eliminado intencionalmente.
El package.json declara pnpm como gestor de paquetes.
