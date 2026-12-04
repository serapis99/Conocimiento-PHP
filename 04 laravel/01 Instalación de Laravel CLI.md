---
titulo: Instalación de Laravel CLI
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: 2026-12-02
ultimo_repaso: 2026-12-02
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - php
  - laravel
aliases:
  - Instalación de Laravel CLI
---
# Instalación de Laravel CLI

Laravel CLI (Command Line Interface) es una herramienta de línea de comandos que permite crear nuevos proyectos Laravel y ejecutar diferentes comandos relacionados con el framework.

## Instalación en Windows

Para instalar Laravel CLI utilizamos PowerShell y ejecutamos el siguiente comando:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
````

Este comando descarga y ejecuta el instalador oficial de Laravel.

si falla podemos usar: 

```shell
composer global require laravel/installer
```
### **Verificar la instalación**

Una vez finalizada la instalación, cerramos y volvemos a abrir la terminal para que se actualicen las variables de entorno.

Ejecutamos:

```
laravel --version
```

Si la instalación fue exitosa, veremos la versión de Laravel CLI instalada.

## **Crear un proyecto Laravel**

Una vez instalado Laravel CLI, podemos crear un nuevo proyecto utilizando:

```
laravel new nombre-proyecto
```

El instalador nos permitirá configurar diferentes opciones iniciales del proyecto, como el kit de inicio y las herramientas que queremos utilizar.

>[!important] **Importante:**
>Laravel CLI es independiente de la versión del framework. Al crear un proyecto debemos seleccionar o verificar que estamos utilizando Laravel 13.

