# WORLD MATCH / WORK MATCH - Para probar en Render

## Qué es esto
Esta carpeta es la versión de prueba de WORLD MATCH.
Es un solo archivo index.html que ya incluye: Superadmin, Empresas, Postulantes, Packs, Hero animado.

## Cómo publicarlo en 5 minutos (GitHub + Render)

### Paso 1 - Subirlo a GitHub
1. Entrá a github.com y creá un repositorio nuevo, por ejemplo: world-match
2. Subí estos archivos: index.html + render.yaml (o hacé git push si usás Git)
3. Que quede en la rama main

### Paso 2 - Publicarlo en Render
1. Entrá a render.com -> New + -> Static Site
2. Conectá tu GitHub y elegí el repo world-match
3. Configuración:
   - Build Command: (dejar vacío)
   - Publish Directory: .  (punto, o ./ )
4. Create Static Site -> te da un link tipo https://world-match.onrender.com
5. Ese link lo compartís para probar

### Paso 3 - Probar
- Abrí el link en el celular y en la compu
- Probá: Login Superadmin (superadmin / admin123), Registrar Empresa, Registrar Postulante, Publicar Aviso, Hacer MATCH
- Anotá los errores que veas y me los pasás para corregir

## IMPORTANTE - Versión de prueba
Esta versión es visual / demo para probar el flujo.
El login, los registros y los datos NO son privados ni reales todavía:
todos los que abran el link ven los mismos datos.
La versión final con backend + PostgreSQL en Render es la que va a tener:
- Cuentas reales y privadas
- Recuperación de contraseña por email real
- Subida real de CV en PDF/Word y foto
- Pagos / Suscripciones de Packs

## Archivos
- index.html = toda la app
- render.yaml = configuración para Render
