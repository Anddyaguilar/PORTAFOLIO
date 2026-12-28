# Portafolio — Anddy Aguilar

Portafolio profesional estático para presentar proyectos de desarrollo Full Stack, sistemas de negocio e inteligencia artificial aplicada.

## Proyectos destacados

- **Mostrador — ventas e inventario:** demo original tomada del repositorio DEMO-DE-SISTEMA-, conservando su HTML, CSS y JavaScript. Incluye acceso por roles de demostración, ventas, caja, inventario, compras, clientes, devoluciones, historial, usuarios, configuración e impresión de tickets. Los datos se guardan en localStorage; no es un sistema de producción. [Repositorio original](https://github.com/Anddyaguilar/DEMO-DE-SISTEMA-) · [Demo dentro del portafolio](demos/mostrador/)
- **Sistema de pedidos:** el repositorio contiene una aplicación React y backend Node/Express, pero para ejecutarla se deben instalar dependencias y configurar su servidor y base de datos. Por eso se enlaza el código original en lugar de presentar una demo estática distinta. [Código](https://github.com/Anddyaguilar/sistema-pedidos)
- **Sistema de ventas:** repositorio pendiente de completar; actualmente no contiene los archivos de aplicación necesarios para una demo funcional. [Repositorio](https://github.com/Anddyaguilar/sistemas_ventas)
- **AgroTechProAI:** se muestra una sola versión del asistente agrícola para evitar duplicar repositorios.

## Estructura

    .
    ├── index.html
    ├── css/style.css
    ├── js/main.js
    ├── demos/
    │   └── mostrador/
    │       ├── index.html
    │       ├── css/styles.css
    │       └── js/app.js
    └── README.md

## Demo original de Mostrador

La carpeta demos/mostrador/ conserva el código de interfaz original del repositorio de ventas e inventario. Se mantuvieron los archivos HTML, CSS y JavaScript y sus rutas relativas.

Credenciales de demostración incluidas en el código original: usuario admin, contraseña 1234; también se describen los usuarios de demostración en la pantalla de acceso. Son credenciales públicas y no deben usarse en producción.

La aplicación guarda información en localStorage del navegador. No sincroniza datos entre dispositivos ni usuarios y no tiene servidor/base de datos conectados. Utiliza solo datos ficticios.

## Publicar con GitHub Pages

1. Abre el repositorio PORTAFOLIO.
2. Entra en Settings → Pages.
3. En Build and deployment, selecciona Deploy from a branch.
4. Selecciona la rama main y la carpeta /(root); pulsa Save.
5. Cuando finalice la publicación, comprueba el sitio en https://anddyaguilar.github.io/PORTAFOLIO/.

## Tecnologías presentes en los proyectos

HTML, CSS, JavaScript, React, Node.js, Express, MySQL y OCR (según cada repositorio).
