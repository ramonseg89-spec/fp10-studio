# Manual Maestro de Implementación MIDI & SysEx — Roland FP-10 (v3)

> **Estado:** Verificado en hardware real (Roland FP-10)  
> **Propósito:** Referencia técnica definitiva para el desarrollo de aplicaciones Web MIDI / BLE MIDI / Desktop que controlen el motor interno del Roland FP-10 sin funciones redundantes ni comandos rotos.

---

## 1. Arquitectura de Conexión y Protocolo Base

### 1.1 Transporte Soportado
* **USB MIDI (Web MIDI API):** Solicitar `navigator.requestMIDIAccess({ sysex: true })` con fallback a `{ sysex: false }` para operar solo con CC/Notas si el navegador bloquea SysEx. Filtrar puertos que coincidan con `/fp-?10|roland|digital piano/i` excluyendo `/thru|through/i`.
* **Bluetooth Low Energy (BLE MIDI):**
  * **Service UUID:** `03b80e5a-ede8-4b33-a751-6ce34ec4c700`
  * **Characteristic UUID:** `7772e5db-3868-4112-a1a9-f2669d106bf3`
  * **Paquetización:** Dividir mensajes SysEx en paquetes de máximo **20 bytes** con cabecera de timestamp BLE MIDI (`0x80 | ((t >> 7) & 0x3F)` y `0x80 | (t & 0x7F)`).

### 1.2 Canales MIDI y Handshake
* **Canal 4 (`0x03`):** Canal principal del panel físico del FP-10 (*Local On* permanente).
* **Canal 16 (`0x0F`):** Canal recomendado como **Canal Espejo (Mirror)** para efectos software (Arpegiador, Eco, Acordes, Rasgueo).
* **Canales 1–3, 5–15:** Canales multitimbrales auxiliares para capas/zonas software.
* **Canal 10 (`0x09`):** Auxiliar normal. **Descartado para baterías:** el FP-10 no posee motor de percusión/Drum Kits.
* **Identity Request:** `F0 7E 10 06 01 F7` (el piano responde con firma `F0 7E 10 06 02 41 19 03 ...`).
* **Handshake Remote ON/OFF:** `F0 41 10 00 00 00 28 12 01 00 03 06 [01|00] [chk] F7`.

### 1.3 Estructura Roland SysEx y Checksum
* **Cabecera Modelo 28 (Piano App / Principal):** `F0 41 10 00 00 00 28`
* **Cabecera Modelo 19 (Piano Designer / Brillo Aux):** `F0 41 10 00 00 00 19`
* **Comandos:** `12` = **DT1** (Escribir datos) · `11` = **RQ1** (Solicitar lectura).
* **Fórmula Checksum Roland:**
  $$\text{checksum} = (128 - (\sum \text{bytes de dirección y datos} \bmod 128)) \bmod 128$$
* **Trama completa:** `[Cabecera 7B] [CMD] [Dir 4B] [Datos nB] [Checksum] F7`

---

## 2. Cadena de Audio y Controles Globales (Verificado en Hardware)

Las pruebas en hardware confirmaron que varios métodos coexisten en **etapas distintas** de la cadena de señal:

### 2.1 Volumen (3 Capas Reales)
| Capa | Método | Trama / Comando | Rango | Comportamiento Verificado |
| :--- | :--- | :--- | :--- | :--- |
| **1. Pre-Master** | Universal Master Volume | `F0 7F 7F 04 01 00 [vv] F7` | `0–127` | Actúa como ganancia general **previa** al control de volumen SysEx 28. |
| **2. Master Físico** | SysEx 28 `masterVolume` | `01 00 02 13` | `0–100` | Equivale exactamente a los botones físicos de volumen del piano. |
| **3. Por Canal** | MIDI `CC 7` / `CC 11` | `Bn 07 vv` · `Bn 0B vv` | `0–127` | Ambos controlan el volumen del canal `n`. Útil para silenciar Ch 4 (`B3 07 00`) o balancear capas. |

### 2.2 Brillo y Filtro (3 Capas Apilables)
| Capa | Método | Trama / Comando | Rango | Comportamiento Verificado |
| :--- | :--- | :--- | :--- | :--- |
| **1. Brillo Físico** | SysEx 28 `brilliance` | `01 00 02 1C` (`40h + val`) | `-10 a +10` | Control oficial de brillo del piano. |
| **2. Brillo Extra** | SysEx 19 `brilliance19` | `01 00 00 0A` (`40h + val`) | `-10 a +10` | **Independiente y sumable** al SysEx 28; permite extender el rango de brillo/opacidad más allá del panel. |
| **3. Filtro Canal** | MIDI `CC 74` Cutoff | `Bn 4A vv` | `0–127` (64 neutro) | Filtro pasa-bajos por canal individual. |

### 2.3 Reverberación y Ambiente (2 Capas Distintas)
| Capa | Método | Trama / Comando | Rango | Comportamiento Verificado |
| :--- | :--- | :--- | :--- | :--- |
| **1. Principal** | SysEx 28 `ambience` | `01 00 02 1A` | `0–10` | Control físico oficial del piano; efecto presente y profundo. |
| **2. Secundaria** | MIDI `CC 91` Reverb Send | `Bn 5B vv` | `0–127` | Reverb sutil por canal; mucho menos agresiva que `ambience`. |

### 2.4 Transposición (3 Métodos Útiles)
| Método | Trama / Comando | Rango | Comportamiento Verificado |
| :--- | :--- | :--- | :--- |
| **SysEx 28 `keyTransposeWO`** | `01 00 03 07` (`40h + st`) | `-6 a +7` st | Control físico del piano. *(Nota: incluir `+7`, no limitar a `+5`. El registro `01 00 01 01` es redundante/idéntico y puede omitirse).* |
| **Universal Master Coarse** | `F0 7F 7F 04 04 00 [64+st] F7` | `-24 a +24` st | **Recomendado como transposición global principal** por su amplio rango. |
| **RPN `00 02` Channel Coarse** | `CC101=0, CC100=2, CC6=64+st, CC38=0, Null` | `-24 a +24` st | Transpone un **canal independiente** sin afectar al resto. |

### 2.5 Afinación Fina (3 Métodos Útiles)
| Método | Trama / Comando | Rango | Comportamiento Verificado |
| :--- | :--- | :--- | :--- |
| **SysEx 28 `masterTuning`** | `01 00 02 18` (2 bytes: `Math.floor(v/128), v%128`) | `415.3–466.2 Hz` (`v=9..518`, `256=440.0Hz`) | Afinación oficial de la app Roland. |
| **Universal Master Fine** | `F0 7F 7F 04 03 [lsb] [msb] F7` | `-100 a +100` cents | Afinación global en cents (14-bit centrado en `8192`). |
| **RPN `00 01` Channel Fine** | `CC101=0, CC100=1, CC6=msb, CC38=lsb, Null` | `-100 a +100` cents | Afinación **por canal independiente** (ideal para *detune* sutil en modo Dual). |

### 2.6 Sensibilidad (Key Touch) y Pánico
* **Key Touch Hardware (SysEx 28 `01 00 02 1D`):** `0=Fix`, `1=Super Light`, `2=Light`, `3=Medium`, `4=Heavy`, `5=Super Heavy`.
* **Curva de Velocidad Software:** Remapeo en Web MIDI (`linear`, `soft`, `hard`, `fixed=100`) para teclado virtual y zonas software.
* **Pánico / Reset:**
  * `CC 120` (All Sound Off) y `CC 123` (All Notes Off) **solo silencian notas MIDI enviadas por software/arpegiador**; no cortan notas tocadas físicamente en el teclado (*Local On*).
  * `CC 121` (Reset All Controllers) restablece modulaciones y pedales del canal.
  * **Pánico Total Recomendado:** Enviar `CC 64=0`, `CC 123=0`, `CC 120=0` en los 16 canales (48 mensajes con espaciado de `1.2 ms`) + `GM2 System On` (`F0 7E 7F 09 03 F7`).

---

## 3. Catálogo Maestro de Tonos (Depurado)

### 3.1 Estrategia Dual de Selección
1. **Método Principal — SysEx Roland 28 (3 bytes):** Funciona exactamente igual que la app oficial de Roland. Permite asignar tonos de forma independiente a:
   * `01 00 02 07` → Tono Principal / Single
   * `01 00 02 0A` → Tono Split Izquierda
   * `01 00 02 0D` → Tono Dual Capa 2
2. **Método Secundario — MIDI Bank Select + Program Change:** Secuencia `CC 0 (MSB)` → `20 ms` → `CC 32 (LSB)` → `20 ms` → `PC (pc - 1)`. Opcionalmente enviar una nota de enganche (`Note On C4 vel=1` a los `80 ms`, `Note Off` a los `110 ms`) para forzar la carga en canales auxiliares.
   * **Uso principal:** Asignar sonidos a cualquiera de los 16 canales del mezclador, Zonas Software, Canal Espejo y acceder a los tonos exclusivos de Método A.

### 3.2 Lista Principal — Método B: SysEx Roland 28 (38 Tonos en 8 Categorías)
| Categoría | Tonos y Bytes `[b1 b2 b3]` |
| :--- | :--- |
| **1. Pianos Acústicos & Claves** | Grand Piano 1 `[00 00 00]`, Grand Piano 2 `[00 00 01]`, Grand Piano 3 `[00 00 02]`, Grand Piano 4 `[00 00 03]`, Ragtime Piano `[00 00 04]`, Harpsichord 1 `[00 00 05]`, Harpsichord 2 `[00 00 06]` |
| **2. Pianos Eléctricos & Perc. Crom.** | E.Piano 1 `[01 00 00]`, E.Piano 2 `[01 00 01]`, E.Piano 3 `[01 00 02]`, Clav `[01 00 03]`, Vibraphone `[01 00 04]`, Celesta `[01 00 05]`, Synth Bell `[01 00 06]` |
| **3. Órganos & Acordeón** | Jazz Organ 1 `[02 00 03]`, Jazz Organ 2 `[02 00 04]`, Church Organ 1 `[02 00 05]`, Church Organ 2 `[02 00 06]`, Accordion `[02 00 07]` |
| **4. Cuerdas & Arpa** | Strings 1 `[02 00 00]`, Strings 2 `[02 00 01]`, Decay Strings `[02 00 0F]`, Harp `[02 00 02]` |
| **5. Coros, Voces & Pads** | Choir 1 `[02 00 08]`, Choir 2 `[02 00 0A]`, Choir 3 `[02 00 0B]`, Decay Choir `[02 00 10]`, Decay Choir Pad `[02 00 11]`, Jazz Scat `[02 00 09]`, Thum Voice `[02 00 15]`, Synth Pad `[02 00 0C]` |
| **6. Guitarras** | Nylon-str Gtr `[02 00 0D]`, Steel-str Gtr `[02 00 0E]` |
| **7. Bajos** | Acoustic Bass `[02 00 12]`, A.Bass + Cymbal `[02 00 13]`, Fingered Bass `[02 00 14]` |
| **8. Sintetizadores Ocultos** | Saw / Square Lead `[04 00 00]`, Sine Wave `[05 00 00]` |

### 3.3 Lista Secundaria — Método A: MIDI `MSB · LSB · PC` (Depurada — 38 Tonos)
*(Eliminados `Santur` = clon de `Nylon-str.Gt`, y `Perc.Organ 1` = clon de `Jazz Organ 1`. Corregido `'60s EP` con `24·65·5` sin comillas sin escapar en HTML).*

* **Exclusivos claros de Método A (no presentes en SysEx 28):**
  * `PizzicatoStr` (`121 · 0 · 46`)
  * `SymphonicStr2` (`1 · 65 · 50`)
* **Resto de catálogo MIDI (para Mixer 16-Ch y comparación):**
  * **Pianos:** Grand Piano 1 (`0·68·1`), Grand Piano 2 (`16·67·1`), Grand Piano 3 (`4·64·1`), Grand Piano 4 (`8·66·2`), Honky-tonk (`121·0·4`), Harpsichord 1 (`0·66·7`), Harpsichord 2 (`8·66·7`) *(Clones GM opcionales: Piano 1 `121·0·1`, Piano 2 `121·0·2`, Piano 3 `121·0·3`)*.
  * **E. Pianos:** E. Piano 1 (`16·67·5`), E. Piano 2 (`0·70·6`), `'60s EP` (`24·65·5`), Clav. (`121·0·8`), Vibraphone (`0·0·12`), Celesta (`121·0·9`).
  * **Órganos:** Jazz Organ 1 (`0·70·19`), Church Organ 1 (`0·66·20`), ChurchOrgan2 (`8·69·20`), Organ 1 (`121·0·17`), Accordion 1 (`121·0·22`).
  * **Cuerdas:** Strings 1 (`0·71·50`), Strings 2 (`0·64·49`), SymphonicStr2 (`1·65·50`), PizzicatoStr (`121·0·46`).
  * **Coros/Pads:** Choir 1 (`121·0·53`), Jazz Scat (`0·65·55`), Voice (`121·0·54`), Synth Voice (`121·0·55`), Warm Pad (`121·0·90`), Fantasia (`121·0·89`).
  * **Guitarras/Bajos:** Nylon-str.Gt (`121·0·25`), Steel-str.Gt (`121·0·26`), AcousticBass (`121·0·33`), A. Bass+Cymbl (`0·66·33`), FingeredBass (`121·0·34`).
  * **Leads:** Square Lead2 (`121·1·81`), Sine Lead (`121·2·81`).

---

## 4. Modos de Teclado Hardware y Metrónomo (SysEx 28)

### 4.1 Modos de Teclado (`01 00 02 xx`)
| Parámetro | Dirección | Valores |
| :--- | :--- | :--- |
| `keyBoardMode` | `01 00 02 00` | `0`=Single, `1`=Split, `2`=Dual, `3`=Twin Piano |
| `splitPoint` | `01 00 02 01` | Nota MIDI `35–95` (Default `54` = F#3) |
| `splitOctaveShift` (Izq) | `01 00 02 02` | `40h + (-2..+2)` |
| `splitRightOctaveShift` (Der) | `01 00 02 16` | `40h + (-2..+2)` |
| `splitBalance` | `01 00 02 03` | `40h + (-8..+8)` |
| `dualTone1OctaveShift` | `01 00 02 17` | `40h + (-2..+2)` |
| `dualOctaveShift` (Capa 2) | `01 00 02 04` | `40h + (-2..+2)` |
| `dualBalance` | `01 00 02 05` | `40h + (-8..+8)` |
| `twinPianoMode` | `01 00 02 06` | `0`=Pair, `1`=Individual |
| `headphones3DAmbience` | `01 00 02 1B` | `0`=OFF, `1`=ON |

### 4.2 Metrónomo (Ambos Métodos Verificados)
* **Directo:** Switch `01 00 03 1A` (`0`/`1`), Tempo `01 00 03 09` (2 bytes `10–500 BPM`), Compás `01 00 02 1F` (`0–12`: 2/2 a 12/8), Volumen `01 00 02 21` (`0–10`), Tono `01 00 02 22` (`0`=Click, `1`=Elec, `2`=Voz JP, `3`=Voz EN).
* **Simulación Botones:** Toggle `01 00 05 09`, `-1 BPM` (`05 03`), `+1 BPM` (`05 04`), `-10 BPM` (`05 0C`), `+10 BPM` (`05 0D`) con dato `00`.

---

## 5. Síntesis Tímbrica, Envolvente y Motor Wobble (CC & GM2)

* **Filtro y ADSR:** Cutoff (`CC 74`), Resonance (`CC 71`), Attack (`CC 73`), Decay (`CC 75`), Release (`CC 72`). Neutro = `64`.
* **Vibrato LFO y Portamento:** Vibrato Rate (`CC 76`, aprox. $4.5 \cdot e^{(v-64)/10}\text{ Hz}$), Depth (`CC 77`), Delay (`CC 78`), Portamento Time (`CC 5`), Portamento Switch (`CC 65`).
* **Pitch Bend Range:** RPN `00 00` (`CC 101=0, CC 100=0, CC 6=semitonos [0..24], CC 38=0, Null`).
* **GM2 Controller Destination (`F0 7F 7F 09 03 [ch] [cc] [pp] [rr] F7`):**
  * **Tremolo (`CC 16`):** `pp=5, rr=80` + enviar `CC 16`.
  * **Auto-Wah (`CC 17`):** `pp=4, rr=64` + enviar `CC 17`.
  * **Mod Strip (`CC 1`):** Enviar vector `[pp=0..5]` para mapear a Vibrato, Deep Vibrato, Wah, Tremolo, Darker, Swell o Quinta (+7).

---

## 6. Motor Multitimbral, Canal Espejo (Mirror) y PlayFx

### 6.1 Comportamiento Real del Canal Espejo
Al asignar un tono al Canal Espejo (ej. Ch 16), el FP-10 carga el sonido correctamente en ese canal, pero las teclas físicas siguen disparando el Canal 4 (*Local On*). Para escuchar el Canal Espejo:
1. Capturar las notas físicas en `midiIn.onmidimessage` (Note On/Off).
2. Procesarlas y reenviarlas hacia el Canal Espejo (`chNibble(mirrorCh)`).
3. *(Opcional)* Silenciar el sonido directo del piano enviando `B3 07 00` (Ch 4 Vol = 0), asegurando restaurar `B3 07 64` en el evento `window.addEventListener('pagehide', ...)`.

### 6.2 Efectos de Ejecución (`PlayFx` — Verificados)
* **Arpegiador:** Scheduler cada `15 ms`, patrones `up / down / updown / random`, divisiones `1/4, 1/8, 1/8T, 1/16`, `1–3` octavas, `Gate %` y modo `Hold`.
* **Eco MIDI (Echo):** `1–6` repeticiones sincronizadas a BPM, atenuación progresiva (`Fade %`) y `Pitch Shift` (`-12, -7, 0, +7, +12` st).
* **Acordes Automáticos:** Añade intervalos en tiempo real (`Octava`, `Quinta`, `Mayor`, `Menor`, `Maj7`, `Sus4`) y libera las notas exactas al soltar la tecla raíz.
* **Rasgueo (Strum):** Agrupa notas tocadas en una ventana de `30 ms` y las dispara escalonadas (`15–120 ms`) en dirección `Up` o `Down`.

---

## 7. Afinación de Escalas y Registros de Diagnóstico

### 7.1 Temperamentos Históricos (Verificado)
* **Universal Scale Tuning SysEx:** `F0 7E 7F 08 08 03 7F 7F [12 bytes: 64 + cents] F7`
* Soporta transposición de tonalidad (rotación del arreglo de 12 notas) para `Equal`, `Just`, `Pythagorean`, `Meantone`, `Werckmeister`, `Kirnberger` y `Maqam Rast`.

### 7.2 Registros Especiales y Lecturas RQ1 (Verificados)
* **Escritura (DT1 `12`):** `applicationMode` (`01 00 03 00 = 01`), `scorePageTurn` (`01 00 03 02 = 01`), `playbackReadyRequest` (`01 00 03 1D = 01`), `masterVolumeLimit` (`01 00 02 14 = 00..64h`).
* **Lectura (RQ1 `11`):**
  * Bloque completo de estado (30 bytes): `01 00 02 00` con tamaño `00 00 00 1E`.
  * Volumen maestro: `01 00 02 13` (tamaño `00 00 00 01`).
  * Tempo actual (`RO`): `01 00 01 08` (tamaño `00 00 00 02`).
  * Estado del metrónomo: `01 00 01 0F` (tamaño `00 00 00 01`).
  * Conexión de audífonos: `01 00 01 10` (tamaño `00 00 00 01`; devuelve `00` desconectado / `01` conectado).