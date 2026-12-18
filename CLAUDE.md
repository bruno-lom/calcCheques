# Descuento de cheques — contexto del proyecto

## Qué es
Mini web app (un solo `index.html` + `icon.png`) para calcular el **descuento de cheques diferidos**: se adelanta plata hoy a cambio de cheques con fecha de cobro futura y se cobra un interés simple por los días que faltan.

- **Usuario final:** una persona poco amiga de la tecnología, usa la app **desde un iPhone** (Safari → "Agregar a pantalla de inicio").
- **Prioridad absoluta:** simple, campos grandes, imposible de romper. No agregar complejidad sin pedirlo.
- Reemplaza una planilla de Excel. Antes se armó un .xlsx, pero se descartó por incómodo en el celular.

## Deploy
- Hosting: **GitHub Pages**, repo público, rama `main`, carpeta raíz `/`.
- Archivos en la raíz: `index.html`, `icon.png` (180×180, apple-touch-icon).
- Sin build step, sin dependencias. Solo carga Google Fonts (Space Grotesk + Inter).

## Lógica de cálculo (no cambiar sin confirmar)
Datos globales de la operación: **fecha de cambio** y **tasa mensual** (default 15%).
Por cada cheque: **monto** y **fecha de pago**.

```
dias          = fechaPago − fechaCambio          (días corridos, calculado en UTC para evitar DST)
tasaDiaria    = tasaMensual / 30
tasaTotal     = dias × tasaDiaria                (interés simple, lineal)
descuento     = monto × tasaTotal
aPagar        = monto − descuento
totalEntregar = Σ aPagar
faltaEntregar = totalEntregar − entregó
```
- Si `fechaPago < fechaCambio`, se muestra un error en ese cheque y no suma.
- Sin redondeo intermedio; se muestra con 2 decimales en formato `es-AR` (`$ 2.695.300,00`).
- Sin días de clearing, sin ajuste por fin de semana o feriado, sin comisiones ni impuestos (decidido así a propósito).

### Caso de prueba (tiene que dar exacto)
Fecha de cambio 17/12/2026, tasa 15%, 4 cheques de $2.695.300 con pago 12/01/2027, 25/01/2027, 28/01/2027 y 10/02/2027:
- Días: 26 / 39 / 42 / 55
- Descuento total: **$ 2.183.193,00**
- Total a entregar: **$ 8.598.007,00**

Segundo caso: fecha de cambio 16/12/2026, 3 cheques de $500.000 con pago 28/01, 08/02 y 18/02/2027 → 43/54/64 días, descuento $402.500, total a entregar **$1.097.500**.

## Implementación actual (`index.html`)
- HTML + CSS + JS vanilla en un solo archivo, sin frameworks.
- **Estado:** `S = { fc, tasa, ent, ej, rows: [{ id, monto, pago }] }`
  - `fc` y `pago` como strings `YYYY-MM-DD` (de `<input type="date">`).
  - `ej: true` → muestra el aviso "Cargado con un ejemplo".
- **Persistencia:** `localStorage` con la clave `descuento-cheques-v1`, dentro de try/catch. Si no hay nada guardado, arranca con el caso de prueba como ejemplo.
- **Render:** la lista de cheques se re-renderiza solo al agregar o quitar; al escribir se actualizan los resultados en el lugar (para no perder el foco).
- **Inputs de dinero y tasa:** `inputmode="decimal"`. Función `parse`:
  - Si hay coma → la coma es decimal y los puntos son de miles (`1.234,56`).
  - Si no hay coma y hay un solo punto seguido de 1–2 cifras → el punto es decimal (`15.5`, `500000.50`), por si el teclado del iPhone muestra punto.
  - Si no → los puntos son de miles (`2.695.300`, `1.500`).
  - Los montos se formatean al salir del campo.
- **Funciones:**
  - Agregar y quitar cheque.
  - Campo "Entregó" → muestra "Falta entregar", "Se entregó de más" u "Operación saldada" (lo mismo en pantalla y en el resumen de WhatsApp).
  - **Enviar resumen por WhatsApp** (link `https://wa.me/?text=...`).
  - **Enviar como imagen:** dibuja el resumen en un `<canvas>` (PNG a 2×, paleta grafito y rosa fija), con cada cheque, los totales, lo entregado, los cheques que no suman y "Hecho el dd/mm/aaaa a las hh:mm" como constancia. Se comparte con `navigator.share({files})` (menú Compartir de iOS → WhatsApp); si el navegador no lo permite, se descarga. El PNG se arma de forma sincrónica para no perder el gesto del usuario en iOS. Se suma al botón de texto, no lo reemplaza.
  - **Avisos:**
    - Cheques con error o a medio cargar no suman: debajo del total aparece "⚠ N cheque(s) no se está(n) sumando" y el resumen agrega "⚠ N cheque(s) quedó/quedaron afuera del total". Un cheque totalmente vacío no cuenta.
    - Cada cheque incompleto dice qué falta: fecha de cambio, monto o fecha de pago.
    - Tasa vacía o 0 → "⚠ Falta cargar la tasa mensual." en rojo, en lugar de la tasa diaria.
  - **Barra fija abajo** con "Total a entregar": se oculta cuando el bloque de totales está a la vista (IntersectionObserver) o cuando hay un campo con foco (teclado abierto en iOS). Tocarla lleva a los totales.
  - **Copiar** resumen (clipboard).
  - **Limpiar**, con confirmación propia en la página (no usa `confirm()`). Resetea los cheques, pone la fecha de hoy y conserva la tasa.
- **Diseño:** mobile-first, ancho máximo 640px. Paleta "grafito y rosa": fondo grafito sólido `#1c1c1f` (sin degradés ni sombras), tarjetas blancas, tinta `#1c1c1f`, campos `#f3f3f5`, acento rosa `#ff2e7e`, verde para "Se paga". El bloque de totales es una tarjeta con borde rosa; la barra fija es grafito con línea rosa arriba. Variables CSS: `--bg --card --ink --mute --line --inp --onbg --sub --ok --bad --acc`. Modo oscuro con `light-dark()` dentro de `@supports` (fondo `#0e0e10`, tarjetas `#222226`); antes van los colores claros fijos como respaldo para iOS < 17.5. Status bar `black-translucent` y `theme-color` grafito. La imagen para WhatsApp usa la misma paleta (colores fijos). Botones de 44–52px y fuente de inputs ≥16px (para que iOS no haga zoom).
- Metas PWA para iOS: `apple-mobile-web-app-capable`, título "Cheques", `viewport-fit=cover` con safe-area.

## Limitaciones conocidas
- Los datos viven solo en el teléfono de quien la usa (localStorage): no hay historial ni sincronización.
- No hay service worker, así que no funciona offline si nunca se cargó.

## Ideas posibles (no pedidas todavía, consultar antes)
- Historial de operaciones guardadas.
- Manifest + service worker para que funcione offline.
- Tasa distinta por cheque.

## Preferencias del dueño (Bruno)
- Respuestas concisas, paso a paso, en español.
- Definir el alcance conversando antes de implementar.
