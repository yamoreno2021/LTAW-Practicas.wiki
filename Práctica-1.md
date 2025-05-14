# Práctica 1 - Tienda Online Web con Node.js

## Descripción General

Esta práctica consiste en desarrollar una tienda online estática con HTML y CSS, servida mediante un servidor HTTP personalizado en Node.js, sin utilizar frameworks de alto nivel como Express.

La tienda presenta productos con sus respectivas imágenes, descripciones y enlaces individuales. Además, se ha implementado una mejora para listar todos los archivos del directorio de forma dinámica.

## Tecnologías Utilizadas

* **Node.js**: Motor de ejecución JavaScript para el servidor
* **Módulos HTTP y FS** de Node.js: Para manejar peticiones, respuestas y acceder a archivos
* **HTML/CSS/JS**: Para la interfaz de usuario del front-end

---
## Estructura del Proyecto

```
P1/
├── tienda.js                # Servidor Node.js
├── tienda.json             # (si aplica para /ls u otra mejora)
├── paginas/
│   ├── index.html          # Página principal
│   ├── producto1.html      # Hasta producto9.html
│   ├── error.html          # Página de error personalizada
│   ├── img/                # Imágenes de productos y favicon
│      └── icons/           # Iconos de pago y redes sociales
│   ├── styles.css          # Estilo visual
│   └── scripts.js          # Buscador en vivo
```
## Estructura del Proyecto
---

## tienda.js (Servidor Web)

* Escucha en el puerto `8001`
* Usa `http.createServer()` y `fs.readFile()` para servir archivos HTML, CSS, JS, imágenes y recursos
* Imprime por consola detalles de la solicitud y la respuesta (debugging)
* **Ruta especial `/ls`**: Genera HTML en tiempo real con el listado de todos los archivos de la carpeta principal y subcarpetas `img/` e `icons/`
* Maneja errores devolviendo una `error.html` amigable si el archivo no existe
* Asigna correctamente el tipo MIME según la extensión


## Funciones Clave del Servidor

* `print_info_req()`: muestra por consola la información de cada petición
* `print_info_res()`: muestra detalles de la respuesta enviada
* `/ls`: genera una página HTML listando los archivos y directorios


## Front-end – HTML/CSS/JS

### index.html

Contiene una cuadrícula de productos:

* Cada producto tiene imagen, descripción humorística y botón a su página
* Input de búsqueda para filtrar productos por nombre (funciona con `scripts.js`)

### productoX.html

Cada archivo muestra información extendida del producto y un botón de volver a inicio.

### styles.css

Diseño inspirado en Nintendo:

* Colores: rojo Nintendo, blanco, negro
* Layout adaptable (grid, media queries)
* Animaciones `fadeIn`, `slideDown`, `fadeInUp`

### scripts.js

Sistema de búsqueda interactiva por nombre de producto.

* Filtra productos en tiempo real según lo introducido en el input


## Mejoras Implementadas ✅

* ✅ Ruta `/ls` para listar los archivos dentro de `/paginas`
* ✅ Estilo visual responsive inspirado en Nintendo
* ✅ Animaciones CSS
* ✅ Input de búsqueda con JavaScript (sin recarga)
* ✅ Página personalizada de error 404

---

# Manual de Usuario - Práctica 1

## Objetivo

Explorar y navegar una tienda online de videojuegos simulada a través del navegador.

## Requisitos

* Tener Node.js instalado
* Abrir una terminal en la carpeta `P1`
* Ejecutar:

```bash
node tienda.js
```

## Acceso

* Abrir el navegador en:

```
http://localhost:8001
```

## Uso

### Navegar Productos

* Ver diferentes productos con descripciones y estética animada
* Pulsar "Ver más" para ver la página detallada del producto
* Botón de retorno para volver a la página principal

### Búsqueda Interactiva

* Usar la barra superior para buscar productos
* El listado se actualiza automáticamente al escribir

### Ruta Oculta

* Visitar `http://localhost:8001/ls` para ver todos los archivos servidos

### Error

* Si introduces una ruta no válida, se muestra una página personalizada de error 404

---

