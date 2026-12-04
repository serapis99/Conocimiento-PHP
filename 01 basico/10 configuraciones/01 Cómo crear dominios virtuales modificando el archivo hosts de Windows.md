---
titulo: Cómo crear dominios virtuales modificando el archivo hosts de Windows
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: 2026-12-03
ultimo_repaso: 2026-12-03
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - dominios
aliases:
  - Cómo crear dominios virtuales modificando el archivo hosts de Windows
---
# ¿Cómo crear dominios virtuales modificando el archivo hosts de Windows?

Para utilizar nombres de dominio personalizados en nuestro entorno de desarrollo local y acceder a nuestros proyectos escribiendo una dirección en el navegador, podemos modificar el archivo `hosts` de Windows.

Este archivo permite asociar nombres de dominio con direcciones IP específicas, evitando tener que utilizar directamente direcciones IP o `localhost`.

## Ubicación del archivo hosts

El archivo se encuentra en la siguiente ruta:

`C:\Windows\System32\drivers\etc\hosts`

## Modificar el archivo hosts

Para modificarlo debemos seguir estos pasos:

1. Abrir el Bloc de notas o un editor de texto con permisos de administrador.
2. Abrir el archivo `hosts` desde su ubicación.
3. Dirigirnos al final del archivo.
4. Agregar la dirección IP y el dominio que queremos utilizar.
5. Guardar los cambios.

Por ejemplo:

```text
127.0.0.1 blog.test
````

En este caso:

- `127.0.0.1`: es la dirección IP de nuestra propia máquina (localhost).
- `blog.test`: es el dominio personalizado que utilizaremos para acceder al proyecto.

## **Consideraciones importantes**

- Es necesario abrir el editor con permisos de administrador para poder guardar los cambios.
- Podemos agregar tantos dominios como proyectos locales necesitemos.
- El dominio debe estar configurado también en nuestro servidor web (Apache, Nginx, etc.) mediante un Virtual Host.
- El archivo `hosts` solo afecta al equipo donde se modifica; no registra dominios públicos ni los hace accesibles desde otros dispositivos.

Una vez guardado el archivo y configurado el Virtual Host, podremos escribir `http://blog.test` en el navegador para acceder a nuestro proyecto local.