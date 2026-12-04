---
titulo: crear proyecto laravel
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: 2026-12-03
ultimo_repaso: 2026-12-03
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - php
aliases:
  - crear proyecto laravel
---
## Crear un proyecto Laravel

Para crear un nuevo proyecto de Laravel, ejecutamos el siguiente comando en la terminal:

```shell
laravel new nombre-proyecto
````

Durante el proceso, `Laravel Installer` nos hará algunas preguntas para configurar el proyecto inicial. Seleccionaremos las siguientes opciones:

| Pregunta                                                                  | Respuesta |
| ------------------------------------------------------------------------- | --------- |
| **Which starter kit would you like to install?**                          | None      |
| **Which testing framework do you prefer?**                                | Pest      |
| **Do you want to install Laravel Boost to improve AI assisted coding?**   | No        |
| **Which database will your application use?**                             | SQLite    |
| **Would you like to run npm install --ignore-scripts and npm run build?** | Yes       |

Una vez respondidas las preguntas, Laravel creará un proyecto básico con las configuraciones seleccionadas.

**Consideraciones:**

- **Starter Kit: None:** crea el proyecto sin instalar un kit de inicio de autenticación o interfaz.
- **Pest:** establece Pest como framework para ejecutar pruebas automatizadas.
- **Laravel Boost: No:** no instala las herramientas adicionales de Laravel Boost para facilitar el desarrollo asistido por IA.
- **SQLite:** configura SQLite como sistema gestor de base de datos.
- **NPM:** instala las dependencias de JavaScript y compila los recursos del frontend.