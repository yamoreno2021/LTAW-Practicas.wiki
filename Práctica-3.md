
# Práctica 3 – Aplicación Web de Chat

## Descripción General

Esta aplicación permite a varios usuarios comunicarse en tiempo real desde sus navegadores. El servidor gestiona conexiones, usuarios y mensajes. La interfaz de usuario web se sirve mediante Express y se comunica con el servidor a través de Socket.IO.

## Tecnologías Utilizadas

- **Node.js** – Motor del servidor
- **Express** – Servir archivos estáticos y la página web
- **Socket.IO** – Comunicación en tiempo real con WebSockets
- **HTML/CSS/JS** – Interfaz del cliente

## Estructura del Proyecto

```
LTAW-Practicas/P3/
├── public/
│ ├── client.html # Interfaz del cliente
│ ├── client.js # Lógica JS cliente
│ └── styles.css # Estilos del chat
│ └── send.png # Botón de envio
│ └── discord.ico # Icono de discord
├── webChat.js # Servidor con Express + Socket.IO
├── package.json
```

## Comandos Disponibles


## Explicación del Código

### Estructura General

- **`webChat.js`**: servidor Node.js con Express + Socket.IO. Maneja conexiones, comandos y difusión de mensajes.
- **`public/client.html`**: interfaz web del cliente de chat.
- **`public/client.js`**: lógica del cliente: conexión al servidor, comandos, mensajes privados, typing, etc.

### Flujo de Conexión

1. Al conectarse un cliente, se le asigna un nombre aleatorio.
2. Se notifica a los demás usuarios.
3. Se muestra un mensaje de bienvenida.
4. Se actualiza la lista de usuarios.

### Comandos Implementados

Los comandos se interpretan desde el servidor:
```
/help    – Muestra todos los comandos disponibles
/list    – Muestra los usuarios conectados
/hello   – Saludo del servidor
/date    – Fecha y hora actuales
/nick <nombre> – Cambia tu nombre
/ping    – Mide la latencia con el servidor
/clear   – Limpia tu pantalla actual
```

### Características Adicionales

- **Mensajes privados**: los usuarios pueden enviarse mensajes individuales.
- **Indicador de escritura**: mediante los eventos `typing` y `stop_typing`.
- **Lista de usuarios conectados**: se actualiza en tiempo real.

## Mejoras Aplicadas

- ✅ Nicknames personalizados
- ✅ Comandos disponibles desde cualquier chat
- ✅ Estado de escritura
- ✅ Mensajes privados con formato `[Privado] [Emisor → Receptor]: mensaje` solo dando click a otro usuario
- ✅ Muestra de latencia (/ping)
- ✅ Limpieza de chat local (/clear)

## Cómo Ejecutar

```bash
npm install
node webChat.js
```

Luego acceder desde el navegador a: `http://localhost:8080` o con la IP local si se desea conectar desde otra máquina.

## Manual de Usuario
* Se te asigna un nombre automático como Usuario-XXXX

* Puedes cambiar tu nombre con /nick NombreNuevo

* Usa /help para ver los comandos

* Al darle click al nombre de otro usuario puedes escribirle de manera privada
