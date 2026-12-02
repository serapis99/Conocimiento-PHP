---
titulo: "instalar node - npm"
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
  - "instalar node - npm"
---
# ¿Por qué instalar Node.js y npm para trabajar con Laravel?

Aunque Laravel es un framework de PHP, también necesita herramientas del ecosistema JavaScript para gestionar y preparar los recursos del frontend.

Para esto utilizamos Node.js y npm.

## ¿Qué son Node.js y npm?

- **Node.js:** es un entorno de ejecución que permite ejecutar JavaScript fuera del navegador. Laravel lo utiliza para ejecutar herramientas de desarrollo frontend.
- **npm (Node Package Manager):** es el gestor de paquetes que permite instalar, actualizar y administrar las dependencias de JavaScript de un proyecto.

## ¿Para qué los utiliza Laravel?

Laravel utiliza principalmente Vite para procesar y preparar los recursos del frontend.

Entre sus funcionalidades encontramos:

- **Compilar CSS:** procesa y prepara los estilos de nuestra aplicación.
- **Procesar JavaScript:** prepara los archivos JavaScript para utilizarlos en el navegador.
- **Optimizar recursos:** genera archivos preparados para producción.
- **Servidor de desarrollo:** permite visualizar los cambios realizados durante el desarrollo sin tener que compilar manualmente cada modificación.

Por ejemplo, cuando utilizamos Tailwind CSS, Vue o React, podemos necesitar instalar dependencias adicionales mediante npm.

## Instalación de Node.js y npm en Windows

1. Ingresamos al sitio oficial de [Node.js](https://nodejs.org/en/download).
2. Descargamos el instalador para Windows.
3. Ejecutamos el instalador.
4. Seguimos las instrucciones de instalación, conservando las opciones predeterminadas.
5. Finalizamos la instalación.

>[!important] **Importante:** 
>npm se instala junto con Node.js, por lo que no necesitamos descargarlo por separado.

## Verificar la instalación

Abrimos una terminal (CMD o PowerShell) y ejecutamos los siguientes comandos:
Verificar Node.js:

```bash
node -v
````

Verificar npm:

```
npm -v
```

Si ambos comandos muestran sus respectivas versiones, significa que la instalación fue exitosa.

## **Utilización dentro de Laravel**

Una vez creado nuestro proyecto Laravel, ingresamos a su directorio desde la terminal y ejecutamos:

```
npm install
```

Este comando lee el archivo `package.json` e instala las dependencias necesarias del frontend.

Para iniciar el servidor de desarrollo de Vite ejecutamos:

```
npm run dev
```

Para generar los recursos optimizados para producción ejecutamos:

```
npm run build
```

>[!note] **Nota:** 
>Node.js y npm no reemplazan a PHP ni a Composer. Cada herramienta cumple una función diferente dentro del desarrollo de Laravel.