# Conectar GitHub y crear el repositorio

Objetivo: dejar el código de la persona en un repositorio de **su** cuenta de GitHub, conectado a GC Worlds para poder desplegarlo.

## 0. Comprobar el estado

Con la sesión de GC Worlds iniciada:

- `GET /api/account/profile` (`githubLinked`, `hasGithubToken`) o la página Mi Cuenta (`/es/cuenta`) dicen si GitHub ya está vinculado.
- `GET /api/deploy/github/status` devuelve `configured`, `installUrl` (dirección para instalar la app de GitHub de GC Worlds) e `installations` ya enlazadas.
- `GET /api/deploy/github/installations` devuelve las instalaciones de la persona; si responde `needsGithubLink: true`, falta vincular GitHub.

Di a la persona en qué punto está y qué falta.

## 1. Vincular la cuenta de GitHub

1. Abre Mi Cuenta en el panel y pulsa "Vincular GitHub" (o el aviso "Conecta tu GitHub" si aparece).
2. GitHub abre su pantalla de autorización. Si pide iniciar sesión o un código, lo hace la persona. La autorización ("Authorize") también la pulsa la persona: explícale que da a GC Worlds acceso a sus repositorios para desplegarlos.
3. Al volver al panel, comprueba que diga que GitHub está vinculado.

Si responde que esa cuenta de GitHub ya está ligada a otra cuenta de GC Worlds, no intentes forzarlo: explica el mensaje y ofrece abrir un ticket de soporte (área `cuenta`).

## 2. Crear el repositorio

Confirma antes con la persona:

- **Cuenta u organización** donde se crea (la suya por defecto).
- **Nombre**: minúsculas, números y guiones; propón uno a partir del proyecto.
- **Visibilidad**: privado por defecto. Público solo si la persona lo pide.
- **Descripción** corta.

Hazlo en el navegador integrado en `https://github.com/new`:

1. Si GitHub pide iniciar sesión, lo hace la persona.
2. Rellena dueño, nombre, descripción y visibilidad. Deja el repositorio vacío si vas a subir código existente; si empieza de cero, marca "Add README" y el `.gitignore` del lenguaje.
3. Antes de pulsar "Create repository", di los valores finales y espera el sí.
4. Comprueba que la página del repositorio cargó y anota su nombre completo (`usuario/repo`).

## 3. Subir el código

Elige según lo que tenga la persona:

- **Ya tiene el proyecto en su computadora:** si este chat tiene acceso a la carpeta, prepara los archivos ahí; si no, guíala para subirlos con "Add file → Upload files" en GitHub o con GitHub Desktop.
- **Empieza de cero:** crea una base mínima del tipo que pida (por ejemplo, una API en Node o Python, o un sitio estático) con su `README.md`, `.gitignore` y, si conviene, un `Dockerfile`.

Antes de cada subida:

- Revisa que no haya secretos: `.env`, claves privadas, contraseñas, tokens, volcados de bases de datos. Si hay, quítalos y explícale que irán en las variables de entorno de GC Deploy.
- Comprueba que la app escuche en el puerto que usará GC Deploy (por defecto 3000) y en `0.0.0.0`, no solo en `localhost`.
- Confirma el mensaje del commit y la rama (`main` por defecto).

## 4. Instalar la app de GitHub de GC Worlds

1. Abre `installUrl` (de `GET /api/deploy/github/status`) o el botón "Conectar con GitHub" de GC Deploy.
2. Recomienda "Only select repositories" y elegir solo el repositorio nuevo. La instalación la confirma la persona en GitHub.
3. De vuelta en el panel, la instalación aparece en GC Deploy. Si no se enlazó sola, usa la detección del panel o `POST /api/deploy/github/link` con el `installationId` que aparece en `GET /api/deploy/github/installations`. Solo enlaza instalaciones que esa consulta devuelva para esta persona.
4. Comprueba con `GET /api/deploy/github/repos` que el repositorio aparece.

Errores frecuentes:

| Respuesta | Qué significa | Qué hacer |
|---|---|---|
| `403` "Vincula tu cuenta de GitHub…" | GitHub no está vinculado | Volver al paso 1 |
| `403` "Esa instalación no pertenece a tu cuenta" | Se intentó enlazar una instalación ajena | No reintentar; reportar si no fue un error de la persona |
| `409` "ya está enlazada a otra cuenta" | La instalación es de otra cuenta de GC Worlds | Explicar y ofrecer ticket |
| El repo no aparece en la lista | La app no tiene acceso a ese repo | En GitHub, Settings → Applications → configurar la app y añadir el repo |
