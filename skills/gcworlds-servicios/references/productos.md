# Catálogo de GC Worlds y cómo ayudar con cada producto

Usa esta tabla para elegir la mejor combinación según lo que la persona quiere lograr. Si una sección no aparece en su panel, puede no estar disponible para su cuenta o su plan: dilo y no la inventes. La documentación oficial está en el panel, en "Documentación" (`/es/docs`).

## Qué quiere lograr → qué usar

| Meta de la persona | Producto recomendado |
|---|---|
| Página o sistema para su negocio sin programar (tienda, reservas, CRM, cursos, red social, gestor de tareas) | **GC Architect** |
| Publicar su app o API que ya tiene en código | **GitHub + GC Deploy** |
| Publicar algo que corre en su PC o servidor, sin IP pública | **Servidores Agentes + Servicios (Túneles)** |
| Programar o editar código desde el navegador | **GC Code** |
| Servidor de Minecraft | **GC Minecraft** |
| Usar su propio dominio (`miempresa.com`) | **Mis Dominios** |
| Correo con su dominio y correos automáticos | **GC Mail** (si aparece en su panel) |
| Ver tráfico y salud de sus servicios | **Métricas** e **Inicio** |
| IA para su trabajo | **Lindsay IA** |
| Acceso remoto y mantenimiento de equipos | **GC Viewer** |
| Ganar comisión invitando a otros | **Invitar Amigos** (referidos) |
| Prestar su PC a la red y recibir incentivos | **GC Compute** con cuenta de colaborador (`partner`) |

## Productos

### GC Architect (`/es/architect`)
La persona describe un sistema y la IA lo construye completo: diseño, base de datos, backend con API, frontend y publicación con HTTPS en `slug.gcworlds.com`. Después se le piden cambios por chat ("añade un buscador") y los publica de nuevo.
Cómo ayudar: convierte la idea de la persona en una buena descripción. Incluye qué hace el negocio, qué tipos de usuario hay y qué puede hacer cada uno, las pantallas o secciones y los datos que se guardan. Revisa el resultado con ella, propón mejoras concretas y pide los cambios por fases. Las generaciones de IA tienen una cuota mensual según el plan.

### GC Deploy (`/es/deploy`)
Despliega apps desde GitHub: construye, publica con subdominio o dominio propio, variables de entorno, historial, logs, métricas, reinicio, vuelta a versiones anteriores, tareas programadas y despliegue automático al subir cambios. Ver `github.md` y `exponer-servicio.md`.

### Servidores Agentes y Servicios / Túneles (`/es/servidores`, `/es/servicios`)
El agente de GC Worlds en la PC o servidor de la persona publica sus servicios (WEB, API, TCP, UDP, MINECRAFT) sin IP pública ni abrir puertos del router. Ver `exponer-servicio.md`, parte B.
Cómo ayudar: confirma que el agente esté instalado y en línea, que el servicio local responda en su puerto, y luego crea el túnel.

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

### Métricas (`/es/metricas`) e Inicio (`/es/dashboard`)
Tráfico, estado de servidores y servicios. Úsalos para diagnosticar y para mostrar resultados.

### GC Mail (`/es/mail`)
Correo empresarial con su dominio: buzones, plantillas, envíos y automatizaciones (bienvenida, factura, alertas). Si la persona no tiene la sección, dile que lo consulte con soporte.

### Lindsay IA
Servicios de IA de GC Worlds. Confirma qué parte necesita antes de usarla.

### GC Viewer
Acceso remoto y mantenimiento de equipos. Explica qué necesita instalar y guíala paso a paso.

### Soporte (`/es/soporte`) y Documentación (`/es/docs`)
Tickets con el equipo técnico y documentación oficial. Ver `reportes.md`.

### Cuenta y seguridad (`/es/cuenta`, `/es/seguridad`)
Perfil, vinculación con GitHub y Google, sesiones activas y verificación en dos pasos (MFA). Recomienda activar MFA a quien publique servicios o pague.

### Invitar Amigos (`/es/referidos`)
Enlace de referido. La persona gana una comisión cuando alguien que invitó paga un plan (por defecto, un porcentaje del primer pago; confirma el valor vigente en esa pantalla).

### Facturación y planes (`/es/billing`)
Plan actual, uso, facturas, métodos de pago, paquetes adicionales, códigos de regalo y promociones, cancelación y reembolsos. Ver `planes.md`.

## Cómo resolver lo que la persona quiere

1. **Entiende la meta, no solo la petición.** "Quiero un servidor" puede ser una tienda, una API o Minecraft. Pregunta para qué es y quién lo va a usar.
2. **Diseña el camino completo** con los productos de la tabla. Por ejemplo: GC Architect, luego Mis Dominios, luego GC Mail para la tienda de un negocio; o GitHub, luego GC Deploy, luego un dominio, luego Métricas para la API de un desarrollador.
3. **Revisa los límites del plan antes de empezar** (`GET /api/billing/plan`) para que no se atore a la mitad.
4. **Hazlo tú con su permiso:** configura, despliega y comprueba. No le dejes tareas que puedes hacer por ella.
5. **Diagnostica cuando algo falla:** lee logs, métricas y respuestas de la API, encuentra la causa, propón el arreglo y aplícalo con su confirmación. Si es un fallo de la plataforma, repórtalo (`reportes.md`).
6. **Cierra con resultado:** la dirección funcionando, cómo actualizarla y qué podría mejorar después.
