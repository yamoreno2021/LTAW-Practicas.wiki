# Práctica 4 – Servidor de Chat como Aplicación de Escritorio (Electron)

## Descripción General

Se convierte el servidor de chat de la práctica 3 en una aplicación de escritorio nativa usando Electron. El objetivo es permitir que cualquier usuario pueda ejecutarla y disponer del servidor sin conocimientos técnicos.

## Tecnologías Utilizadas

- **Electron** – Plataforma de escritorio (Chromium + Node.js)
- **Express** – Servidor HTTP
- **Socket.IO** – Comunicación en tiempo real
- **QRCode** – Generación de código QR de la URL
- **HTML/CSS/JS** – Interfaz visual de administración

## Estructura del Proyecto

```
LTAW-Practicas/P4/
├── public/
│   ├── client.html
│   └── client.js
│   └── styles.css
│   └── send.png
│   └── discord.ico
├── index.html
├── index.js
├── styleGUI.css
├── main.js
└── package.json
```

## Funcionalidad de la GUI

- Muestra:
  - Versiones de Node, Electron, Chrome
  - Plataforma, arquitectura, núcleos CPU y RAM
  - URL para conectarse al chat
  - Código QR
- Permite:
  - Enviar un mensaje de prueba a todos los clientes
  - Abrir el navegador directamente desde la GUI

## Eventos Entre Procesos
De | A | Evento | Acción
-- | -- | -- | --
Renderer | Main | test-message | Envía mensaje a todos
Renderer | Main | open-browser | Abre navegador con la URL
Main | Renderer | init | Envía info técnica y QR
Main | Renderer | message-log | Muestra mensajes en log GUI
Main | Renderer | user-count | Muestra nº de usuarios



## Empaquetado

Utilizando `electron-builder`:

```bash
npm run dist
```

Se genera un `.AppImage` para Linux. Para otros sistemas cambiar la opción `"target"` en el `package.json`.

## Comandos Soportados

Ver `/help` en el chat para:

- `/nick` para cambiar nombre
- `/list` para ver usuarios conectados
- `/ping`, `/date`, `/clear`, etc.

## Cómo Ejecutar

```bash
npm install
npm start
```

## Observaciones

- La app es accesible por todos los dispositivos de la red
- Escanea el código QR para conectarte desde el móvil fácilmente

## Manual de Usuario

* La app abre una ventana con estadísticas del sistema

* Escanea el QR desde un móvil para conectarte al chat

* Usa el botón para abrir la interfaz del chat en el navegador

* Puedes usar comandos desde el chat del navegador igual que en la Práctica 3

* Al cerrar la app, el servidor se detiene

## Mejoras implementadas
- ✅ Especificaciones del servidor (ordenador)
- ✅ Código QR de la URL
- ✅ Modificación del package.json para el empaquetado de la aplicación
- ✅ Botón para abrir el navegador y unirse al WebChat

## Explicación del Código

### Estructura General

- **`main.js`**: proceso principal de Electron. Inicia servidor HTTP + WebSocket, abre ventana y comunica con la GUI.
- **`index.html`**: interfaz visual de administración.
- **`index.js`**: proceso de renderizado. Recibe información desde `main.js` y la representa visualmente.
- **`styleGUI.css`**: estilos inspirados en Discord.

### Flujo de la Aplicación

1. **Inicio**: `main.js` arranca Express + Socket.IO y abre una ventana GUI con Electron.
2. **Cálculo y envío de datos**:
   - Dirección IP y puerto.
   - Código QR generado con `qrcode`.
   - Información del sistema (CPU, RAM, plataforma...).
   - Todo esto se envía al render con `win.webContents.send('init', {...})`
3. **Render GUI**:
   - `ipcRenderer.on('init')`: muestra versiones, URL, QR, y especificaciones del sistema.
   - Muestra mensajes en tiempo real.
   - Botón de test dispara `ipcRenderer.invoke('test-message')` → mensaje global.

### Eventos Entre Procesos

| Origen → Destino      | Evento            | Descripción                                      |
|------------------------|-------------------|--------------------------------------------------|
| `index.js → main.js`   | `test-message`     | Envía mensaje global a todos los clientes        |
| `index.js → main.js`   | `open-browser`     | Abre navegador con la URL del chat               |
| `main.js → index.js`   | `init`             | Envia info del sistema, URL, QR, etc             |
| `main.js → index.js`   | `message-log`      | Muestra mensajes recibidos por el servidor       |
| `main.js → index.js`   | `user-count`       | Número de usuarios conectados                    |