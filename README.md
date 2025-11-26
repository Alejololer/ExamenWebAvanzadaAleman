# Examen Web Avanzada - Alemán

Este proyecto es una aplicación web desarrollada con Angular como parte de un examen de desarrollo web avanzado. La aplicación incluye navegación entre páginas utilizando el enrutador de Angular.

## Características

- **Componentes**: La aplicación cuenta con dos componentes principales: Home y Acerca.
- **Navegación**: Un menú de navegación con botones que permiten cambiar entre las páginas Home y Acerca utilizando `routerLink`.
- **Rutas**: Las rutas están configuradas de manera plana en `app.routes.ts`, con redirección automática a la página Home.

## Estructura del Proyecto

- `src/app/app.component.html`: Contiene el outlet del enrutador.
- `src/app/app.routes.ts`: Configuración de las rutas de la aplicación.
- `src/app/home/`: Componente Home con su template, estilos y lógica.
- `src/app/acerca/`: Componente Acerca con su template, estilos y lógica.
- `src/app/app.config.ts`: Configuración de la aplicación, incluyendo el proveedor del enrutador.