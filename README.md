# Horarios del área

Página estática (GitHub Pages) con login de Google y datos en Firebase (Firestore).
- **Administrador:** carga y edita horarios, administra usuarios, exporta/importa respaldos.
- **Lector:** solo ve horarios, los de todos.
- **Solo su información:** ve únicamente el calendario, compensatorios y saldo del nombre que tiene asignado.
- Solo entran las cuentas de Google que figuren en la pestaña **Usuarios**.

## Puesta en marcha (una sola vez)

### 1. Firebase (gratis, plan Spark)
1. Entrá a https://console.firebase.google.com con tu cuenta de Google y creá un proyecto (podés desactivar Google Analytics).
2. **Authentication → Comenzar → Método de acceso → Google → Habilitar** (elegí tu correo de asistencia).
3. **Firestore Database → Crear base de datos** (modo producción, la región más cercana, por ejemplo `southamerica-east1`).
4. En Firestore, pestaña **Reglas**: borrá lo que haya, pegá el contenido de `firestore.rules` y tocá **Publicar**.
5. **Configuración del proyecto (engranaje) → Tus apps → Web (`</>`)**: registrá la app y copiá el bloque `firebaseConfig`. Pegá esos valores en `firebase-config.js`.

### 2. Primer administrador
En Firestore → **Iniciar colección**: ID de colección `usuarios`, ID del documento **tu correo de Google en minúsculas** (ej. `tunombre@gmail.com`), campo `rol` (string) = `admin`.

### 3. GitHub Pages
1. Creá un repositorio en GitHub y subí todos los archivos de esta carpeta.
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
3. Esperá un minuto: la dirección será `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
4. Volvé a Firebase → **Authentication → Configuración → Dominios autorizados → Agregar dominio**: `TU-USUARIO.github.io`.

### 4. Cargar los datos actuales
Entrá a la página, ingresá con Google → pestaña **Usuarios → Importar respaldo** → elegí `respaldo.json` (trae los horarios del Excel hasta el 28/02/2027). Después agregá a los demás usuarios con su correo de Google y rol **Lector**.

## Actualizar desde la versión anterior
En este orden:
1. Exportá un respaldo (pestaña **Usuarios → Exportar respaldo**).
2. Firebase → Firestore → **Reglas**: reemplazá todo por el nuevo `firestore.rules` y tocá **Publicar**. La versión anterior de la página sigue funcionando con estas reglas.
3. En GitHub, reemplazá `index.html` (y si querés, `firestore.rules` y `README.md`). No cambies `firebase-config.js`.
4. Entrá como administrador: la app prepara sola las copias de cada persona. Recién después invitá a quienes vean solo su información.

## App Check (opcional, recomendado)
Hace que la base acepte solo pedidos de tu página.
1. En Google Cloud (mismo proyecto), buscá **reCAPTCHA** (puede figurar como *Fraud Defense*) y creá una clave de sitio web por puntaje para `TU-USUARIO.github.io`.
2. Firebase → **App Check** → registrá la app web con **reCAPTCHA Enterprise** y esa clave.
3. En `firebase-config.js` agregá una línea: `window.APPCHECK_KEY = 'TU_CLAVE_DE_SITIO';`
4. Usá la app unos días y mirá en App Check que los pedidos figuren como verificados. **Recién entonces** activá "Aplicar" (*Enforce*) en Firestore.

reCAPTCHA Enterprise es gratis hasta 10.000 evaluaciones por mes.

## Notas
- El repositorio puede ser público: los datos no están en el código sino en Firestore, protegidos por las reglas. La configuración de `firebase-config.js` es pública por diseño.
- Hacé un **Exportar respaldo** de vez en cuando.
- `respaldo.json` contiene los horarios: si el repositorio es público, **no lo subas** (borralo después de importarlo) o usá un repositorio privado.
