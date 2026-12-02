---
titulo: "Instalar git"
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
  - "Instalar git"
---
# ¿Qué es Git?

Git es un sistema de control de versiones distribuido que permite registrar y administrar los cambios realizados en los archivos de un proyecto.

Es especialmente útil durante el desarrollo de aplicaciones con Laravel y PHP, ya que permite mantener un historial de modificaciones y facilitar el trabajo colaborativo.

## ¿Para qué utilizamos Git?

- **Control de versiones:** registra los cambios realizados en el proyecto.
- **Historial de modificaciones:** permite consultar versiones anteriores del código.
- **Recuperación de cambios:** facilita regresar a estados anteriores del proyecto.
- **Trabajo colaborativo:** permite que varios desarrolladores trabajen sobre un mismo proyecto.
- **Ramas (Branches):** permite desarrollar funcionalidades sin modificar directamente la rama principal.

## Instalación de Git en Windows

1. Ingresamos al sitio oficial de [Git](https://git-scm.com/install/windows).
2. Descargamos el instalador para Windows.
3. Ejecutamos el instalador y seguimos las instrucciones.
4. Finalizamos la instalación.

## Actualizar Git

Si ya tenemos Git for Windows instalado, podemos comprobar su versión ejecutando:

```shell
git --version
````

Para actualizarlo desde la terminal utilizamos:

```
git update-git-for-windows
```

Este comando busca e instala una actualización disponible de Git for Windows.

> [!important] **Importante:**
>este comando está disponible en Git for Windows. Si utilizamos otra distribución de Git, el procedimiento de actualización puede ser diferente.

## **Verificar la instalación**

Para comprobar que Git está disponible, ejecutamos:

```
git --version
```

Si la terminal muestra la versión instalada, significa que Git está disponible para utilizarlo en nuestros proyectos.