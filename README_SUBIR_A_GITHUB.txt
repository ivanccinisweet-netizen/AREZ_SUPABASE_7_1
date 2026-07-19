AREZ SUPABASE 6.4 - VERCEL LIMPIO

Esta versión corrige el fallo de instalación de npm en Vercel:
- package-lock.json usa únicamente registry.npmjs.org.
- Dependencias con versiones exactas.
- Node 20.x configurado.
- vercel.json ejecuta npm ci y Vite.
- Compilación verificada correctamente.

CÓMO SUBIRLA:
1. Descomprime el ZIP.
2. Crea un repositorio NUEVO en GitHub, por ejemplo AREZ_SUPABASE_6_4.
3. Sube todos los archivos y carpetas que están dentro de AREZ_SUPABASE_6_4_VERCEL_LIMPIO.
4. No subas la carpeta node_modules ni dist (no vienen en el ZIP).
5. Importa ese repositorio como proyecto nuevo en Vercel.
6. Framework Preset: Vite.
7. No cambies Install Command: vercel.json ya usa npm ci.
8. Agrega en Vercel estas variables:
   VITE_SUPABASE_URL
   VITE_SUPABASE_ANON_KEY
   VITE_SUPABASE_STORAGE_BASE_URL
9. El bucket público de Supabase debe llamarse perfumes.
