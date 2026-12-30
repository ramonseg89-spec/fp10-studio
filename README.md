# FP-10 Studio

**Controlador web MIDI, Bluetooth LE y SysEx offline (PWA) para Roland FP-10.**  
Web MIDI / BLE & SysEx studio and offline Progressive Web App (PWA) controller for the Roland FP-10 digital piano.

---

## Características principales

- **Conexión USB MIDI y Bluetooth LE (BLE MIDI):** soporte directo desde navegadores compatibles (Google Chrome / Edge) con permisos completos para mensajes MIDI y **SysEx**.
- **Presets:** guarda y organiza tus configuraciones (modo, tonos, capas, síntesis, efectos y vista En Vivo), con opción de **reordenar presets**, importar/exportar en JSON y asignar atajos de teclado.
- **Capas y Mezcla:** modos hardware (**Single, Split, Dual, Twin Piano**) y **Modo Reenvío** multicapa con mapa interactivo de zonas, volumen, paneo y ráfaga Pan Native.
- **Editor de Sonido:**
  - *Controles Generales:* Brillo, Ambience, Volumen Maestro, Transposición Global, Afinación Master, 3D Phones, Key Touch y Chorus GM2.
  - *Por Canal:* Reverb, Chorus, Filtro (Cutoff/Resonance), envolvente ADSR, Vibrato LFO, Auto-Wah, Portamento/Glide, Pitch Bend Range y afinación fina.
  - *Efectos PlayFx:* **Hall (Reverb Grande)**, **Chords**, **Strums**, **Arpeggios** y **Echos (Delay)** con clonado automático del sonido y parámetros del canal activo.
- **Modo En Vivo (personalizable):**
  - Constructor estilo **MIDI Controller**: crea **Faders** (con rango Min/Max), **Botones ON/OFF** (con valores personalizados), **Pads XY** (con barrido suave opcional) y ruedas de **Pitch Bend** y **Modulación**.
  - Reordena libremente bloques predefinidos y controles personalizados.
  - **Modo Escenario** en pantalla completa con botón flotante de salida reposicionable.
  - Asignación de atajos de teclado para botones y faders.
- **Lectura inteligente (RQ1):** sincroniza parámetros del piano físico sin saturar el tráfico MIDI.
- **Laboratorio SysEx:** constructor con checksum automático, consola hex cruda y monitor con límite de mensajes configurable.
- **100% Offline (PWA):** funciona sin conexión a internet una vez instalada desde HTTPS.

---

## Cómo usar e instalar (sin internet)

1. Abre la aplicación publicada en GitHub Pages desde **Google Chrome** (en PC o tablet Android).
2. En el menú del navegador pulsa **«Instalar app»** o **«Agregar a la pantalla principal»**.
3. Al abrirla por primera vez, el *Service Worker* guarda los archivos en caché local.
4. A partir de ese momento puedes usar **FP-10 Studio sin internet** y con soporte completo de **Web MIDI + SysEx**.

> **Nota para Android:** abre siempre la app desde el enlace `https://` (o como app instalada), no directamente como archivo local (`content://`), ya que Android bloquea los permisos MIDI en archivos locales.

---

## Documentación MIDI / SysEx y laboratorio

Este repositorio también incluye (o incluirá en una carpeta dedicada):
- Un **manual de referencia** de comandos MIDI y SysEx recopilados de múltiples fuentes y validados en el Roland FP-10.
- Un **ejemplo de implementación básica** / laboratorio de pruebas utilizado para verificar qué parámetros y tramas responden correctamente en el piano físico.

---

## Estructura del proyecto

- `Docs/` — Manual de comandos MIDI/SysEx y archivo HTML de pruebas básicas.
- `index.html` — Aplicación completa **FP-10 Studio**.
- `manifest.json` — Configuración PWA para instalación como app.
- `sw.js` — *Service Worker* para funcionamiento offline.
- `icon.svg` — Icono de la aplicación.

---

## Documentación MIDI / SysEx y laboratorio

En la carpeta **[`Docs/`](./Docs/)** encontrarás:
- El **manual de referencia** con los comandos MIDI y SysEx recopilados y verificados en el Roland FP-10.
- Un **archivo HTML de prueba** (implementación básica) para experimentar directamente con los comandos y comprobar qué parámetros responden en tu piano.

---

## Requisitos

- Navegador con soporte **Web MIDI** (recomendado: **Google Chrome** en escritorio o Android).
- Cable USB MIDI (o adaptador OTG en tablet/móvil) o conexión **Bluetooth LE MIDI** compatible.
