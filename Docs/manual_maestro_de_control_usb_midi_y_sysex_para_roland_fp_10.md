# Manual Maestro de Control USB-MIDI y SysEx: Roland FP-10

> **Propósito**: Referencia técnica integral para desarrollo de software de control vía **USB-MIDI** y **Bluetooth MIDI** para el piano digital **Roland FP-10**.
> **Criterio de consolidación**: Contiene **toda** la información técnica extraída de los manuales y capturas de ingeniería inversa. Se eliminan únicamente clones exactos del mismo comando, pero se **conservan todos los métodos alternativos** para controlar un mismo parámetro (SysEx propietario Roland `28 12` / `19 12` vs. SysEx Universal/GM2 vs. MIDI CC vs. RPN). Todo lo que **no funciona, es dudoso o presenta conflictos** se conserva íntegro en la **Sección 8**.

## 0. Etiquetas de Estado y Reglas Críticas de Arquitectura

* **`[VERIFICADO]`**: Probado directamente en hardware Roland FP-10 con respuesta confirmada.

* **`[REPORTADO / APP]`**: Extraído de ingeniería inversa de *Roland Piano App 1.5.9 / Piano Partner 2 / FP-10 Controller / FP-10 Unlocked*.

* **`[CONFLICTO / NOTA]`**: Comportamiento que varía según el modo activo o presenta diferencias entre pruebas de campo.

* **`[NO SOPORTADO / SIN CONFIRMAR]`**: Confirmado que no funciona en el FP-10 o sin verificación en hardware real (conservado en la Sección 8).

### Reglas Críticas antes de Enviar Bytes

1. **Solo USB-MIDI**: El puerto USB del FP-10 **no** transporta audio digital.

2. **Canal Principal (`Ch 4` vs `Ch 1`) `[CONFLICTO]`**:

   * En control MIDI directo (*FP-10 Unlocked* y pruebas de campo), el sonido nativo del panel físico responde en el **Canal 4 (`n = 3h`, `PANEL_CH = 4`)**. Si se envían cambios de tono a los canales 1, 2 o 3, cambiarán partes secundarias o zonas de división.

   * En trazas de la app oficial (*Single / Split / Dual / Twin*), el piano reporta y recibe en **Canal 1** (principal), **Canal 3** (Split izq. / Twin) y **Canal 6** (Dual capa 2).

   * *Nota de arquitectura (Roland Piano App 1.5.9)*: La app oficial no usa CCs estándar (`CC 7`/`CC 11`) en modo remoto (solo dentro del reproductor SMF); toda su gestión remota usa SysEx `DT1`. Sin embargo, el sintetizador responde a ambos esquemas cuando los envían apps de terceros.

3. **Timing y Throttling**:

   * **Ráfagas / Bluetooth MIDI**: Espaciar mensajes en lote (*batch*) al menos **1.2 ms** entre sí para evitar saturación del búfer inalámbrico.

   * **Selección de tono por CC**: Intercalar **\~20 ms** entre `CC 0`, `CC 32` y `PC`. Antes de usar el banco GM2 (`Bank MSB = 121`), es recomendable enviar `GM2 System On` (`F0 7E 7F 09 03 F7`).

   * **Enganche de nota post-PC**: Enviar una nota inaudible (`Nota 60, vel = 1` y liberación inmediata) **\~80 ms** después del `PC` si el tono no conmuta hasta recibir nota.

   * **Polling inicial (`RQ1`)**: Esperar $\ge$ **200 ms** tras abrir el puerto MIDI antes de solicitar estado inicial.

4. **Arquitectura de Canal Espejo (`MIRROR_CH`, Canales 14–16)**:

   * Para asistentes de interpretación (Arpegiador, Eco, Strum) sobre el sonido del panel, asignar un canal libre buscando en orden descendente desde el **Canal 16** y clonar el tono + CCs de `Ch 4`.

   * Si la función requiere reemplazar el sonido directo, silenciar el Canal 4 enviando `CC 7 = 0` (`effVol(4) = 0` / `B3 07 00`) y restaurarlo automáticamente al cerrar o cambiar de pestaña (`pagehide`).

## 1. Matriz Comparativa: Métodos Alternativos por Parámetro

| Parámetro | Método A: SysEx Propietario Roland (`DT1`) | Método B: SysEx Universal / GM2 | Método C: MIDI CC / RPN Estándar | Diferencia Operativa | 
| ----- | ----- | ----- | ----- | ----- | 
| **Volumen** | `28 12 01 00 02 13` (`0..100`) `[REPORTADO]` | Master Vol: `F0 7F 7F 04 01 00 vv F7` (`0..127`) `[REPORTADO]` | `CC 7` (Parte) / `CC 11` (Expresión) `[CONFLICTO]` | `DT1` cambia volumen maestro **y actualiza los LEDs físicos**. Universal cambia audio global sin LEDs. `CC 7`/`11` actúan por canal. | 
| **Brillo / Filtro** | `28 12 01 00 02 1C` (`-10..+10`, offset `40h`) **o** `19 12 01 00 00 0A` (`40h` neutro) `[REPORTADO]` | — | `CC 74` (Cutoff, `0..127`, `40h` neutro) `[VERIFICADO]` | `DT1` ajusta el parámetro global *Brilliance*. `CC 74` actúa sobre el filtro pasa-bajos del canal. | 
| **Transposición** | `28 12 01 00 03 07` (escritura) / `01 00 01 01` (lectura/app) (`-6..+5`, offset `40h`) `[REPORTADO]` | Master Coarse Tune: `F0 7F 7F 04 04 00 vv F7` (`-24..+24`, offset `64`) `[REPORTADO]` | RPN `00 02` (Channel Coarse Tune) `[REPORTADO]` | `DT1` emula el Transpose del panel. Universal es global (independiente y coexiste con DT1). RPN es por canal. | 
| **Afinación Fina** | `28 12 01 00 02 18` (2 bytes, 415.3–466.2 Hz, `256 = 440Hz`) `[REPORTADO]` | Master Fine Tune: `F0 7F 7F 04 03 lsb msb F7` (`-100..+99.99 cents`) `[REPORTADO]` | RPN `00 01` (Channel Fine Tune) `[REPORTADO]` | `DT1` opera en Hz. Universal y RPN operan en cents (14 bits). | 
| **Selección de Tono** | `28 12 01 00 02 07` (Single), `0A` (Split), `0D` (Dual) — 3 bytes `[Cat, 0, Idx]` `[REPORTADO]` | — | `CC 0` (MSB) + `CC 32` (LSB) + `PC` `[VERIFICADO]` | `DT1` selecciona tonos del panel/app. `CC+PC` asigna tonos por canal (requiere nota de enganche). | 
| **Reverb / Ambience** | `28 12 01 00 02 1A` (`0..10`) `[REPORTADO]` | *(Tipo/Tiempo NO soportado)* | `CC 91` (Reverb Send, `0..127`) `[VERIFICADO]` | `DT1` ajusta *Ambience* global. `CC 91` ajusta envío por canal. | 
| **Metrónomo** | `28 12 01 00 03 1A` (On/Off) / `01 00 05 09` (Toggle) `[REPORTADO]` | — | *(Sin equivalente CC estándar)* | Exclusivo por SysEx propietario Roland. | 
| **Silencio / Pánico** | — | — | `CC 120` (`Bn 78 00`) `[VERIFICADO]` / `CC 123` (`Bn 7B 00`) | `CC 120` corta audio y colas de reverb al instante sin esperar *release*. | 

## 2. Mensajes MIDI Estándar (Canal, CC y RPN)

Notación: `n` = canal MIDI en hexadecimal (`0h` = Ch 1 ... `3h` = Ch 4 ... `Fh` = Ch 16).

### 2.1 Comandos 100% Verificados en Hardware `[VERIFICADO]`

| Categoría | Comando | Trama Hexadecimal | Rango / Detalle Verificado | 
| ----- | ----- | ----- | ----- | 
| **Nota** | Note On | `9n kk vv` | `kk`: `00h–7Fh` (C4 = `3Ch` / 60). `vv`: `01h–7Fh`. | 
| **Nota** | Note Off | `8n kk 00` o `9n kk 00` | Liberación limpia de voz (`9n kk 00` recomendado). | 
| **Pruebas Nota** | C4 / Dinámica / Acorde / Sostenida | `9n 3C 64` $\rightarrow$ `8n 3C 00` (C4) · `9n 3C 19` (p) vs `9n 3C 7A` (ff) · `9n 3C 5F`, `9n 40 5F`, `9n 43 5F` (Do Mayor) · `9n 39 64` $\rightarrow$ `8n 39 00` (A3) | Respuesta tímbrica diferenciada por velocidad y polifonía simultánea sin latencia. | 
| **Pánico** | All Sound Off (`CC 120`) | `Bn 78 00` | Corta audio y colas de reverb inmediatamente sin esperar *release*. | 
| **Reset** | Reset All Controllers (`CC 121`) | `Bn 79 00` | Restablece pedales, modulación y pitch bend. | 
| **Tono** | Bank Select MSB + LSB + PC | `Bn 00 mm` $\rightarrow$ `Bn 20 ll` $\rightarrow$ `Cn pp` | `pp` es `00h–7Fh` (Prog 1–128). **Regla de suspensión**: Bank Select queda retenido en memoria hasta recibir `Cn pp`. | 
| **Tono** | Pitch Bend (14-bit) | `En ll mm` | Centro: `En 00 40`. Max+: `En 7F 7F` (+8191 / +2 semis). Max-: `En 00 00` (-8192 / -2 semis). | 
| **Pedal** | Hold 1 / Sustain (`CC 64`) | `Bn 40 7F` (On) / `Bn 40 00` (Off) | Sostiene notas prolongando su decaimiento. | 
| **Pedal** | Sostenuto (`CC 66`) | `Bn 42 7F` (On) / `Bn 42 00` (Off) | Retiene solo notas pulsadas al activar. | 
| **Pedal** | Soft / Una Corda (`CC 67`) | `Bn 43 7F` (On) / `Bn 43 00` (Off) | Atenúa volumen y suaviza agudos. | 
| **Filtro** | Cutoff Frequency (`CC 74`) | `Bn 4A vv` | `00h–7Fh` (`40h` = 64 neutro; `00h` opaco, `7Fh` abierto). | 
| **Efecto** | Reverb Send (`CC 91`) | `Bn 5B vv` | `00h–7Fh`. | 
| **Efecto** | Chorus Send (`CC 93`) | `Bn 5D vv` | `00h–7Fh`. Efecto más prominente en tonos de piano acústico y EP. | 

**Tramas Hex Completas Verificadas en Canal 4 (`n = 3`) para los 4 Grand Pianos**:

* **Grand Piano 1**: `B3 00 00` $\rightarrow$ `B3 20 44` $\rightarrow$ `C3 00`

* **Grand Piano 2**: `B3 00 10` $\rightarrow$ `B3 20 43` $\rightarrow$ `C3 00`

* **Grand Piano 3**: `B3 00 04` $\rightarrow$ `B3 20 40` $\rightarrow$ `C3 00`

* **Grand Piano 4**: `B3 00 08` $\rightarrow$ `B3 20 42` $\rightarrow$ `C3 01`

### 2.2 Controladores CC de Síntesis, Envolvente y Mezcla `[REPORTADO]`

| CC (Dec / Hex) | Parámetro | Valor Neutro / Off | Ejemplo Ch 4 (`B3`) | Descripción | 
| ----- | ----- | ----- | ----- | ----- | 
| `CC 1` (`01h`) | Modulation | `00h` (0) | `B3 01 00` | Profundidad de modulación (destino configurable vía GM2). | 
| `CC 5` (`05h`) | Portamento Time | `00h` (0) | `B3 05 00` | Tiempo de deslizamiento entre notas. | 
| `CC 7` (`07h`) | Volume `[CONFLICTO]` | `64h` (100) / `7Fh` | `B3 07 64` | Volumen de parte (`0..127`). `B3 07 00` silencia el sonido nativo del panel. | 
| `CC 10` (`0Ah`) | Pan | `40h` (64) | `B3 0A 40` | `00h` Izq (`B3 0A 00` / `B0 0A 00`), `40h` Centro, `7Fh` Der (`B3 0A 7F` / `B0 0A 7F`). | 
| `CC 11` (`0Bh`) | Expression | `7Fh` (127) | `B3 0B 7F` | Expresión dinámica subordinada al volumen. | 
| `CC 16` (`10h`) | GP 1 (Tremolo) | `00h` (0) | `B3 10 00` | Oscilación de volumen por LFO (requiere mapeo GM2, Sec. 3.2). Excluyente con Auto-Wah en uso simétrico. | 
| `CC 17` (`11h`) | GP 2 (Auto-Wah) | `00h` (0) | `B3 11 00` | Oscilación de filtro por LFO (requiere mapeo GM2, Sec. 3.2). Excluyente con Tremolo en uso simétrico. | 
| `CC 65` (`41h`) | Portamento Switch | `00h` (0) | `B3 41 00` | `00h` Off / `7Fh` On (`B3 41 7F`). | 
| `CC 71` (`47h`) | Resonance | `40h` (64) | `B3 47 40` | Realce armónico en la frecuencia de corte. | 
| `CC 72` (`48h`) | Release Time | `40h` (64) | `B3 48 40` | Tiempo de extinción al soltar la tecla. | 
| `CC 73` (`49h`) | Attack Time | `40h` (64) | `B3 49 40` | Tiempo de rampa inicial del sonido. | 
| `CC 75` (`4Bh`) | Decay Time | `40h` (64) | `B3 4B 40` | Tiempo de caída inicial de la envolvente. | 
| `CC 76` (`4Ch`) | Vibrato Rate | `40h` (64) | `B3 4C 40` | Velocidad del LFO interno: $f(v) = 4.5 \times e^{(v - 64)/10}\text{ Hz}$ (`64` = 4.5 Hz; cada +10 multiplica por \~2.7). | 
| `CC 77` (`4Dh`) | Vibrato Depth | `40h` (64) | `B3 4D 40` | Amplitud de la modulación de vibrato. | 
| `CC 78` (`4Eh`) | Vibrato Delay | `40h` (64) | `B3 4E 40` | Retardo antes del inicio del vibrato. | 
| `CC 123` (`7Bh`) | All Notes Off | `00h` (0) | `B3 7B 00` | Apaga notas activas en el canal. | 

### 2.3 Secuencia de Limpieza de 16 Canales y Ejemplo de Split/Dual `[REPORTADO]`

Antes de cargar una escena multitimbral nueva, se barren los 16 canales (`n = 0..F`, 48 mensajes en total) y luego se envía `GM2 System On`:

1. `Bn 40 00` (Sustain = 0)

2. `Bn 7B 00` (All Notes Off)

3. `Bn 78 00` (All Sound Off)

4. `F0 7E 7F 09 03 F7` (`GM2 System On`)

**Ejemplo observado de Split/Dual (captura de ingeniería inversa)**:

* **Ch 1 (Bajo)**: `B0 00 79` $\rightarrow$ `B0 20 00` $\rightarrow$ `C0 20` (Acoustic Bass), Vol `B0 07 6E` (110), Reverb `B0 5B 14` (20).

* **Ch 2 (Piano)**: `B1 00 79` $\rightarrow$ `B1 20 00` $\rightarrow$ `C1 00` (Grand Piano), Vol `B1 07 69` (105).

* **Ch 4 (Panel)**: `B3 00 00` $\rightarrow$ `B3 20 44` $\rightarrow$ `C3 00` (Grand Piano 1), Vol `B3 07 64` (100) o `B3 07 00` (silenciado).

### 2.4 Secuencias RPN (Registered Parameter Numbers) `[REPORTADO]`

Siempre cerrar con RPN Null (`CC 101 = 127`, `CC 100 = 127`):

* **Pitch Bend Range (`RPN 00 00h`) `[CONFLICTO]`** — Ej. 2 semitonos en Ch 4:
  `B3 65 00` $\rightarrow$ `B3 64 00` $\rightarrow$ `B3 06 02` (0..24 semis) $\rightarrow$ `B3 26 00` $\rightarrow$ `B3 65 7F` $\rightarrow$ `B3 64 7F`

* **Channel Fine Tuning (`RPN 00 01h`)** — Ej. neutro (0 cents = `40h 00h`, rango -100 a +100 cents en 14 bits) en Ch 4:
  `B3 65 00` $\rightarrow$ `B3 64 01` $\rightarrow$ `B3 06 40` (MSB) $\rightarrow$ `B3 26 00` (LSB) $\rightarrow$ `B3 65 7F` $\rightarrow$ `B3 64 7F`

* **Channel Coarse Tuning / Transpose (`RPN 00 02h`)** — Ej. neutro (0 semis = `40h`, rango -24 a +24 semis) en Ch 4:
  `B3 65 00` $\rightarrow$ `B3 64 02` $\rightarrow$ `B3 06 40` (`64 + semis`) $\rightarrow$ `B3 26 00` $\rightarrow$ `B3 65 7F` $\rightarrow$ `B3 64 7F`

* **Modulation Depth Range (`RPN 00 05h`)**:
  `Bn 65 00` $\rightarrow$ `Bn 64 05` $\rightarrow$ `Bn 06 <semis 0..4>` $\rightarrow$ `Bn 26 <cents_lsb>` $\rightarrow$ `Bn 65 7F` $\rightarrow$ `Bn 64 7F`

## 3. SysEx Universales y General MIDI 2 (GM2)

### 3.1 Identidad, Modos y Afinación Global

| Comando | Trama Hexadecimal | Estado | Notas | 
| ----- | ----- | ----- | ----- | 
| **Identity Request** | `F0 7E 10 06 01 F7` | `[VERIFICADO]` | Solicita firma del hardware. | 
| **Identity Reply (RX)** | `F0 7E 10 06 02 41 19 03 00 00 10 01 00 00 F7` | `[VERIFICADO]` | Confirma Roland (`41h`), Familia FP-10 (`19h 03h`). | 
| **GM1 System On** | `F0 7E 7F 09 01 F7` | `[VERIFICADO]` | Activa modo GM1 (ignora Bank Select). | 
| **GM2 System On** | `F0 7E 7F 09 03 F7` | `[VERIFICADO]` | Activa modo GM2 multitimbral. | 
| **Master Volume** | `F0 7F 7F 04 01 00 <vv> F7` | `[REPORTADO]` | `vv`: `00h–7Fh`. No actualiza LEDs del panel. | 
| **Master Fine Tune** | `F0 7F 7F 04 03 <lsb> <msb> F7` | `[REPORTADO]` | 14-bit (`-100..+99.99 cents`, centro `00 40`). | 
| **Master Coarse Tune** | `F0 7F 7F 04 04 00 <vv> F7` | `[REPORTADO]` | `vv`: `64 + semitonos` (`40h` = 0). | 

### 3.2 Controller Destination (LFO Wobble y Mod Strip) `[REPORTADO]`

Trama GM2: `F0 7F 7F 09 03 0n <cc> <pp> <rr> F7`

* `pp`: `0` Pitch Directo, `1` Cutoff Directo, `2` Volumen Directo, `3` LFO Pitch, `4` LFO Filter, `5` LFO Volume.

**LFO Wobble (`CC 16` / `CC 17`)**:

* **Tremolo**: `cc = 10h` (`CC 16`), `pp = 05h` (LFO Volume) $\rightarrow$ hasta \~18 dB de oscilación.

* **Auto-Wah**: `cc = 11h` (`CC 17`), `pp = 04h` (LFO Filter) $\rightarrow$ 20–34 dB de oscilación de agudos.

**Perfiles de Mod Strip (`MOD_DESTS`, `cc = 01h` / `CC 1`)** — Vector `[pp=0, pp=1, pp=2, pp=3, pp=4, pp=5]`:

* `vibrato`: `[64, 64, 64, 11, 0, 0]` | `deepVibrato`: `[64, 64, 64, 40, 0, 0]`

* `wah`: `[64, 64, 64, 0, 64, 0]` | `tremolo`: `[64, 64, 64, 0, 0, 80]`

* `darker`: `[64, 28, 64, 0, 0, 0]` | `swell`: `[64, 64, 110, 0, 0, 0]` | `fifth`: `[71, 64, 64, 0, 0, 0]`

### 3.3 Scale Tuning (Temperamentos Históricos) `[REPORTADO]`

Trama: `F0 7E 7F 08 08 <ff> <gg> <hh> <12 bytes C..B> F7` (cada nota: `40h` = 0 cents, rango `00h` = -64 cents a `7Fh` = +63 cents). Para aplicar a una tonalidad específica (`tempKey`), rotar circularmente el arreglo con `temperedCents(base, key)`.

* **Equal**: `[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]`

* **Just**: `[0, 11.7, 3.9, 15.6, -13.7, -2, -9.8, 2, 13.7, -15.6, 17.6, -11.7]`

* **Pythagorean**: `[0, 13.7, 3.9, -5.9, 7.8, -2, 11.7, 2, -7.8, 5.9, -3.9, 9.8]`

* **Meantone**: `[0, -24, -6.8, 10.3, -13.7, 3.4, -20.5, -3.4, -27.4, -10.3, 6.8, -17.1]`

* **Werckmeister III**: `[0, -9.8, -7.8, -5.9, -9.8, -2, -11.7, -3.9, -7.8, -11.7, -3.9, -7.8]`

* **Kirnberger III**: `[0, -9.8, -6.8, -5.9, -13.7, -2, -9.8, -3.4, -7.8, -10.3, -3.9, -11.7]`

* **Maqam Rast (Árabe)**: `[0, 0, 0, 0, -50, 0, 0, 0, 0, 0, 0, -50]`

## 4. SysEx Propietario Roland (`Piano App` / `FP-10 Controller` / `Piano Designer`) `[REPORTADO / APP]`

### 4.1 Formato de Trama, Codificación 7-Bit, Checksum y Polling Inicial

```
F0 41 <DEV_ID> 00 00 00 <MODEL> <CMD> <ADDR_4B> <DATA_OR_SIZE> <CHK> F7

```

* **`DEV_ID`**: `10h` por defecto (si no responde, usar `00h` como broadcast).

* **`MODEL`**: `28h` (Roland Piano App / FP-10 Controller) o `19h` (Piano Designer / parámetros internos FP-10).

* **`CMD`**: `11h` (`RQ1` lectura) | `12h` (`DT1` escritura / respuesta).

* **Codificación Multi-byte (7-bit)**:

  * **2 Bytes (14 bits)**: `MSB = v // 128`, `LSB = v % 128` $\rightarrow$ Reconstrucción: `v = (MSB * 128) + LSB`.

  * **3 Bytes (Tono/Canción)**: `[Categoría, Número // 128, Número % 128]`.

* **Checksum**: $\text{CHK} = \left(128 - \left(\sum(\text{ADDR} + \text{DATA}) \bmod 128\right)\right) \bmod 128$.

```
function checksum(body) {
  const sum = body.reduce((acc, byte) => acc + byte, 0);
  return (128 - (sum % 128)) % 128;
}

```

* **Handshake obligatorio (`Remote On`)** antes de enviar comandos `DT1`:
  `F0 41 10 00 00 00 28 12 01 00 03 06 01 75 F7`

* **Secuencia de Polling Inicial (`RQ1`, esperar** $\ge 200\text{ ms}$ **tras abrir puerto)**:

  * **Bloque completo (`block`)**: Dirección `01 00 02 00h`, tamaño `30` bytes (`1Eh`).

  * **Volumen Maestro (`01 00 02 13`, 1B)**: `F0 41 10 00 00 00 28 11 01 00 02 13 00 00 00 01 69 F7`

  * **Tempo Metrónomo (`01 00 01 08`, 2B)**: `F0 41 10 00 00 00 28 11 01 00 01 08 00 00 00 02 74 F7`

  * **Estado Metrónomo (`01 00 01 0F`, 1B)**: `F0 41 10 00 00 00 28 11 01 00 01 0F 00 00 00 01 6D F7`

* **Lista Blanca de Escritura (`WRITABLE Set`)**: En *FP-10 Controller*, por seguridad del firmware se restringen las escrituras `DT1` a las 17 direcciones verificadas de estado/modo/tono/ajuste global para evitar corrupción de memoria.

### 4.2 Mapa Completo de Direcciones (`MODEL = 28h`)

#### Bloque `01 00 01 xx` — Solo Lectura (`RQ1`)

| Nombre | Dirección | Bytes | Rango / Codificación | 
| ----- | ----- | ----- | ----- | 
| `songToneLanguage` | `01 00 01 00` | 1 | `0..127` (Idioma/codificación de texto) | 
| `keyTransposeRO` (`tpRead`) | `01 00 01 01` | 1 | `58..69` (`val - 64` = `-6..+5` semis, offset `40h`) | 
| `songTransposeRO` | `01 00 01 02` | 1 | `0..127` (Transposición de canción) | 
| `sequencerStatus` | `01 00 01 03` | 1 | `0..127` (Estado interno del secuenciador) | 
| `sequencerMeasure` | `01 00 01 05` | 2 | 14-bit (`MSB*128 + LSB`, compás actual) | 
| `sequencerTempoNotation` | `01 00 01 07` | 1 | `3` (Corchea), `4` (Negra), `7` | 
| `sequencerTempoRO` | `01 00 01 08` | 2 | `10..500` BPM (14-bit) | 
| `sequencerBeatNumerator` | `01 00 01 0A` | 1 | `1..127` (Numerador de compás) | 
| `sequencerBeatDenominator` | `01 00 01 0B` | 1 | `1..127` (Denominador de compás) | 
| `sequencerPartSwAccomp` | `01 00 01 0C` | 1 | `0` Off, `1` On, `2` Sin Datos | 
| `sequencerPartSwLeft` | `01 00 01 0D` | 1 | `0` Off, `1` On, `2` Sin Datos | 
| `sequencerPartSwRight` | `01 00 01 0E` | 1 | `0` Off, `1` On, `2` Sin Datos | 
| `metronomeStatus` | `01 00 01 0F` | 1 | `0` Off / `1` On (emite `DT1` espontáneo) | 
| `headphonesConnection` | `01 00 01 10` | 1 | `0` Desconectado / `1` Conectado | 
| `ambienceTypeAvailable` | `01 00 01 11` | 1 | `0` No Disponible / `1` Disponible | 

#### Bloque `01 00 02 xx` — Lectura y Escritura (`R/W`)

| Nombre | Dirección | Bytes | Rango / Codificación | 
| ----- | ----- | ----- | ----- | 
| `keyBoardMode` (`mode`) | `01 00 02 00` | 1 | `0` Single, `1` Split, `2` Dual, `3` Twin Piano | 
| `splitPoint` | `01 00 02 01` | 1 | `35..95` (Notas B1 a E6; límite superior izquierdo) | 
| `splitOctaveShift` (`leftShift`) | `01 00 02 02` | 1 | `-2..+2` octavas (`octava + 64`, offset `40h`) | 
| `splitBalance` | `01 00 02 03` | 1 | `-8` (Izq) a `+8` (Der) (offset `40h`; rango `0..127`) | 
| `dualOctaveShift` (`dualShift`) | `01 00 02 04` | 1 | `-2..+2` octavas para Tono 2 (`octava + 64`) | 
| `dualBalance` | `01 00 02 05` | 1 | `-8` (Tono 1) a `+8` (Tono 2) (offset `40h`; fórmula `64 + (panel - 9) * 3`) | 
| `twinPianoMode` (`twin`) | `01 00 02 06` | 1 | `0` Pair (estéreo mezclado) / `1` Individual (L/R separados) | 
| `toneForSingle` (`tone`) | `01 00 02 07` | 3 | Tripleta `[Cat, 0, Idx]` | 
| `toneForSplit` (`leftTone`) | `01 00 02 0A` | 3 | Tripleta `[Cat, 0, Idx]` | 
| `toneForDual` (`dualTone`) | `01 00 02 0D` | 3 | Tripleta `[Cat, 0, Idx]` | 
| `songNumber` | `01 00 02 10` | 3 | Tripleta `[cat, msb, lsb]` (Canción interna) | 
| `masterVolume` (`volume`) | `01 00 02 13` | 1 | `0..100` (`00h–64h`, actualiza LEDs físicos) | 
| `masterVolumeLimit` | `01 00 02 14` | 1 | `0..100` (Límite máximo de volumen) | 
| `allSongPlayMode` | `01 00 02 15` | 1 | `0..127` (Reproducción continua) | 
| `splitRightOctaveShift` | `01 00 02 16` | 1 | `octava + 64` (Octava zona derecha en Split) | 
| `dualTone1OctaveShift` | `01 00 02 17` | 1 | `octava + 64` (Octava tono primario en Dual) | 
| `masterTuning` (`tuning`) | `01 00 02 18` | 2 | `9..518` (offset `256` = `02h 00h` = 440.0 Hz; $\text{Hz} = (4144 + \text{raw}) / 10$, 415.3–466.2 Hz) | 
| `ambience` | `01 00 02 1A` | 1 | `0` (Off) a `10` (Máx) | 
| `headphones3DAmbience` | `01 00 02 1B` | 1 | `0` Off / `1` On (3D para auriculares) | 
| `brilliance` | `01 00 02 1C` | 1 | `-10` (`36h`) .. `0` (`40h`) .. `+10` (`4Ah`) | 
| `keyTouch` | `01 00 02 1D` | 1 | `0` Fix, `1` Super Light, `2` Light, `3` Medium, `4` Heavy, `5` Super Heavy | 
| `transposeMode` | `01 00 02 1E` | 1 | `0` Ambos, `1` Teclado, `2` Song | 
| `metronomeBeat` | `01 00 02 1F` | 1 | `0`=2/2, `1`=3/2, `2`=2/4, `3`=3/4, `4`=4/4, `5`=5/4, `6`=6/4, `7`=7/4, `8`=3/8, `9`=6/8, `10`=8/8, `11`=9/8, `12`=12/8 | 
| `metronomePattern` | `01 00 02 20` | 1 | `0..7` (Patrón rítmico del metrónomo) | 
| `metronomeVolume` | `01 00 02 21` | 1 | `0` (Off), `1..10` | 
| `metronomeTone` | `01 00 02 22` | 1 | `0` Click, `1` Elec, `2` JP, `3` EN | 
| `metronomeType` | `01 00 02 25` | 1 | `0` Metrónomo, `1` Ritmo | 

#### Bloque `01 00 03 xx` (Escritura Inmediata `DT1`) y `01 00 05 xx` (Botones)

| Nombre | Dirección | Bytes | Valores / Acción | 
| ----- | ----- | ----- | ----- | 
| `applicationMode` | `01 00 03 00` | 1 | `0` / `1` (Modo integración app) | 
| `scorePageTurn` | `01 00 03 02` | 1 | `0` Off / `1` On (Cambio de página vía pedal) | 
| `connection` (`remote`) | `01 00 03 06` | 1 | `00h` Off / `01h` Remote On (Handshake) | 
| `keyTransposeWO` (`tpWrite`) | `01 00 03 07` | 1 | `semis + 64` (`-6..+5`, offset `40h`) | 
| `songTransposeWO` | `01 00 03 08` | 1 | `semis + 64` (Transposición de canción) | 
| `sequencerTempoWO` | `01 00 03 09` | 2 | `[bpm // 128, bpm % 128]` (`10..500` BPM) | 
| `tempoReset` | `01 00 03 0B` | 1 | `1` (Restablece tempo por defecto) | 
| `metronomeSwitch` | `01 00 03 1A` | 1 | `0` Off, `1` On, `2` On Next | 
| `playbackReadyRequest` | `01 00 03 1D` | 1 | `1` (Prepara motor sin enviar `GM2 System On`) | 
| `sequencerREW` | `01 00 05 00` | 1 | `00h` impacto / `01h` mantener (Rebobinar) | 
| `sequencerFF` | `01 00 05 01` | 1 | `00h` / `01h` (Avance rápido) | 
| `sequencerReset` | `01 00 05 02` | 1 | `00h` (Volver al compás 1) | 
| `sequencerTempoDown` | `01 00 05 03` | 1 | `00h` (-1 BPM) | 
| `sequencerTempoUp` | `01 00 05 04` | 1 | `00h` (+1 BPM) | 
| `sequencerPlayStopToggle` | `01 00 05 05` | 1 | `00h` (Play / Pausa) | 
| `metronomeSwToggle` | `01 00 05 09` | 1 | `00h` (Conmuta Metrónomo On/Off) | 
| `sequencerTempoDownBy10` | `01 00 05 0C` | 1 | `00h` (-10 BPM) | 
| `sequencerTempoUpBy10` | `01 00 05 0D` | 1 | `00h` (+10 BPM) | 

### 4.3 Tramas Exactas de Metrónomo y Alternativas (`MODEL = 19h` y `28h`)

* **Metrónomo On (`01 00 03 1A`)**: `F0 41 10 00 00 00 28 12 01 00 03 1A 01 61 F7`

* **Metrónomo Off (`01 00 03 1A`)**: `F0 41 10 00 00 00 28 12 01 00 03 1A 00 62 F7`

* **Metrónomo Toggle (`01 00 05 09`)**: `F0 41 10 00 00 00 28 12 01 00 05 09 00 71 F7`

* **Tempo 120 BPM (`01 00 03 09`)**: `F0 41 10 00 00 00 28 12 01 00 03 09 00 78 7B F7`

* **Brilliance (`MODEL = 19h`)**: `F0 41 10 00 00 00 19 12 01 00 00 0A <VAL> <CHK> F7` (Neutro `40h` $\rightarrow$ `F0 41 10 00 00 00 19 12 01 00 00 0A 40 35 F7`).

* **App Transpose (`MODEL = 28h`, dirección `01 00 01 01`)**: `F0 41 10 00 00 00 28 12 01 00 01 01 <VAL> <CHK> F7` (Neutro `40h` $\rightarrow$ `F0 41 10 00 00 00 28 12 01 00 01 01 40 3D F7`).

## 5. Tráfico RX Emitido por el FP-10 al Usar Controles Físicos / Apps

* **Transposición desde teclado físico**: Emite `F0 41 10 00 00 00 28 12 01 00 01 01 <VAL> <CHK> F7` (`3F 3E` = -1, `40 3D` = 0, `41 3C` = +1).

* **Cambio de modo (Piano App)**:

  * Single: `B0 07 7F` (Ch 1 Vol 127)

  * Split: `B0 07 7F` (Ch 1) + `B2 07 7F` (Ch 3)

  * Dual: `B0 07 7F` (Ch 1) + `B5 07 7F` (Ch 6)

  * Twin: `Bank 0·68·1` + `Vol 127` en Ch 1 y Ch 3.

## 6. Catálogo de Tonos Confirmados que SÍ Funcionan (40 Tonos) `[VERIFICADO]`

> Estos **40 tonos** están 100% confirmados en hardware mediante `CC 0 (MSB) · CC 32 (LSB) · PC (1-128)`. El resto de los 159 tonos del catálogo de *FP-10 Unlocked* se conservan íntegros en la **Sección 8.2**.

### 6.1 Tonos Nativos del Panel (14 Verificados)

| Nombre | Descripción | `MSB·LSB·PC` | 
| ----- | ----- | ----- | 
| **Grand Piano 1** | Panel tone 1 | `0·68·1` | 
| **Grand Piano 2** | Panel tone 2 | `16·67·1` | 
| **Grand Piano 3** | Panel tone 3 | `4·64·1` | 
| **Grand Piano 4** | Panel tone 4 | `8·66·2` | 
| **E. Piano 1** | Panel tone 5 | `16·67·5` | 
| **E. Piano 2** | Panel tone 6 | `0·70·6` | 
| **Harpsichord 1** | Panel tone 7 | `0·66·7` | 
| **Harpsichord 2** | Panel tone 8 | `8·66·7` | 
| **Vibraphone** | Panel tone 9 | `0·0·12` | 
| **Jazz Organ 1** | Panel tone 10 | `0·70·19` | 
| **Church Organ 1** | Panel tone 11 | `0·66·20` | 
| **Strings 1** | Panel tone 12 | `0·71·50` | 
| **Strings 2** | Panel tone 13 | `0·64·49` | 
| **Jazz Scat** | Panel tone 15 | `0·65·55` | 

### 6.2 Tonos GM2 Verificados (22 Tonos)

| Nombre | Categoría / Equivalencia | `MSB·LSB·PC` | 
| ----- | ----- | ----- | 
| **Piano 1** | Same sound as Grand Piano 1 | `121·0·1` | 
| **Piano 2** | Same sound as Grand Piano 4 | `121·0·2` | 
| **Piano 3** | Same sound as Grand Piano 1 | `121·0·3` | 
| **Honky-tonk** | Piano | `121·0·4` | 
| **Clav.** | Piano | `121·0·8` | 
| **Celesta** | Chromatic percussion | `121·0·9` | 
| **Santur** | Same sound as Nylon-str.Gt | `121·0·16` | 
| **Organ 1** | Organ | `121·0·17` | 
| **Perc.Organ 1** | Same sound as Jazz Organ 1 | `121·0·18` | 
| **Accordion 1** | Organ | `121·0·22` | 
| **Nylon-str.Gt** | Guitar | `121·0·25` | 
| **Steel-str.Gt** | Guitar | `121·0·26` | 
| **AcousticBass** | Bass | `121·0·33` | 
| **FingeredBass** | Bass | `121·0·34` | 
| **PizzicatoStr** | Strings | `121·0·46` | 
| **Choir 1** | Ensemble | `121·0·53` | 
| **Voice** | Ensemble | `121·0·54` | 
| **Synth Voice** | Ensemble | `121·0·55` | 
| **Square Lead2** | Variation | `121·1·81` | 
| **Sine Lead** | Variation | `121·2·81` | 
| **Fantasia** | Synth pad | `121·0·89` | 
| **Warm Pad** | Synth pad | `121·0·90` | 

### 6.3 Tonos de Modelos Superiores Roland (4 Verificados)

| Nombre | Origen / Familia | `MSB·LSB·PC` | 
| ----- | ----- | ----- | 
| **'60s EP** | Piano · from bigger Rolands | `24·65·5` | 
| **ChurchOrgan2** | Organ · from bigger Rolands | `8·69·20` | 
| **SymphonicStr2** | Ensemble · from bigger Rolands | `1·65·50` | 
| **A. Bass+Cymbl** | Bass · from bigger Rolands | `0·66·33` | 

### 6.4 Selección Alternativa por SysEx `DT1` (`[Cat, 0, Idx]`) `[REPORTADO]`

Destinos: `01 00 02 07h` (Single/Tono 1), `01 00 02 0Ah` (Split Izq), `01 00 02 0Dh` (Dual Tono 2).

| Categoría | Códigos SysEx (`[Cat, 0, Idx]`) y Tonos | 
| ----- | ----- | 
| **Cat 0 (Pianos/Claves)** | `00 00 00` Grand Piano 1 · `00 00 01` Grand Piano 2 · `00 00 02` Grand Piano 3 · `00 00 03` Grand Piano 4 · `00 00 04` Ragtime Piano · `00 00 05` Harpsichord 1 · `00 00 06` Harpsichord 2 | 
| **Cat 1 (E.Pianos/Chrom)** | `01 00 00` E.Piano 1 · `01 00 01` E.Piano 2 · `01 00 02` E.Piano 3 · `01 00 03` Clav · `01 00 04` Vibraphone · `01 00 05` Celesta · `01 00 06` Synth Bell | 
| **Cat 2 (Strings/Org/Gtr/Bass)** | `02 00 00` Strings 1 · `02 00 01` Strings 2 · `02 00 02` Harp · `02 00 03` Jazz Organ 1 · `02 00 04` Jazz Organ 2 · `02 00 05` Church Organ 1 · `02 00 06` Church Organ 2 · `02 00 07` Accordion · `02 00 08` Choir 1 · `02 00 09` Jazz Scat · `02 00 0A` Choir 2 · `02 00 0B` Choir 3 · `02 00 0C` Synth Pad · `02 00 0D` Nylon-str Gtr · `02 00 0E` Steel-str Gtr · `02 00 0F` Decay Strings · `02 00 10` Decay Choir · `02 00 11` Decay Choir Pad · `02 00 12` Acoustic Bass · `02 00 13` A.Bass + Cymbal · `02 00 14` Fingered Bass · `02 00 15` Thum Voice | 
| **Ocultos (Off-Panel)** | `04 00 00` Saw / Square Lead · `05 00 00` Sine Wave | 

## 7. Arquitectura de Software, Transporte y Referencia de UI

### 7.1 Conexión Web MIDI, WebSocket y BLE MIDI

* **Web MIDI API y Fallback**: Solicitar `navigator.requestMIDIAccess({ sysex: true })`; si falla o es denegado, conmutar automáticamente a `{ sysex: false }` (mantiene notas y CC operativos).

* **Autodescubrimiento de Puertos**: Filtrar puertos con `/fp-?10|roland|digital piano/i`, ignorando puertos virtuales/pasivos (`through|thru`), y validar con `Identity Request` (`F0 7E 10 06 01 F7`).

* **Envío por Lotes (`batch`, 1.2 ms)**:

```
batch(msgs) {
  const t0 = performance.now();
  msgs.forEach((m, i) => midi.send(m, t0 + i * 1.2));
}

```

* **Helper Local PC (WebSocket)**: En Windows/escritorio para BLE MIDI de bajo nivel, conectar vía `ws://localhost:8710/ws`.

* **Web Bluetooth (BLE MIDI)**:

  * **Servicio UUID**: `03b80e5a-ede8-4b33-a751-6ce34ec4c700`

  * **Característica UUID**: `7772e5db-3868-4112-a1a9-f2669d106bf3`

  * **Fragmentación MTU (máx. 20 bytes)**:

```
function packetize(msg, max = 20) {
  const t = Math.floor(performance.now()) & 0x1FFF;
  const hdr = 0x80 | ((t >> 7) & 0x3F);
  const ts = 0x80 | (t & 0x7F);
  if (msg[0] !== 0xF0) return [[hdr, ts, ...msg]];
  const pk = []; let cur = [hdr, ts, 0xF0];
  for (const b of msg.slice(1, -1)) {
    if (cur.length >= max) { pk.push(cur); cur = [hdr]; }
    cur.push(b);
  }
  if (cur.length + 2 > max) { pk.push(cur); cur = [hdr]; }
  cur.push(ts, 0xF7); pk.push(cur);
  return pk;
}

```

### 7.2 Arquitectura de Interfaz, Scheduler y PlayFx (*FP-10 Unlocked*)

* **Scheduler de Tiempo Real**: Usa un **Web Worker** en segundo plano con ventana `lookahead` de **40 ms** e intervalo de verificación de **15 ms** para evitar desaceleraciones en pestañas en segundo plano.

* **Barra Superior**: Indicador LED de conexión, `Scenes` (exportable en URL `#scene=<Base64>`), `All off` (`Esc` $\rightarrow$ `CC 120`), instalador PWA offline, selector de tema (`Light / Dark`).

* **Vistas**:

  1. `Sounds`: Selector de destino (`Piano's own sound` Ch 4 o `+ New layer`), 16 chips de filtro y previsualización (arpegio Do-Mi-Sol-Do8).

  2. `Layers`: Capas/Splits, silenciar Ch 4 (`CC 7 = 0`) y **Quick Setups**: *Grand piano + strings*, *Electric piano + pad*, *Cathedral organ + choir*, *Orchestra*, *Bass | piano split* (hasta F#3), *Jazz trio*, *Synth bass + lead*, *Drum pads (left hand)*, *Vibes & strings*, *Piano with echoes*, *Left-hand arpeggio*, *Organ with tremolo*.

  3. `Mixer`: 16 tiras (`Pan`, `Reverb`, `Chorus`, `Volume`, `Mute`, `Shape`) + panel `Designer` por canal (`Filter`, `Envelope`, `Vibrato`, `Tremolo/Auto-Wah`, `Glide`, `Pitch`, `Expression`, `Mod Strip Does`).

  4. `Player`: Reproductor SMF (`.mid`) con muteo de canales.

  5. `Effects & PlayFx`:

     * **Chords**: Intervalos fijos (Octavas, Quinta Power Chord, Mayores, Menores, 7ma, Maj7, Sus4) o armónicos en escala mayor (Tercera armónica o Tríada en clave).

     * **Arp**: Patrones (*Up*, *Down*, *UpDown*, *Played*, *Random*), divisiones rítmicas (`1/2` a `1/32`), octavas (`1..3`), `Gate %` y `Hold/Latch`.

     * **Strum**: Retardo ajustable en ms (`speed`) y dirección (*up*, *down*, *alternate*).

     * **Echo**: Repeticiones sincronizadas al BPM con atenuación de velocidad (`fade %`) y transposición (`shift` en semitonos).

  6. `Lab`: Temperamentos (*Scale Tuning*), Inspector Log / Decodificador Hexadecimal, consola SysEx, remapeo de curvas de velocidad antes de `Note On`.

* **Dock Virtual**: Teclado de 88 teclas (`A0` MIDI 21 a `C8` MIDI 108, etiquetas `C1..C8`), Bend Strip con retorno automático (`spring`), Mod Strip, Octava (`Z`/`X`), Sustain (`Espacio`).

## 8. Apartado de Funciones y Tonos que NO Funcionan, Conflictivos o Sin Confirmar `[NO SOPORTADO / SIN CONFIRMAR]`

> **Nota**: Esta sección conserva íntegramente toda la información de los manuales que se ha confirmado que **no funciona en el Roland FP-10** o que **no está verificada** en hardware real, para que no se pierda como referencia técnica.

### 8.1 Funciones y Comandos No Soportados o con Conflictos

1. **Drums / Canal 10 (`DRUM_CH`) `[NO SOPORTADO]`**:

   * Los kits de batería GM2 (`Bank MSB = 120`) y el módulo `Drums` (*Key-Based Assembly* para Bombo nota 36, Redoblante 38, Hi-Hat 42, Toms y Platillos) **no funcionan** en el FP-10.

   * El comando SysEx de edición de percusión por tecla `F0 7F 7F 0A 01 09 <key> <param> <val> F7` (`param`: `07h` Volumen, `0Ah` Pan, `5Bh` Reverb, `5Dh` Chorus) **no funciona** en este modelo.

2. **Reverb Type / Time por SysEx `[NO SOPORTADO]`**:

   * La cámara de reverberación del FP-10 es fija en ROM; los mensajes SysEx para cambiar tipo o tiempo de reverb no tienen efecto.

3. **Conflictos en pruebas de campo aisladas (`manual5`) `[CONFLICTO]`**:

   * En pruebas de campo aisladas, `CC 7` (volumen continuo de parte) y `RPN 00 00h` (Pitch Bend Sensitivity) presentaron fallas de respuesta, aunque sí aparecen implementados en *FP-10 Unlocked* y en trazas de apps.

### 8.2 Resto del Catálogo de 159 Tonos (119 Tonos No Confirmados / Sin Muestras Dedicadas en FP-10)

* **Panel Tone 14 (No incluido en la lista de 40 verificados)**:

  * **Synth Pad / Warm Pad**: `0·64·90`

* **Pianos GM2 y Variaciones (19 tonos)**:

  * `121·1·1` Piano 1w · `121·2·1` Piano 1d · `121·1·2` Piano 2w · `121·1·3` Piano 3w · `121·1·4` Honky-tonk w · `121·0·5` E.Piano 1 · `121·1·5` Detuned EP 1 · `121·2·5` Vintage EP · `121·3·5` '60s E.Piano · `121·0·6` E.Piano 2 · `121·1·6` Detuned EP 2 · `121·2·6` St.FM EP · `121·3·6` EP Legend · `121·4·6` EP Phase · `121·0·7` Harpsi. · `121·1·7` Coupled Hps. · `121·2·7` Harpsi.w · `121·3·7` Harpsi.o · `121·1·8` Pulse Clav.

* **Percusión Cromática (7 tonos)**:

  * `121·0·10` Glockenspiel · `121·0·11` Music Box · `121·0·12` Vibraphone · `121·1·12` Vibraphone w · `121·0·13` Marimba · `121·1·13` Marimba w · `121·0·14` Xylophone

* **Órganos (14 tonos)**:

  * `121·1·17` TremoloOrgan · `121·2·17` '60s Organ · `121·3·17` Organ 2 · `121·1·18` Chorus Organ · `121·2·18` Perc.Organ 2 · `121·0·19` Rock Organ · `121·0·20` Church Org.1 · `121·1·20` Church Org.2 · `121·2·20` Church Org.3 · `121·0·21` Reed Organ · `121·1·21` Puff Organ · `121·1·22` Accordion 2 · `121·0·23` Harmonica · `121·0·24` Bandoneon

* **Guitarras (20 tonos)**:

  * `121·1·25` Ukulele · `121·2·25` Nylon Gt o · `121·3·25` Nylon Gt 2 · `121·1·26` 12-str.Gt · `121·2·26` Mandolin · `121·3·26` Steel+Body · `121·0·27` Jazz Guitar · `121·1·27` Hawaiian Gt · `121·0·28` Clean Guitar · `121·1·28` Chorus Gt 1 · `121·2·28` Mid Tone Gt · `121·0·29` Muted Guitar · `121·1·29` Funk Guitar1 · `121·2·29` Funk Guitar2 · `121·3·29` Chorus Gt 2 · `121·0·30` Overdrive Gt · `121·1·30` Guitar Pinch · `121·0·31` DistortionGt · `121·1·31` Gt Feedback1 · `121·2·31` Dist.Rtm Gt

* **Bajos (14 tonos)**:

  * `121·1·34` Finger Slap · `121·0·35` Picked Bass · `121·0·36` FretlessBass · `121·0·37` Slap Bass 1 · `121·0·38` Slap Bass 2 · `121·0·39` Synth Bass 1 · `121·1·39` WarmSyn.Bass · `121·2·39` Synth Bass 3 · `121·3·39` Clav.Bass · `121·4·39` Hammer · `121·0·40` Synth Bass 2 · `121·1·40` Synth Bass 4 · `121·2·40` RubberSyn.Bs · `121·3·40` Attack Pulse

* **Cuerdas, Conjuntos y Coros (18 tonos)**:

  * `121·0·41` Violin · `121·1·41` Slow Violin · `121·0·42` Viola · `121·0·43` Cello · `121·0·44` Contrabass · `121·0·45` Tremolo Str. · `121·0·47` Harp · `121·1·47` Yang Qin · `121·0·49` Strings · `121·1·49` Orchestra · `121·2·49` '60s Strings · `121·0·50` Slow Strings · `121·0·51` Syn.Strings1 · `121·1·51` Syn.Strings3 · `121·0·52` Syn.Strings2 · `121·1·53` Choir 2 · `121·1·54` Humming · `121·1·55` Analog Voice

* **Sintetizadores, Pads y FX (18 tonos)**:

  * `121·1·90` Sine Pad · `121·0·91` Polysynth · `121·0·92` Space Voice · `121·1·92` Itopia · `121·0·93` Bowed Glass · `121·0·94` Metallic Pad · `121·0·95` Halo Pad · `121·0·96` Sweep Pad · `121·0·97` Ice Rain · `121·0·98` Soundtrack · `121·0·99` Crystal · `121·1·99` Synth Mallet · `121·0·100` Atmosphere · `121·0·101` Brightness · `121·0·103` Echo Drops · `121·1·103` Echo Bell · `121·2·103` Echo Pan · `121·0·104` Star Theme

* **Étnicos (8 tonos)**:

  * `121·0·105` Sitar 1 · `121·1·105` Sitar 2 · `121·0·106` Banjo · `121·0·107` Shamisen · `121·0·108` Koto · `121·1·108` Taisho Koto · `121·0·109` Kalimba · `121·0·111` Fiddle