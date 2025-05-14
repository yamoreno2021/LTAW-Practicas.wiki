# Práctica 2 - Tienda Online Dinámica con Node.js

## Descripción General

En esta segunda práctica, se amplía la tienda online creada en la Práctica 1, incorporando funcionalidades dinámicas que permiten la interacción con el usuario a través de un servidor Node.js personalizado, sin uso de frameworks como Express.

### Funcionalidades implementadas:

* Registro de usuarios y login
* Carrito de la compra persistente por cookies
* Procesamiento de compras con formulario y guardado en `tienda.json`
* Búsqueda con autocompletado (JS + peticiones al servidor)
* Control de stock

## Tecnologías Utilizadas

* **Node.js**: motor de ejecución para el backend
* **HTTP y FS**: módulos nativos de Node.js para crear el servidor y acceder a ficheros
* **HTML/CSS/JavaScript**: interfaz del usuario
* **Cookies**: para mantener la sesión del usuario y el carrito
* **JSON**: como base de datos persistente (`tienda.json`)

## Estructura del Proyecto

```
P2/
├── tienda.js                # Servidor principal
├── tienda.json             # Base de datos (usuarios, productos, pedidos)
├── Pages/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   ├── carrito.html
│   ├── finalizar.html
│   ├── gracias.html
│   ├── producto.html
│   ├── usuario_no_valido.html
│   ├── error.html
│   ├── styles.css
│   ├── scripts.js
│   └── img/                # Recursos estáticos (productos, iconos)
```

## Detalles del Servidor (tienda.js)

* Escucha en el puerto `8007`
* Soporta rutas para login, registro, carrito, búsqueda y finalizar compra
* Cookies para guardar usuario logueado y contenido del carrito
* La información del sistema está centralizada en `tienda.json`
* Sistema de plantilla muy simple para insertar valores dentro de HTML (<!--USER-->, <!--CAR-->, etc)

## Base de Datos (tienda.json)

* **usuarios**: lista de objetos con nombre, nombreReal, correo, password (texto plano)
* **productos**: cada uno tiene nombre, descripción, precio, stock, imagen
* **pedidos**: se guarda nombre de usuario, dirección, tarjeta, productos (nombre y cantidad)

## Páginas del Front-end

### index.html

* Muestra todos los productos disponibles
* Buscador con autocompletado (3+ caracteres)
* Productos renderizados desde `tienda.json`

### producto.html

* Página individual del producto
* Muestra nombre, descripción, stock, precio
* Botón "añadir al carrito" si hay stock y el usuario está logueado

### login.html

* Formulario de acceso con nombre de usuario y contraseña
* Redirige al index con cookie si es correcto

### register.html

* Formulario para registrar nuevos usuarios (nombre, correo, contraseña)
* Validación de contraseña doble

### carrito.html

* Muestra contenido del carrito
* Permite modificar cantidades (+ / -)
* Verifica disponibilidad de stock

### finalizar.html

* Formulario para introducir dirección y número de tarjeta
* Valida datos y guarda pedido en `tienda.json`
* Redirige a `gracias.html`

### gracias.html

* Página de confirmación tras una compra exitosa

### error.html

* Página personalizada para errores 404

## Scripts y Estilo

* `scripts.js`: lógica de autocompletado con AJAX a `/buscar`
* `styles.css`: estética inspirada en Nintendo, responsivo, animaciones, grid de productos

## Mejoras Implementadas ✅

* ✅ Registro y login con contraseña
* ✅ Carrito persistente y editable
* ✅ Verificación de stock en compra
* ✅ Guardado de pedidos en `tienda.json`
* ✅ Búsqueda con autocompletado en tiempo real
* ✅ Plantillas HTML con placeholders dinámicos
* ✅ Estilo visual responsive con animaciones

## Manual de Usuario

### Requisitos

* Tener Node.js instalado
* Ejecutar:

```bash
node tienda.js
```

* Acceder a:

```
http://localhost:8007
```

### Registro y Login

* Puedes registrarte con un nombre, correo y contraseña
* Luego, iniciar sesión desde el login para poder comprar

### Navegar y Comprar

* Explora la tienda y accede a productos
* Añade productos al carrito (si hay stock)
* Finaliza la compra rellenando dirección y tarjeta

### Administración

* Usuario `root` tiene acceso a todos los productos y puede simular compras

### Errores

* Si introduces un usuario no válido, verás `usuario_no_valido.html`
* Si accedes a una ruta inexistente, carga `error.html`

