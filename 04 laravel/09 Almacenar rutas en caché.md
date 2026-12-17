---
titulo: "Almacenar rutas en caché"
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
  - "Almacenar rutas en caché"
---
# Almacenar rutas en caché (Route Cache) en Laravel

Laravel permite almacenar las rutas en caché para optimizar el rendimiento de la aplicación.

Cuando almacenamos las rutas en caché, Laravel genera un archivo con la información de las rutas registradas, evitando tener que procesarlas nuevamente en cada solicitud.

Esta optimización permite reducir el tiempo de inicialización de las rutas y mejorar el rendimiento de la aplicación.

**Recomendación:** se suele utilizar esta funcionalidad en entornos de producción, especialmente como parte del proceso de despliegue.

## Almacenar las rutas en caché

Para generar la caché de las rutas, ejecutamos el siguiente comando desde la terminal, ubicándonos en la raíz del proyecto:

```bash
php artisan route:cache
```

## Actualizar la caché de las rutas

Si modificamos, agregamos o eliminamos rutas, debemos asegurarnos de que la caché contenga la información actualizada.

Podemos hacerlo ejecutando:

```bash
php artisan route:clear
php artisan route:cache
```

- `route:clear`: elimina la caché de rutas existente.
- `route:cache`: vuelve a generar la caché utilizando las rutas actuales.

También podemos ejecutar directamente `route:cache` para regenerarla, sin necesidad de ejecutar previamente `route:clear`.

>[!important] **Importante:**
>durante el desarrollo, normalmente es preferible trabajar sin la caché de rutas para evitar confusiones cuando realizamos modificaciones. En producción, conviene generarla como parte del despliegue.

