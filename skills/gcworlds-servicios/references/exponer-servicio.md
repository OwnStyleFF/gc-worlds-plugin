# Desplegar y exponer un servicio

Pregunta primero dónde corre el servicio:

- **En GC Worlds (GC Deploy):** el código está en GitHub y GC Worlds lo construye y lo sirve. Es el camino normal después de crear el repositorio.
- **En un servidor de la persona (túnel):** su máquina tiene el agente de GC Worlds y solo hay que publicar un puerto.

## A. GC Deploy

### 1. Analizar
`POST /api/deploy/analyze` con `{ repoFullName, installationId }`. Resume a la persona lo que detecta (lenguaje, tipo, consumo estimado). Revisa también `GET /api/deploy/policy` para los límites.

### 2. Preparar los datos y confirmar
Reúne y muestra antes de crear:

| Campo | Valor |
|---|---|
| `repoFullName` | `usuario/repo` |
| `installationId` | el de la instalación enlazada |
| `branch` | `main` salvo que diga otra |
| `name` | nombre corto de la app |
| `subdomain` | queda en `subdominio.gcworlds.com`; minúsculas, números y guiones |
| `customDomain` | opcional, su dominio propio |
| `internalPort` | el puerto en que escucha la app (por defecto 3000) |
| `rootDir` | carpeta del proyecto si no está en la raíz |
| `envJson` | variables de entorno; los valores secretos los escribe la persona en el panel, no en el chat |
| Ajustes opcionales | `serviceType`, `runtime`, `buildCommand`, `startCommand`, `healthCheckPath`, `dockerfilePath`, `autoDeploy`… |

Si la persona no sabe un valor, usa lo que detectó el análisis y dilo.

### 3. Crear la app
Tras el sí: `POST /api/deploy/apps` (o el formulario "Nueva app" de GC Deploy). Respuesta `201` con `app`. Errores típicos: `400` datos inválidos (explica cuál), `409` subdominio en uso o reservado (propón otro), `404` credencial no encontrada.

### 4. Seguir el despliegue
- `GET /api/deploy/apps/:id` (`deployInProgress`) y `GET /api/deploy/apps/:id/deployments` hasta que el último quede en `RUNNING` o falle.
- Si falla, lee `GET /api/deploy/apps/:id/deployments/:deploymentId/log`, explica la causa en palabras simples (dependencia faltante, puerto equivocado, comando de arranque) y propone el arreglo en el repositorio. Si el log muestra un fallo de la plataforma y no del código, ofrece el reporte.
- `GET /api/deploy/apps/:id/runtime-logs` para errores ya en marcha.

### 5. Comprobar
Abre la dirección pública en el navegador y di qué responde. Explícale cómo actualizar: cada cambio que suba a la rama se despliega solo si `autoDeploy` está activo; si no, `POST /api/deploy/apps/:id/redeploy` (con confirmación).

Otras acciones (todas con confirmación): cambiar variables (`PUT /apps/:id/env`), reiniciar (`/restart`), detener (`/stop`), reanudar (`/resume`), volver a una versión anterior (`/rollback/:deploymentId`). Borrar una app (`DELETE /apps/:id`) es irreversible: confirma el nombre exacto y que entiende que se pierde.

## B. Túnel desde su servidor

1. `GET /api/servers`: elige el servidor; tiene que estar `online`. Si no tiene ninguno o está desconectado, guíala para instalar o abrir el agente de GC Worlds desde Servidores Agentes.
2. Reúne y confirma: `serverId`, `name` (mínimo 2 caracteres), `type` (`WEB`, `API`, `TCP`, `UDP` o `MINECRAFT`), `internalPort`, `subdomain` y, solo para WEB o API, `customDomain`.
3. `POST /api/services`. Errores: `404` servidor no encontrado, `409` subdominio en uso o reservado, límite del plan alcanzado (explica el límite; no ofrezcas subir de plan sin mostrar el precio).
4. Comprueba la dirección pública y que el servicio local esté corriendo en ese puerto.

Borrar un servicio (`DELETE /api/services/:id`) libera su dirección: confirma antes.

## C. Dominio propio

1. `POST /api/domains` con el dominio, o el campo `customDomain` al crear la app o el servicio.
2. `GET /api/domains/:id/dns` muestra los registros que hay que crear. Si la persona tiene una cuenta DNS conectada, `POST /api/domains/:id/dns-plan` y luego `POST /api/domains/:id/auto-configure` (con confirmación); si no, explícale qué registros poner en su proveedor.
3. `POST /api/domains/:id/verify` cuando diga que ya los puso. La propagación puede tardar; si no verifica, espera y reintenta, no insistas en bucle.
