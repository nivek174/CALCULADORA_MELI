# Calculadora de Precios MercadoLibre

Archivo: `Calculadora_meli_actualizada(1).html`
HTML unico con CSS y JS embebidos. No requiere servidor.
Dependencia externa: [SheetJS](https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js) para lectura/escritura de Excel.

---

## Estructura del archivo

| Seccion | Lineas aprox. | Descripcion |
|---------|---------------|-------------|
| CSS | 7-320 | Estilos visuales, responsive a 768px |
| Tab 1 HTML | 334-418 | Formulario productos nacionales (MXN) |
| Tab 2 HTML | 421-518 | Formulario importacion (USD) |
| Tab 3 HTML | 521-595 | Carga masiva desde Excel |
| `calcCore()` | 623-653 | Formula central de precios |
| `calcularMXN()` | 656-706 | Wrapper para productos nacionales |
| `calcularUSD()` | 709-767 | Wrapper para importacion |
| `calcularPreciosMasivos()` | 818-913 | Procesamiento por lote (Excel) |
| `mostrarResultadosMasivos()` | 915-988 | Renderiza tabla HTML de resultados |
| `exportarResultadosMasivos()` | 990-1031 | Exporta resultados a .xlsx |
| `descargarPlantillaMasiva()` | 772-796 | Genera plantilla Excel de ejemplo |
| `procesarExcelMasivo()` | 798-816 | Lee archivo Excel con FileReader |

---

## Formula central: `calcCore(C, S_gross, F, m)`

Recibe 4 parametros y devuelve el precio de venta final:

| Parametro | Significado | Ejemplo |
|-----------|-------------|---------|
| `C` | Costo sin IVA en MXN | 200 |
| `S_gross` | Envio con IVA en MXN | 120 |
| `F` | Comision ML (decimal) | 0.13 o 0.175 |
| `m` | Margen deseado (decimal) | 0.30 = 30% |

**Pasos:**

```
1. precioBase     = C / (1 - m)              // margen inverso
2. precioConIVA   = precioBase * 1.16         // + IVA 16%
3. precioMasEnvio = precioConIVA + S_gross    // + envio
4. precioFinal    = precioMasEnvio / (1 - F)  // absorbe comision ML
```

**Retorna:**

| Campo | Significado |
|-------|-------------|
| `N` | Precio base sin IVA |
| `P` | Precio final de venta (lo que se publica en ML) |
| `com` | Comision que cobra MercadoLibre |
| `recibido` | Dinero que llega a tu cuenta (P - comision - envio) |
| `precioConIVA` | Precio con IVA antes de envio |
| `precioMasEnvio` | Precio con IVA + envio antes de comision |

---

## Logica de importacion USD

La funcion `calcularUSD()` hace UN paso extra antes de llamar a `calcCore()`:

```
costoMXN = costoUSD * tipoCambio * (1 + arancel/100)
```

Despues llama a `calcCore(costoMXN, envio, comision, margen)` igual que MXN.

### Ejemplo completo

```
Pieza:          Sensor Dorman $50 USD
Tipo de cambio: 17
Arancel:        18%
Margen:         30%
Publicacion:    Clasica (13%)
Envio:          $120 MXN

Paso 0: Landed cost = 50 * 17 * 1.18         = $1,003.00 MXN
Paso 1: Precio base = 1,003 / (1 - 0.30)     = $1,432.86
Paso 2: + IVA       = 1,432.86 * 1.16        = $1,662.11
Paso 3: + Envio     = 1,662.11 + 120         = $1,782.11
Paso 4: / Comision  = 1,782.11 / (1 - 0.13)  = $2,048.40  <- PRECIO EN ML

Comision ML:  $2,048.40 * 0.13 = $266.29
Recibes:      $2,048.40 - $266.29 - $120 = $1,662.11
Utilidad:     $1,432.86 - $1,003 = $429.86
% real:       $429.86 / $1,432.86 = 30%
```

---

## Valores configurables

### Desde la interfaz (UI)

| Campo | ID del input | Default | Donde aparece |
|-------|-------------|---------|---------------|
| Tipo de cambio | `usd-tipo-cambio`, `masiva-tipo-cambio` | 17 | Tab USD, Tab Masiva |
| Arancel (%) | `usd-arancel`, `masiva-arancel` | 18 | Tab USD, Tab Masiva |
| Envio (MXN con IVA) | `mxn-envio`, `usd-envio` | 120 | Tab MXN, Tab USD |
| Margen (%) | `mxn-utilidad`, `usd-utilidad` | 30 | Tab MXN, Tab USD |
| Tipo publicacion | `mxn-publicacion`, `usd-publicacion` | Clasica | Tab MXN, Tab USD |

### Constante en codigo (requiere editar JS)

| Valor | Variable | Linea aprox. |
|-------|----------|-------------|
| IVA 16% | `const IVA = 0.16` | ~600 |
| Comision Clasica 13% | `value="0.13"` en `<option>` | ~351, ~449 |
| Comision Premium 17.5% | `value="0.175"` en `<option>` | ~352, ~450 |

---

## Calculadora masiva (Excel)

### Formato de entrada (columnas del Excel)

| Columna | Header | Tipo | Ejemplo |
|---------|--------|------|---------|
| A | LINEA | texto | Dorman |
| B | SKU | texto | DOR-12345 |
| C | COSTO | numero | 50 |
| D | MONEDA: USD O MXN | texto | USD |
| E | MARGEN | numero | 30 |
| F | ENVIO | numero | 120 |
| G | TIPO: CLASICA O PREMIUM | texto | CLASICA |

- Si la moneda es USD, aplica `costo * TC * (1 + arancel%)` usando los campos de configuracion de la pestaña masiva.
- Si la moneda es MXN, usa el costo directo.
- El TC y el arancel se configuran arriba de los botones en la pestaña masiva.

### Formato de salida (Excel exportado)

Archivo: `Resultados_MercadoLibre_YYYY-MM-DD.xlsx`

Columnas: LINEA, SKU, COSTO_ORIGINAL, MONEDA, MARGEN_DESEADO, COSTO_BASE, PRECIO_SIN_IVA, IVA, PRECIO_CON_IVA, TIPO_PUBLICACION, PRECIO_VENTA, COMISION_ML, ENVIO, DINERO_RECIBIDO, UTILIDAD_REAL, PORCENTAJE_REAL

---

## Que modificar si cambian costos de importacion

| Escenario | Que hacer |
|-----------|-----------|
| Cambio de arancel | Modificar el campo "Arancel de importacion (%)" en la UI |
| Cambio de tipo de cambio | Modificar el campo "Tipo de cambio" en la UI |
| Cambio de envio default | Modificar el campo "Costo de envio" en la UI |
| Cambio de IVA (ley fiscal) | Editar `const IVA = 0.16` en el JS (~linea 600) |
| Nueva comision ML | Editar los `<option value="...">` en los `<select>` de publicacion |
