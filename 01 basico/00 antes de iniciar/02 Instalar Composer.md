---
titulo: "Instalar Composer"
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
  - "Instalar Composer"
---
# ¿Qué es Composer?

Composer es un gestor de dependencias para PHP que permite administrar las bibliotecas y paquetes externos que necesita un proyecto.

Entre sus principales funcionalidades encontramos:

- **Instalar dependencias:** descarga e instala los paquetes necesarios para nuestro proyecto.
- **Actualizar dependencias:** permite actualizar los paquetes instalados.
- **Administrar versiones:** controla las versiones de las dependencias para mantener la compatibilidad del proyecto.
- **Autoload:** facilita la carga automática de clases PHP sin tener que incluir manualmente cada archivo.

Composer es especialmente importante al trabajar con frameworks como Laravel, ya que permite instalar el framework y administrar sus dependencias.

## Instalación de Composer en Windows

Para instalar Composer debemos seguir estos pasos:

1. Ingresamos al [sitio oficial de Composer](https://getcomposer.org/download/).
2. Descargamos el instalador para Windows (`Composer-Setup.exe`).
3. Ejecutamos el instalador y seguimos las instrucciones.
4. Cuando el instalador solicite seleccionar la ruta del ejecutable de PHP, buscamos el archivo `php.exe` que viene incluido en XAMPP.

La ruta habitual es:

`C:\xampp\php\php.exe`

5. Continuamos con la instalación hasta finalizar el proceso.

### Verificar la instalación

Una vez instalado Composer, abrimos una terminal (CMD o PowerShell) y ejecutamos:

```bash
composer -V
````

Si la instalación fue exitosa, se mostrará la versión de Composer instalada.

También podemos verificar que PHP esté disponible ejecutando:

```
php -v
```

>[!important] **Importante:** 
>al seleccionar el PHP de XAMPP durante la instalación, Composer utilizará esa instalación de PHP para ejecutar sus operaciones. Por eso debemos asegurarnos de que su versión sea compatible con el framework que vamos a desarrollar.