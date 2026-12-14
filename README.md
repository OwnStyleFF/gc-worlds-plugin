<p align="center"><img src=".claude-plugin/icon.png" alt="GC Worlds" width="128"></p>

# GC Worlds Plugin

Ayuda a crear tu cuenta de GC Worlds, a usar sus servicios (Lindsay IA, GC Viewer y los que se lancen) y opera el panel contigo en el navegador integrado.

## Instalar

Descárgalo desde la tienda de plugins de Claude y actívalo en Claude Code. Después, dile a Claude "quiero usar GC Worlds" o "quiero crear mi cuenta".

## Qué hace

- Te guía para crear tu cuenta y entrar al panel.
- Abre el panel en el navegador integrado y puede hacer acciones contigo, paso a paso.
- Te pide confirmación antes de cualquier cambio: crear, publicar, borrar, pagar.

## Qué no hace

- No te pide tu contraseña en el chat. La escribes tú en el navegador.
- No compra ni paga nada sin tu confirmación del importe y del plan.
- No muestra datos de otros usuarios.

## Datos que envía

- Para crear tu cuenta o iniciar sesión, el plugin envía a la API de GC Worlds (`https://app.gcworlds.com/api`) tu nombre, tu correo y el tipo de cuenta. La contraseña la escribes tú directamente en el navegador.
- Las acciones que autorizas en tu cuenta se envían al mismo servicio de GC Worlds.
- El plugin no guarda estos datos. GC Worlds conserva los datos que recibe desde Claude menos de 30 días.
- No envía datos a ningún otro servicio.

## Licencia

Copyright (c) 2026 GC Worlds. Uso permitido según el archivo LICENSE; no se permite modificar ni redistribuir sin autorización de GC Worlds.
