AREZ SELECT PARFUM 7.0 — BASE DEFINITIVA PARA VERCEL

Tecnologías actualizadas:
- Node.js 24.x
- React 19.2.7
- Vite 8.1.5
- Supabase JS 2.110.7

El package-lock.json fue generado desde el mismo package.json y se verificó con:
1. npm ci --no-audit --no-fund
2. npm run build

DESPLIEGUE
1. Crea un repositorio nuevo en GitHub.
2. Sube todos los archivos de esta carpeta, incluido package-lock.json.
3. Importa el repositorio en Vercel.
4. No cambies manualmente Install Command ni Build Command.
5. Agrega estas variables de entorno en Vercel:
   VITE_SUPABASE_URL
   VITE_SUPABASE_ANON_KEY
   VITE_SUPABASE_STORAGE_BASE_URL

Storage sugerido:
VITE_SUPABASE_STORAGE_BASE_URL=https://yyzaxdjluzglasknzptw.supabase.co/storage/v1/object/public/perfumes

Las fotografías WebP se suben al bucket público "perfumes" de Supabase Storage.
