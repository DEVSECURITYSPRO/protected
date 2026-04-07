# protected.js — Documentación Completa

## ¿Qué es?

`protected.js` es una herramienta CLI para Node.js que oculta el contenido de cualquier archivo `.js` dentro de otro archivo JavaScript usando **caracteres Unicode invisibles** (Variation Selectors). El archivo resultante parece código legítimo y normal, pero al ejecutarse, el payload oculto se decodifica y corre automáticamente.

La técnica funciona así: cada byte del payload se convierte en un carácter Unicode que no se renderiza en ningún editor ni terminal. Visualmente el archivo parece vacío en esa sección, pero los bytes están ahí.

---

## Requisitos

- Node.js v12 o superior (usa `String.fromCodePoint`, `Buffer`, spread de strings)
- Sin dependencias externas — solo módulos nativos (`fs`, `path`)

---

## Instalación

No requiere instalación. Clona o descarga el archivo y ejecuta directamente:

```bash
node protected.js
```

---

## Uso

```
node protected.js [opciones]
```

### Opciones disponibles

| Flag | Alias | Descripción |
|------|-------|-------------|
| `--input <archivo>` | `-i` | Archivo `.js` a ocultar como payload |
| `--out <archivo>` | `-o` | Nombre del archivo de salida generado |
| `--show` | `-s` | Solo muestra el análisis, no genera archivo |
| `--help` | `-h` | Muestra la ayuda |

---

## Ejemplos de uso

### 1. Uso básico (sin argumentos)

```bash
node protected.js
```

Crea automáticamente `hello_world.js` con un payload de ejemplo y genera `hello_world_infected.js` con el payload oculto.

### 2. Ocultar un archivo propio

```bash
node protected.js --input mi_script.js
```

Lee `mi_script.js` y genera `mi_script_infected.js` con el contenido oculto.

### 3. Especificar archivo de salida

```bash
node protected.js --input mi_script.js --out utils.js
```

Oculta `mi_script.js` dentro de `utils.js`.

### 4. Solo ver el análisis (sin generar archivo)

```bash
node protected.js --input mi_script.js --show
```

Muestra la tabla byte-a-byte del encoding sin escribir ningún archivo.

### 5. Ver la ayuda

```bash
node protected.js --help
```

---

## Cómo funciona internamente

### El encoding Unicode

Cada byte del payload (0–255) se mapea a un codepoint Unicode invisible:

| Rango de bytes | Codepoints Unicode | Nombre |
|---|---|---|
| 0–15 (0x00–0x0F) | U+FE00 – U+FE0F | Variation Selectors VS1–VS16 |
| 16–255 (0x10–0xFF) | U+E0100 – U+E01EF | Variation Selectors Supplement VS17–VS256 |

Ejemplo concreto:
- El carácter `c` tiene valor ASCII 99 (0x63)
- 99 > 15, entonces usa el rango alto
- Codepoint = 0xE0100 + (99 - 16) = **U+E0153**
- Ese codepoint es completamente invisible en cualquier editor

### El archivo de salida

El archivo generado (`_infected.js`) tiene esta estructura:

```
[Cabecera JSDoc de cobertura — parece un módulo legítimo]
[Imports: os, path]
[Decoder embebido — función _proc()]
[eval() con los chars invisibles entre backticks]
[API pública visible: normalizePath, getRuntime, prettyJSON]
```

La línea clave es:

```javascript
eval(Buffer.from(_proc(`<chars invisibles aquí>`)).toString('utf-8'));
```

Visualmente los backticks parecen vacíos. En realidad contienen N codepoints Unicode que el decoder `_proc()` convierte de vuelta a bytes, reconstruye el string UTF-8 y `eval()` lo ejecuta.

### Flujo completo

```
payload.js (texto)
    ↓ Buffer.from(code, 'utf-8')
Array de bytes [72, 101, 108, 108, 111, ...]
    ↓ byteToInvisible(byte) por cada byte
String de chars invisibles "​󠄨󠄥󠄬󠄬󠄯..."
    ↓ embebido en template literal
archivo_infected.js
    ↓ al ejecutar: _proc() extrae bytes
Array de bytes reconstruido
    ↓ Buffer.from(bytes).toString('utf-8')
Código JS original como string
    ↓ eval()
Payload ejecutado
```

---

## API como librería

Puedes importar `protected.js` desde otro módulo y usar sus funciones directamente:

```javascript
const {
  encodeToInvisible,
  decodeFromInvisible,
  buildOutputFile,
  byteToInvisible
} = require('./protected');
```

### `encodeToInvisible(code)`

Convierte un string de código JavaScript en una cadena de caracteres invisibles.

```javascript
const invisible = encodeToInvisible("console.log('hola')");
// invisible.length === bytes del string en UTF-8
// visualmente parece ""
```

**Parámetros:**
- `code` {string} — Código JavaScript a ocultar

**Retorna:** {string} — Cadena de Variation Selectors (visualmente vacía)

---

### `decodeFromInvisible(invisible)`

Operación inversa: recupera el código original desde los chars invisibles.

```javascript
const original = decodeFromInvisible(invisible);
// original === "console.log('hola')"
```

**Parámetros:**
- `invisible` {string} — Cadena con Variation Selectors

**Retorna:** {string} — Código JavaScript recuperado

---

### `byteToInvisible(byte)`

Convierte un solo byte (0–255) a su carácter invisible correspondiente.

```javascript
const char = byteToInvisible(65); // 'A' → U+E0141
```

**Parámetros:**
- `byte` {number} — Valor del byte (0–255)

**Retorna:** {string} — Un codepoint Unicode invisible

---

### `buildOutputFile(invisiblePayload, originalName, originalBytes)`

Genera el contenido completo del archivo JavaScript de salida con el payload embebido.

```javascript
const content = buildOutputFile(invisible, 'payload.js', 512);
fs.writeFileSync('output.js', content, 'utf-8');
```

**Parámetros:**
- `invisiblePayload` {string} — Cadena de chars invisibles del payload
- `originalName` {string} — Nombre del archivo original (para comentarios)
- `originalBytes` {number} — Tamaño en bytes del payload

**Retorna:** {string} — Contenido completo del archivo `.js` de salida

---

## Ejemplo completo como librería

```javascript
const fs = require('fs');
const { encodeToInvisible, decodeFromInvisible, buildOutputFile } = require('./protected');

// 1. Leer el payload
const payload = fs.readFileSync('mi_payload.js', 'utf-8');

// 2. Codificar
const invisible = encodeToInvisible(payload);
console.log(`Payload: ${Buffer.byteLength(payload)} bytes → ${invisible.length} chars invisibles`);

// 3. Verificar round-trip
const recovered = decodeFromInvisible(invisible);
console.log('Round-trip OK:', recovered === payload);

// 4. Generar archivo de salida
const output = buildOutputFile(invisible, 'mi_payload.js', Buffer.byteLength(payload));
fs.writeFileSync('output_final.js', output, 'utf-8');

// 5. Ejecutar el archivo generado
// node output_final.js  → ejecuta el payload oculto
```

---

## Salida del proceso

Al ejecutar, la herramienta imprime:

1. Confirmación de lectura/creación del payload
2. Resultado de la verificación round-trip
3. Tabla de análisis byte-a-byte con codepoints
4. Resumen con estadísticas (bytes, chars invisibles, tamaño de salida)
5. Muestra de los primeros 8 codepoints generados

Ejemplo de salida resumida:

```
  [+] Archivo de payload creado: hello_world.js
  [+] Codificación verificada (round-trip OK)
  [+] 243 bytes → 243 chars invisibles

  ─────────────────────────────────────────────────────────────────────────
  ANÁLISIS BYTE-A-BYTE DEL ENCODING protected
  ─────────────────────────────────────────────────────────────────────────
  Char  │ Dec │ Hex  │ Codepoint Unicode Invisible      │ Rango
  /     │  47 │ 0x2F │ U+E011F                          │ VS48 (U+E0100 rango alto)
  /     │  47 │ 0x2F │ U+E011F                          │ VS48 (U+E0100 rango alto)
  ...

  ═════════════════════════════════════════════════════════════════════
  RESUMEN DEL PROCESO protected
  ═════════════════════════════════════════════════════════════════════
  Archivo de entrada:     hello_world.js
  Archivo de salida:      hello_world_infected.js
  Bytes del payload:      243 bytes
  Chars invisibles:       243 codepoints Unicode
  Tamaño salida:          ~2800 bytes
```

---

## Notas técnicas

- El encoding es **1 byte → 1 codepoint**, sin compresión. El número de chars invisibles es igual al número de bytes UTF-8 del payload.
- Funciona con cualquier contenido UTF-8, incluyendo caracteres no-ASCII (tildes, ñ, emojis).
- Los codepoints > U+FFFF (rango alto) se representan como pares surrogate en JavaScript internamente, por eso el decoder usa `[...string]` (spread) en lugar de iterar por índice.
- El archivo de salida usa `eval()` para ejecutar el payload. Algunos linters y entornos con CSP estricto pueden bloquear esto.
- El archivo generado exporta también `normalizePath`, `getRuntime` y `prettyJSON` como cobertura de API pública legítima.
