# Referencia de la API de GC Worlds

Base: `https://app.gcworlds.com/api`. Salvo donde se indica, todo requiere sesión: `Authorization: Bearer <accessToken>` o la sesión del panel en el navegador. Usa el token solo para lo que la persona autorizó y nunca lo muestres.

## Autenticación
| Método | Ruta | Uso |
|---|---|---|
| POST | `/auth/register` | Crear cuenta: `name`, `email`, `password`, `accountType` (`client`/`partner`), `tosResourceConsent`, `promoCode`, `refCode` |
| POST | `/auth/login` | `email`, `password` → `accessToken` |

## GitHub y GC Deploy (`/deploy`)
| Método | Ruta | Uso |
|---|---|---|
| GET | `/deploy/policy` | Límites de despliegue (sin sesión) |
| GET | `/deploy/github/status` | `configured`, `installUrl`, `installations` |
| GET | `/deploy/github/installations` | Instalaciones de la persona; `needsGithubLink` si falta vincular |
| POST | `/deploy/github/link` | `installationId` → enlaza la instalación |
| GET | `/deploy/github/repos` | Repos accesibles |
| POST | `/deploy/analyze` | `repoFullName`, `installationId` |
| GET / POST | `/deploy/apps` | Listar / crear app |
| GET / PATCH / DELETE | `/deploy/apps/:id` | Detalle / ajustes / borrar |
| GET | `/deploy/apps/:id/deployments` | Historial |
| GET | `/deploy/apps/:id/deployments/:deploymentId/log` | Log de construcción |
| GET | `/deploy/apps/:id/runtime-logs` | Logs en marcha |
| GET | `/deploy/apps/:id/metrics` | Métricas |
| PUT | `/deploy/apps/:id/env` | Variables de entorno |
| POST | `/deploy/apps/:id/redeploy` · `/restart` · `/stop` · `/resume` | Control |
| POST | `/deploy/apps/:id/rollback/:deploymentId` | Volver a una versión |
| GET / POST / DELETE | `/deploy/git-credentials` | Credenciales para Git fuera de GitHub |
| GET / POST / DELETE | `/deploy/env-groups` | Grupos de variables |

## Cuenta
| Método | Ruta | Uso |
|---|---|---|
| GET | `/account/profile` | Perfil: `role`, `plan`, `githubLinked`, `hasGithubToken` |
| POST | `/account/link-github` | Lo usa el panel tras la autorización de GitHub; no lo llames a mano |
| POST | `/account/unlink-github` | Desvincular (confirmación) |

## Servidores y túneles
| Método | Ruta | Uso |
|---|---|---|
| GET | `/servers` | Servidores de la persona y si están en línea |
| GET / POST | `/services` | Listar / crear servicio: `serverId`, `name`, `type`, `internalPort`, `subdomain`, `customDomain` |
| DELETE | `/services/:id` | Borrar servicio |

## Dominios
| Método | Ruta | Uso |
|---|---|---|
| GET / POST | `/domains` | Listar / agregar |
| GET | `/domains/targets` | Destinos posibles |
| GET | `/domains/:id/dns` | Registros a crear |
| POST | `/domains/:id/dns-plan` · `/auto-configure` · `/verify` | Configurar y verificar |
| GET / POST / DELETE | `/domains/dns-accounts` | Cuentas de proveedor DNS |

## Facturación
| Método | Ruta | Uso |
|---|---|---|
| GET | `/billing/plans` | Planes visibles con precio y límites |
| GET | `/billing/plan-config` | Precios y promociones vigentes (sin sesión) |
| GET | `/billing/plan` | Plan actual, uso y lo que le queda |
| POST | `/billing/promo/validar` | Validar un código promocional |
| POST | `/billing/checkout` | `plan` (`PRO`/`ENTERPRISE`), `promoCode` → página de pago |
| POST | `/billing/plan` | Bajar a `FREE` (confirmación) |
| POST | `/billing/redeem-gift` | Canjear un código de regalo |
| GET | `/billing/panel/overview` | Resumen, facturas y método de pago |
| GET | `/billing/panel/packs` | Paquetes adicionales |
| POST | `/billing/panel/cancel` · `/reactivate` | Cancelar o reactivar la suscripción (confirmación) |

## Soporte
| Método | Ruta | Uso |
|---|---|---|
| GET | `/support/tickets/opciones` | Áreas, estados y prioridades |
| GET / POST | `/support/tickets` | Listar / abrir ticket: `asunto`, `cuerpo`, `area`, `servicio` |
| GET | `/support/tickets/:id` | Detalle |
| POST | `/support/tickets/:id/mensajes` | Responder: `cuerpo` |
| POST | `/support/tickets/:id/cerrar` | Cerrar |

## Códigos de respuesta
| Código | Significado | Acción |
|---|---|---|
| 400 | Datos inválidos | Explica el campo y corrige |
| 401 | Sin sesión o vencida | Pide iniciar sesión de nuevo |
| 403 | Sin permiso | No insistas; si no tiene sentido, repórtalo |
| 404 | No existe o no es de la persona | Revisa el id |
| 409 | Ya existe o en uso | Propón otro nombre o subdominio |
| 429 | Demasiadas peticiones | Espera antes de reintentar |
| 5xx | Fallo del servidor | Reintenta una vez; si sigue, ofrece el reporte |

## Equipo de GC Worlds
Rutas de soporte (`TECH`, `ADMIN`) y de administración (`ADMIN`): ver `roles-y-planes.md`.
