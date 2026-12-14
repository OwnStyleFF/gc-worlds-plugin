# Catálogo de GC Worlds y cómo ayudar con cada producto

Usa esta tabla para elegir la mejor combinación según lo que la persona quiere lograr. Si una sección no aparece en su panel, puede no estar disponible para su cuenta o su plan: dilo y no la inventes. La documentación oficial está en el panel, en "Documentación" (`/es/documentacion`).

## Qué quiere lograr → qué usar

| Meta de la persona | Producto recomendado |
|---|---|
| Sistema completo para su negocio sin programar (tienda, reservas, CRM, cursos, red social, gestor de tareas) | **GC Architect** |
| Página o sitio sencillo con plantilla (negocio, portafolio, restaurante, evento, catálogo) | **Páginas** |
| Publicar su app o API que ya tiene en código | **GitHub + GC Deploy** |
| Publicar algo que corre en su PC o servidor, sin IP pública | **Servidores Agentes + Servicios (Túneles)** |
| Programar o editar código desde el navegador | **GC Code** |
| Servidor de Minecraft | **GC Minecraft** |
| Usar su propio dominio (`miempresa.com`) | **Mis Dominios** |
| Ver tráfico y salud de sus servicios | **Métricas** e **Inicio** |
| Asistente de IA en el teléfono | **Lindsay** (app para Android) |
| Acceso remoto a sus equipos | **GC Viewer** (app; el permiso sale de su plan) |
| Ganar comisión invitando a otros | **Invitar Amigos** (referidos) |
| Prestar su PC a la red y recibir incentivos | **Agente de GC Worlds** en modo colaborador (cuenta `partner`) |

## Productos

### GC Architect (`/es/architect`)
La persona describe un sistema y la IA lo construye completo: diseño, base de datos, backend con API, frontend y publicación con HTTPS en `slug.gcworlds.com`. Después se le piden cambios por chat ("añade un buscador") y los publica de nuevo.
Cómo ayudar: convierte la idea de la persona en una buena descripción. Incluye qué hace el negocio, qué tipos de usuario hay y qué puede hacer cada uno, las pantallas o secciones y los datos que se guardan. Revisa el resultado con ella, propón mejoras concretas y pide los cambios por fases. Las generaciones de IA tienen una cuota mensual según el plan.

### GC Deploy (`/es/deploy`)
Despliega apps desde GitHub: construye, publica con subdominio o dominio propio, variables de entorno, historial, logs, métricas, reinicio, vuelta a versiones anteriores, tareas programadas y despliegue automático al subir cambios. Ver `github.md` y `exponer-servicio.md`.

### Servidores Agentes y Servicios / Túneles (`/es/servidores`, `/es/servicios`, `/es/vincular-agente`)
El agente de GC Worlds en la PC o servidor de la persona publica sus servicios (WEB, API, TCP, UDP, MINECRAFT) sin IP pública ni abrir puertos del router. Ver `exponer-servicio.md`, parte B.
Cómo ayudar: confirma que el agente esté instalado, vinculado con su código en `/es/vincular-agente` y en línea, que el servicio local responda en su puerto, y luego crea el túnel.

### Mis Dominios (`/es/dominios`)
Conecta dominios propios con HTTPS automático. Puede configurar el DNS solo si la persona conecta su proveedor. Ver `exponer-servicio.md`, parte C.

### GC Code (`/es/code`)
Editor de código en la nube con espacios de trabajo, archivos, Git, vista previa y edición directa de repositorios de GitHub.
Cómo ayudar: abre o crea el espacio de trabajo y lleva el proyecto. Revisa y propone el código, prueba con la vista previa y sube los cambios a GitHub con su confirmación. GC Deploy lo publica después.

### GC Minecraft (`/es/minecraft`)
Servidores de Minecraft en la nube: crear, encender y apagar, consola, logs, respaldos, explorador de archivos, mods y modpacks (Modrinth), jugadores y rendimiento. Tiene planes propios.
Cómo ayudar: pregunta versión, tipo (vanilla, mods, modpack) y cuántos jugadores. Elige el plan que alcance y configúralo. Haz un respaldo antes de cambios grandes.

### Proyectos (`/es/proyectos`)
Agrupa apps, servicios y recursos por proyecto. Úsalo cuando la persona tenga varios.

### Métricas (`/es/metricas`) e Inicio (`/es/inicio`)
Tráfico, estado de servidores y servicios. Úsalos para diagnosticar y para mostrar resultados.

### Páginas (`/es/paginas`)
Sitios con plantillas (tienda, portafolio, restaurante, negocio, evento, blog) editados por bloques: encabezado, texto, características, galería, productos, testimonios, contacto y pie. Se publican con un clic en `slug.gcworlds.com`, con HTTPS, versión para celular y vista previa para redes sociales.
Cómo ayudar: elige la plantilla según el negocio, redacta textos persuasivos con los datos reales de la persona, ordena los bloques, publica y comparte la dirección. Si quiere `sunegocio.com`, conecta su dominio (plan con dominio propio).

### Lindsay (`/es/lindsay`)
App de IA para Android (7.0 o posterior): conversación, consultas, imágenes, documentos y voz. Cómo ayudar: lleva a la persona a `/es/lindsay` para descargarla, explica qué puede hacer con ella y resuelve dudas de instalación.

### GC Viewer
App de acceso remoto a equipos. El permiso de uso sale del plan de la cuenta (`POST /api/viewer/entitlement`, lo pide la propia app al configurar el equipo). Cómo ayudar: guía la instalación y la configuración en cada equipo. Si la app dice que su plan no lo incluye, explícale qué plan lo incluye (`planes.md`).

### Vincular agente (`/es/vincular-agente`)
El agente de GC Worlds muestra un código; la persona lo escribe en `/es/vincular-agente` para ligar ese equipo a su cuenta. Si el código no existe, ya se usó o caducó, hay que pedir uno nuevo en el agente.

### Soporte (`/es/soporte`) y Documentación (`/es/documentacion`)
Tickets con el equipo técnico y documentación oficial. Ver `reportes.md`.

### Cuenta y seguridad (`/es/cuenta`, `/es/seguridad`)
Perfil, vinculación con GitHub y Google, sesiones activas y verificación en dos pasos (MFA). Recomienda activar MFA a quien publique servicios o pague.

### Invitar Amigos (`/es/referidos`)
Enlace de referido. La persona gana una comisión cuando alguien que invitó paga un plan (por defecto, un porcentaje del primer pago; confirma el valor vigente en esa pantalla).

### Facturación y planes (`/es/facturacion`)
Plan actual, uso, facturas, métodos de pago, paquetes adicionales, códigos de regalo y promociones, cancelación y reembolsos. Ver `planes.md`.

## Cómo resolver lo que la persona quiere

1. **Entiende la meta, no solo la petición.** "Quiero un servidor" puede ser una tienda, una API o Minecraft. Pregunta para qué es y quién lo va a usar.
2. **Diseña el camino completo** con los productos de la tabla. Por ejemplo: GC Architect y luego Mis Dominios para la tienda de un negocio; o GitHub, luego GC Deploy, luego un dominio, luego Métricas para la API de un desarrollador.
3. **Revisa los límites del plan antes de empezar** (`GET /api/billing/plan`) para que no se atore a la mitad.
4. **Hazlo tú con su permiso:** configura, despliega y comprueba. No le dejes tareas que puedes hacer por ella.
5. **Diagnostica cuando algo falla:** lee logs, métricas y respuestas de la API, encuentra la causa, propón el arreglo y aplícalo con su confirmación. Si es un fallo de la plataforma, repórtalo (`reportes.md`).
6. **Cierra con resultado:** la dirección funcionando, cómo actualizarla y qué podría mejorar después.

## Secciones solo para administradores

GC Mail, WhatsApp, Cómputo y Monitor de cómputo, Control de equipo, Consola, Pruebas de carga, Administración, Auditoría, Centro de datos y la administración de GC Viewer son internas: el panel solo las abre a `ADMIN`. No se las ofrezcas a clientes ni a colaboradores. Ver `roles-y-planes.md`.

## Direcciones del panel

| Sección | Español | English |
|---|---|---|
| Entrar · Registro · Recuperar acceso | `/es/entrar` · `/es/registro` · `/es/recuperar-acceso` | `/en/login` · `/en/register` · `/en/forgot-password` |
| Inicio | `/es/inicio` | `/en/home` |
| Servidores · Vincular agente · Servicios · Métricas | `/es/servidores` · `/es/vincular-agente` · `/es/servicios` · `/es/metricas` | `/en/servers` · `/en/link-agent` · `/en/services` · `/en/metrics` |
| GC Architect · Páginas · Dominios · GC Deploy | `/es/architect` · `/es/paginas` · `/es/dominios` · `/es/deploy` | `/en/architect` · `/en/pages` · `/en/domains` · `/en/deploy` |
| GC Code · GC Minecraft · Proyectos | `/es/code` · `/es/minecraft` · `/es/proyectos` | `/en/code` · `/en/minecraft` · `/en/projects` |
| Documentación · Soporte · Lindsay | `/es/documentacion` · `/es/soporte` · `/es/lindsay` | `/en/docs` · `/en/support` · `/en/lindsay` |
| Facturación · Cuenta · Seguridad · Referidos | `/es/facturacion` · `/es/cuenta` · `/es/seguridad` · `/es/referidos` | `/en/billing` · `/en/account` · `/en/security` · `/en/referrals` |
| Solo ADMIN | `/es/administracion`, `/es/auditoria`, `/es/consola`, `/es/pruebas-de-carga`, `/es/centro-de-datos`, `/es/gc-viewer`, `/es/mail`, `/es/whatsapp`, `/es/computo`, `/es/monitor-de-computo`, `/es/control-de-equipo` | equivalentes en `/en/...` |

Las direcciones antiguas sin idioma (`/deploy`, `/billing`…) redirigen solas. Las de la API no cambian.
