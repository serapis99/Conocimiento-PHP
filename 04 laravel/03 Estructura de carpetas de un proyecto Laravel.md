---
titulo: "Estructura de carpetas de un proyecto Laravel"
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: "2026-12-03"
ultimo_repaso: "2026-12-03"
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - php
aliases:
  - "Estructura de carpetas de un proyecto Laravel"
---
# Estructura de carpetas de un proyecto Laravel

Laravel utiliza una estructura de directorios organizada para separar las responsabilidades de la aplicación, facilitando el desarrollo, mantenimiento y administración del proyecto.

A continuación, se describen las principales carpetas y archivos que encontramos en un proyecto Laravel.

## app

Es el corazón de nuestra aplicación. Aquí se encuentra la mayor parte del código propio del proyecto.

Entre sus principales directorios encontramos:

- `Http/Controllers`: contiene los controladores, encargados de recibir las solicitudes y coordinar las respuestas de la aplicación.
- `Models`: contiene los modelos que representan y permiten interactuar con los datos de la aplicación.
- `Providers`: contiene los proveedores de servicios, encargados de registrar y configurar componentes de la aplicación.

## bootstrap

Contiene los archivos necesarios para iniciar el framework y preparar la aplicación para su ejecución.

Entre sus principales elementos encontramos:

- `app.php`: configura y crea la instancia de la aplicación Laravel.
- `providers.php`: registra los proveedores de servicios de la aplicación.

## config

Contiene los archivos de configuración de Laravel y de los diferentes componentes utilizados en el proyecto.

Por ejemplo:

- `app.php`: configuración general de la aplicación.
- `database.php`: configuración de las conexiones a bases de datos.
- `mail.php`: configuración del servicio de correo electrónico.

## database

Contiene los elementos relacionados con la estructura y los datos de la base de datos.

- `factories`: permiten generar datos de prueba utilizando valores ficticios.
- `migrations`: contienen las instrucciones para crear, modificar o eliminar estructuras de la base de datos.
- `seeders`: permiten insertar datos iniciales o de prueba en la base de datos.

## node_modules

Contiene los paquetes y dependencias de JavaScript instalados mediante npm.

Se utilizan principalmente para herramientas de desarrollo y compilación de recursos frontend.

## public

Es el directorio público y punto de entrada de las solicitudes web.

Contiene elementos como:

- `index.php`: recibe las solicitudes web e inicia la aplicación Laravel.
- `css`: archivos CSS públicos.
- `js`: archivos JavaScript públicos.
- `images`: imágenes y otros recursos públicos.

En un servidor web como Apache, el DocumentRoot debe apuntar a esta carpeta.

## resources

Contiene los recursos utilizados para construir la interfaz de usuario de la aplicación.

Sus principales directorios son:

- `css`: archivos CSS de desarrollo.
- `js`: archivos JavaScript de desarrollo.
- `views`: contiene las vistas de Laravel, normalmente utilizando el motor de plantillas Blade.

## routes

Contiene los archivos donde definimos las rutas de nuestra aplicación.

Algunos archivos habituales son:

- `web.php`: define las rutas web, normalmente asociadas a sesiones, cookies y protección CSRF.
- `api.php`: define las rutas de API, cuando este archivo está habilitado en el proyecto.
- `console.php`: permite definir comandos de consola mediante closures.

## storage

Almacena archivos generados por la aplicación durante su ejecución.

Por ejemplo:

- Logs de errores y actividad.
- Archivos temporales.
- Archivos almacenados por los usuarios.
- Archivos generados por procesos internos.

## tests

Contiene las pruebas automatizadas de la aplicación.

Permite comprobar que las funcionalidades funcionan correctamente y detectar errores durante el desarrollo.

## vendor

Contiene las dependencias de PHP instaladas mediante Composer.

Aquí encontramos Laravel y las librerías externas que utiliza nuestro proyecto.

## Archivos importantes de la raíz

- `.env`: contiene variables de entorno y configuraciones específicas del entorno de ejecución, como credenciales de bases de datos y claves de servicios.
- `composer.json`: define las dependencias PHP y la configuración de Composer.
- `package.json`: define las dependencias y scripts de JavaScript.
- `artisan`: permite ejecutar comandos de Laravel desde la terminal.

>[!important] **Importante:** 
>la estructura puede variar dependiendo de la versión de Laravel y de los paquetes instalados. Algunos archivos y directorios son opcionales.

