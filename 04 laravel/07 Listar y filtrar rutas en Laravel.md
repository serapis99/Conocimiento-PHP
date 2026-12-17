---
titulo: "Listar y filtrar rutas en Laravel"
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: "2026-12-16"
ultimo_repaso: "2026-12-16"
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - php
aliases:
  - "Listar y filtrar rutas en Laravel"
---
# Listar y filtrar rutas en Laravel

Laravel proporciona el comando `route:list` de Artisan para consultar todas las rutas registradas en la aplicación.

Para ejecutarlo, debemos ubicarnos en la raíz del proyecto, donde se encuentra el archivo `artisan`, y utilizar:

```bash
php artisan route:list
````

También podemos utilizar su versión abreviada:

```
php artisan r:l
```

Este comando muestra las rutas registradas en la aplicación, incluidas aquellas que han sido proporcionadas por paquetes de terceros.

## Filtrar rutas según su procedencia

Podemos utilizar diferentes opciones para visualizar únicamente las rutas que nos interesan.

\- **Excluir rutas de paquetes:** muestra las rutas propias de la aplicación, excluyendo las registradas por paquetes de terceros.

```
php artisan route:list --except-vendor
```

\- **Mostrar únicamente rutas de paquetes:** muestra las rutas registradas por paquetes de terceros.

```
php artisan route:list --only-vendor
```

## Filtrar rutas por URI

También podemos filtrar las rutas utilizando una parte de su URI mediante la opción `--path`.

Por ejemplo, si queremos visualizar únicamente las rutas relacionadas con cursos:

```
php artisan route:list --path=cursos
```

Esta opción permite localizar rápidamente las rutas de una sección específica de nuestra aplicación.