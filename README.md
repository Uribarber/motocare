# MotoCare
Proyecto académico React + Vite. Incluye CRUD de vehículos, mantenimientos, gastos y recordatorios, dashboard, exportación CSV, búsqueda y tema claro/oscuro.

## Ejecutar en Windows
Extrae el ZIP. Abre la carpeta motocare en VS Code (la que contiene package.json). En PowerShell:
```
npm install
npm run dev
```
Abre la dirección que muestra Vite. Para compilar: `npm run build`. Para probar la compilación: `npm run preview`.

## Publicar
Sube los archivos a un repositorio GitHub, sin node_modules ni dist. Importa el repositorio en Vercel, elige Vite, build `npm run build`, salida `dist`, y Deploy. No requiere variables de entorno.

## Alcance
Los registros se guardan con localStorage en cada navegador. Hay datos ficticios iniciales; no existe autenticación real, sincronización entre dispositivos, Supabase ni notificaciones externas. Los recordatorios se muestran dentro de la app por fecha o kilometraje. El perfil es local. El historial combina servicios y otros gastos sin duplicarlos. Para producción multiusuario se necesita una base de datos y autenticación segura.

## Pruebas manuales
Crear, editar y borrar un vehículo; registrar servicio y gasto; comprobar totales; crear recordatorio y marcarlo completado; buscar registros; exportar CSV; recargar para comprobar persistencia; probar tema y pantalla móvil. Repetir en la URL pública.
