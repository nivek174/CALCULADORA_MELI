# Calculadora MercadoLibre
> Calculadora de precios de venta para publicaciones en MercadoLibre Mexico con soporte para calculo masivo desde Excel

## Descripcion

Herramienta web para calcular el precio optimo de venta en MercadoLibre Mexico considerando margenes deseados, costos de importacion, IVA (16%), comisiones de MercadoLibre y costos de envio. Soporta productos nacionales (MXN), importados (USD) y procesamiento masivo desde archivos Excel.

## Funcionalidades

- **Productos MXN**: Calcula precio final a partir de costo nacional sin IVA
- **Importacion USD**: Calcula precio final a partir de costo en dolares con tipo de cambio y arancel
- **Calculadora masiva**: Procesa lotes completos desde Excel y exporta resultados
- **Tipo de publicacion**: Clasica (13% comision) o Premium (17.5% comision)
- **Margen configurable**: Porcentaje deseado sobre precio sin IVA (default 30%)
- **Desglose completo**: Precio base, IVA, comision ML, utilidad neta y margen real
- **Plantilla Excel**: Descarga plantilla con formato esperado para carga masiva
- **Exportacion**: Genera Excel con resultados y fecha

## Tecnologias

- **HTML5 / CSS3 / JavaScript** — Aplicacion 100% en navegador
- **SheetJS (XLSX 0.18.5)** — Lectura/escritura de archivos Excel

## Uso

Abrir `Calculadora_meli_actualizada(1).html` en cualquier navegador. No requiere instalacion ni servidor.

### Formula de calculo

```
Precio base     = Costo / (1 - margen)
Precio con IVA  = Precio base × 1.16
Precio + Envio  = Precio con IVA + Costo envio
Precio final    = Precio + Envio / (1 - comision ML)
```

## Estructura del Proyecto

```
CALCULADORA_MELI/
├── Calculadora_meli_actualizada(1).html   # Aplicacion principal
└── DOCUMENTACION.md                       # Especificaciones tecnicas
```

## Autor

Kevin Salazar — Motorman de Baja California
