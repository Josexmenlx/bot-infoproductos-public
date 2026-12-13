# Bot Infoproductos

Edición pública de una plataforma de gestión de ventas de productos digitales por WhatsApp. Permite estudiar cómo organizar conversaciones, pedidos y entregas desde una API y un panel web.

## Estructura

- **app/api** contiene el backend Express y TypeScript, con pruebas Vitest.
- **app/panel** contiene la interfaz React y Vite.
- **db/migrations** contiene el esquema incremental de PostgreSQL.
- **n8n** incluye funciones seleccionadas de conversación y conciliación de pedidos.

## Desarrollo local

Usa Node.js 22 y npm. En cada carpeta de aplicación ejecuta por separado:

~~~sh
npm ci
npm run build
npm run dev
~~~

Consulta las variables requeridas por el backend en app/api/src/config/env.ts. Usa una base de desarrollo aislada y datos ficticios. Nunca subas credenciales ni conversaciones reales.

## Alcance

Esta edición parte de una instantánea del proyecto. Omite el historial privado, la infraestructura, las exportaciones operativas y las configuraciones de producción. Las pruebas que dependen de los flujos privados necesitan adaptaciones. Esta edición aún no se ha validado de extremo a extremo.

Para reportar un problema incluye pasos reproducibles, comportamiento esperado y resultado observado con datos de ejemplo.
