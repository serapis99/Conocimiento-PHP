---
titulo: Cómo crear un Virtual Host en XAMPP con Apache
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: 2026-12-03
ultimo_repaso: 2026-12-03
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - php
  - virtual-host
aliases:
  - Cómo crear un Virtual Host en XAMPP con Apache
---
# ¿Cómo crear un Virtual Host en XAMPP con Apache?

Los Virtual Hosts permiten configurar diferentes dominios locales para acceder a distintos proyectos desde el navegador, utilizando un mismo servidor Apache.

## Ubicación del archivo de configuración

Para configurar nuestros Virtual Hosts en XAMPP, debemos dirigirnos a la siguiente ruta:

`C:\xampp\apache\conf\extra`

En esta ubicación buscamos el archivo:

`httpd-vhosts.conf`

Abrimos el archivo con un editor de texto y agregamos las siguientes configuraciones al final:

## Configuración básica

```apache
# Mantener el comportamiento al escribir localhost
<VirtualHost *:80>
    ServerName localhost
    DocumentRoot "C:/xampp/htdocs"
</VirtualHost>

# Configuración para el dominio blog.test
<VirtualHost *:80>
    ServerName blog.test
    DocumentRoot "C:/xampp/htdocs/laravel/blog/public"
</VirtualHost>
````

### **Explicación de las directivas**

- `VirtualHost *:80`: indica que Apache atenderá las solicitudes recibidas por el puerto 80.
- `ServerName`: establece el nombre de dominio que permitirá identificar el Virtual Host.
- `DocumentRoot`: especifica la carpeta desde la cual Apache servirá los archivos del proyecto.

En proyectos Laravel, debemos apuntar el `DocumentRoot` a la carpeta `public`, ya que es el punto de entrada de la aplicación.

## **Habilitar la configuración de Virtual Hosts**

Antes de reiniciar Apache, debemos verificar que el archivo principal de configuración de Apache (`httpd.conf`) incluya la siguiente directiva:

```
Include conf/extra/httpd-vhosts.conf
```

Si aparece comentada con `#`, debemos quitarlo para habilitar la configuración.

## **Aplicar los cambios**

Una vez guardados los cambios:

1. Abrimos el panel de control de XAMPP.
2. Detenemos Apache.
3. Iniciamos Apache nuevamente.

Si la configuración es correcta, podremos acceder a nuestro proyecto escribiendo la siguiente dirección en el navegador:

`http://blog.test`

>[!important] **Importante:** 
>el dominio `blog.test` también debe estar registrado en el archivo `hosts` de Windows, asociado a la dirección `127.0.0.1`.

