<div align="center">
  <img src="assets/icon.png" alt="Icono de ShareDoc" width="120" />
  <h1>ShareDoc</h1>
  <p><strong>Genera, imprime y comparte resúmenes de pago en PDF.</strong></p>
  <p>Aplicación móvil creada con React Native y Expo.</p>

  <p>
    <img src="https://img.shields.io/badge/Expo-SDK%2052-000020?logo=expo&logoColor=white" alt="Expo SDK 52" />
    <img src="https://img.shields.io/badge/React%20Native-0.76-20232A?logo=react&logoColor=61DAFB" alt="React Native 0.76" />
    <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=222" alt="JavaScript" />
  </p>
</div>

---

## Acerca del proyecto

**ShareDoc** es una aplicación sencilla para consultar un resumen de pago y convertirlo en un documento PDF. Desde la aplicación puedes abrir el resumen, imprimirlo, guardar el PDF en el dispositivo o compartirlo con otras aplicaciones.

> **Estado actual:** el resumen utiliza datos de ejemplo definidos en `App.js`. Por ahora, no hay formularios para editar la información ni conexión a un servicio externo.

## Funcionalidades

- Vista modal con el detalle del resumen de pago.
- Generación de un PDF con recibo, cliente, fecha y desglose del pago.
- Impresión del resumen.
- Guardado del PDF en el directorio de documentos de la aplicación.
- Compartir el PDF mediante las opciones disponibles en el dispositivo.

## Tecnologías

- [React Native](https://reactnative.dev/)
- [Expo SDK 52](https://docs.expo.dev/)
- [`expo-print`](https://docs.expo.dev/versions/v52.0.0/sdk/print/)
- [`expo-sharing`](https://docs.expo.dev/versions/v52.0.0/sdk/sharing/)
- [`expo-file-system`](https://docs.expo.dev/versions/v52.0.0/sdk/filesystem/)

## Requisitos

- [Node.js](https://nodejs.org/) (versión LTS recomendada).
- npm, incluido con Node.js.
- Para ejecutar en un dispositivo: la aplicación Expo Go compatible con el proyecto, o un emulador/simulador configurado.
- Para compilar con `expo run`: las herramientas nativas correspondientes a Android o iOS.

## Instalación y ejecución

1. Clona el repositorio y entra en el directorio:

   ```bash
   git clone https://github.com/Ffans248/sharedoc.git
   cd sharedoc
   ```

2. Instala las dependencias:

   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo de Expo:

   ```bash
   npm start
   ```

   Escanea el código QR con Expo Go o abre el proyecto en un emulador desde la interfaz de Expo.

### Comandos disponibles

| Comando | Descripción |
| --- | --- |
| `npm start` | Inicia Expo para desarrollo. |
| `npm run android` | Ejecuta el proyecto en Android con las herramientas nativas instaladas. |
| `npm run ios` | Ejecuta el proyecto en iOS con las herramientas nativas instaladas. |
| `npm run web` | Inicia la versión web de Expo. |

La impresión, el guardado y las opciones de compartir dependen de las capacidades de la plataforma y del dispositivo. Comprueba especialmente esos flujos en Android o iOS.

## Estructura del proyecto

```text
sharedoc/
├── App.js             # Interfaz y generación, impresión y gestión del PDF
├── app.json           # Configuración de Expo
├── index.js           # Punto de entrada de la aplicación
├── assets/            # Iconos e imágenes
├── android/           # Proyecto nativo de Android
└── package.json       # Dependencias y comandos
```

## Contribuir

¡Las contribuciones son bienvenidas!

1. Crea un fork del repositorio.
2. Crea una rama para tu cambio: `git checkout -b feat/mi-mejora`.
3. Realiza los cambios y verifica la aplicación localmente.
4. Envía un Pull Request con una descripción clara de la mejora.

Para cambios importantes, abre primero una issue para conversar sobre la propuesta.

## Licencia

Este repositorio todavía no incluye un archivo de licencia. Consulta al propietario antes de reutilizar o distribuir el código.

---

<div align="center">
  Hecho con ❤️ usando React Native y Expo.
</div>
