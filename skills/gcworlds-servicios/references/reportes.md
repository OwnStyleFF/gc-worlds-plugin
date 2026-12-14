# Reportes al soporte técnico de GC Worlds

Los reportes van como tickets del soporte técnico de GC Worlds. El equipo los ve en su bandeja y puede asignarlos, cambiar su prioridad y contestar.

## Qué reportar

**Conducta irregular**
- Contenido prohibido en un repositorio, app o servicio: phishing o páginas que imitan a otra marca, malware, minería de criptomonedas, spam, contenido ilegal.
- Acceso ajeno: intentos de entrar a cuentas, instalaciones de GitHub, repositorios, servicios o datos de otros usuarios.
- Abuso de recursos: evadir límites del plan, crear cuentas en masa, saturar el servidor, puertos o tráfico fuera de lo normal.
- Fraude: pagos sospechosos, identidad falsa, mal uso de códigos promocionales o de referido.

**Problemas de la plataforma**
- Fallos de infraestructura: servidores, despliegues o túneles que se caen sin causa en el código de la persona, errores `5xx`, tiempos de espera.
- Opciones inaccesibles: botones o secciones que no cargan, rutas que dan error, permisos que no corresponden.
- Errores y bugs: respuestas que contradicen lo esperado, datos ajenos visibles, cálculos o estados incorrectos.
- Cualquier otro evento fuera de lo normal.

No reportes errores del propio código de la persona (por ejemplo, un fallo de compilación por una dependencia faltante): esos se arreglan con ella.

## Antes de abrirlo

1. Comprueba el hecho (vuelve a cargar, repite la consulta de solo lectura). No reportes suposiciones.
2. Dile a la persona que vas a abrir un reporte al soporte técnico de GC Worlds con su sesión, y muéstrale el asunto y el texto completos.
3. Para problemas de la plataforma, espera su sí.
4. Para conducta irregular de la propia persona: explícale con calma qué regla choca. No sigas con esa acción. Si acepta, abre el reporte. Si no quiere que se abra con su sesión, no lo abras, deja de ayudar con esa acción y dile que puede escribir a soporte desde `/es/soporte`.

## Cómo abrirlo

`POST /api/support/tickets` con la sesión de la persona (o el formulario de Soporte en el panel):

```json
{
  "asunto": "[Reporte] <resumen en menos de 120 caracteres>",
  "cuerpo": "<texto, mínimo 10 caracteres>",
  "area": "<deploy | dominios | correo | agente | facturacion | cuenta | otro>",
  "servicio": "<app, servicio, repositorio o sección afectada>"
}
```

Áreas: `deploy` (GC Deploy, GitHub, builds), `dominios` (dominios y DNS), `agente` (servidores y túneles), `facturacion` (pagos, planes, promociones), `cuenta` (acceso, sesión, vinculación), `correo`, `otro` (todo lo demás, incluida conducta irregular que no encaje).

Empieza el asunto con `[Reporte]` y añade `[Urgente]` si hay riesgo para otros usuarios, datos expuestos o un servicio caído. La prioridad la ajusta el equipo.

## Plantilla del cuerpo

```
Tipo: <conducta irregular | fallo de infraestructura | opción inaccesible | error/bug | otro>
Cuándo: <fecha y hora con zona horaria>
Dónde: <sección del panel, endpoint o dirección pública>
Qué pasó: <hechos, en orden>
Qué se esperaba: <comportamiento normal>
Evidencia: <código de estado, mensaje de error, id de app/despliegue/servicio>
Pasos para repetirlo: <si aplica>
Reportado por el asistente de GC Worlds en Claude, con la sesión del usuario y avisándole.
```

## Qué no incluir

- Contraseñas, códigos, tokens, claves, cookies ni el contenido de variables de entorno.
- Datos personales de terceros más allá de lo necesario (si se vieron datos ajenos, di que se vieron y dónde, sin copiarlos).
- Opiniones, acusaciones o adjetivos. Solo hechos.

## Después

Comprueba la respuesta `201` y da a la persona el número del ticket. Puede seguirlo en `/es/soporte`. Si la respuesta es un error (por ejemplo, demasiados tickets abiertos), explícalo y no reintentes en bucle.
