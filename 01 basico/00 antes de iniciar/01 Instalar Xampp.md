---
titulo: "Instalar Xampp"
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: "2026-12-02"
ultimo_repaso: "2026-12-02"
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - software
  - automatizacion
aliases:
  - "Instalar Xampp"
---
# ¿Qué es XAMPP?

XAMPP es una distribución gratuita que permite instalar y configurar un entorno de desarrollo web local. Integra diferentes componentes necesarios para desarrollar y ejecutar aplicaciones web en nuestro equipo.

Entre sus principales componentes encontramos:

- **Apache:** servidor web encargado de recibir y procesar las solicitudes HTTP/HTTPS.
- **PHP:** lenguaje de programación utilizado para desarrollar aplicaciones web del lado del servidor.
- **MariaDB:** sistema de gestión de bases de datos relacional.
- **Perl:** lenguaje de programación incluido en la distribución.

## ¿Cómo elegir la versión correcta de XAMPP?

Antes de instalar XAMPP debemos verificar que las versiones de sus componentes sean compatibles con los requisitos del framework que vamos a utilizar.

El componente más importante que debemos revisar inicialmente es PHP, ya que cada framework puede exigir una versión mínima específica y determinadas extensiones.

### Ejemplo: Laravel

Para comprobar los requisitos de Laravel debemos consultar su documentación oficial:

1. Ingresamos a la documentación de Laravel.
2. Nos dirigimos a `Release Notes`.
3. Buscamos la tabla de versiones (*Support Policy*).
4. Identificamos la versión de Laravel que queremos utilizar.
5. Verificamos las versiones de PHP compatibles.

![](Adjuntos/Pasted%20image%2020261202161226.png)

Por ejemplo, Laravel 13 requiere:

- PHP 8.3 como versión mínima.
- PHP 8.3, 8.4 o 8.5 como versiones compatibles.

Por lo tanto, debemos descargar una versión de XAMPP que incluya una versión compatible de PHP. También debemos comprobar que estén disponibles las extensiones de PHP requeridas por Laravel.

## Configuración de permisos en Windows

Después de instalar XAMPP en Windows, podemos configurar su panel de control para ejecutarlo como administrador.

Esto resulta especialmente útil cuando necesitamos instalar servicios de Windows o realizar operaciones que requieren privilegios elevados.

### Pasos para ejecutar XAMPP como administrador

1. Buscamos el archivo `xampp-control.exe` dentro de la carpeta de instalación de XAMPP.
2. Hacemos clic derecho sobre el archivo.
3. Seleccionamos `Propiedades`.
4. Ingresamos a la pestaña `Compatibilidad`.
5. Activamos la opción `Ejecutar este programa como administrador`.
6. Hacemos clic en `Aplicar` y posteriormente en `Aceptar`.

![](Adjuntos/Pasted%20image%2020261202163506.png)

A partir de ese momento, el panel de control solicitará permisos de administrador cada vez que se ejecute.

>[!note] **Nota:** 
>ejecutar XAMPP como administrador no es obligatorio para todas las operaciones. Es necesario principalmente cuando se realizan acciones que requieren permisos elevados.
