# Portafolio — Anddy Aguilar

Portafolio profesional estático para presentar proyectos de desarrollo Full Stack, sistemas de negocio e inteligencia artificial aplicada.

## Proyectos destacados

- **Sistema de pedidos inteligente:** repositorio con frontend React, backend Node.js/Express, dependencias de MySQL y herramientas OCR. [Código](https://github.com/Anddyaguilar/sistema-pedidos) · [Demo visual](demos/pedidos/)
- **Mostrador — ventas e inventario:** demo interactiva basada en el prototipo de ventas. Usa datos ficticios y almacenamiento local del navegador. [Repositorio original](https://github.com/Anddyaguilar/DEMO-DE-SISTEMA-) · [Demo](demos/mostrador/)
- **Sistema de ventas:** prototipo de interfaz para mostrar el flujo de un punto de venta. No está conectado a una base de datos. [Repositorio](https://github.com/Anddyaguilar/sistemas_ventas) · [Prototipo](demos/sistema-ventas/)
- **AgroTechProAI:** asistente agrícola; se enlaza una sola versión para evitar duplicados incompletos. [Repositorio](https://github.com/Anddyaguilar/agrotechproai-chatboot)

## Estructura

```
.
├── index.html
├── css/style.css
├── js/main.js
├── demos/
│   ├── mostrador/       # demo de ventas e inventario
│   ├── pedidos/         # demo visual interactiva de pedidos
│   └── sistema-ventas/  # prototipo de punto de venta
└── README.md
```

## Demos y seguridad

Las demos sirven para mostrar interacciones y diseño. Trabajan con datos ficticios del navegador y **no son un sistema de producción**. No incluyen conexión a MySQL, autenticación real ni sincronización entre usuarios. No ingreses contraseñas, datos de clientes ni información comercial real.

## Publicar con GitHub Pages

1. En GitHub, abre el repositorio **PORTAFOLIO**.
2. Entra en **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Selecciona la rama principal (`main`) y la carpeta `/(root)`; pulsa **Save**.
5. Espera a que termine la publicación. El sitio de proyecto suele quedar en `https://anddyaguilar.github.io/PORTAFOLIO/`.
6. Abre el sitio y prueba todos los enlaces de demo desde móvil y escritorio.

Las rutas a las demos son relativas, así que funcionan tanto en el sitio de proyecto de GitHub Pages como al servir la carpeta del repositorio desde un servidor estático.

## Tecnologías

HTML5, CSS3, JavaScript, React, Node.js, Express, MySQL, OCR, Git y GitHub.
