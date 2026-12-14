# Colecta solidaria Jobs

Landing tipo tienda para la colecta solidaria de la Red JOBS a favor de las familias afectadas por las lluvias y la crecida del río.

## Qué hace
- Muestra 5 combos (pañales, toallitas, agua, alimentos no perecederos, construcción) con botones − / + y total automático (más el ×2 de Jobs).
- Pide nombre y teléfono (obligatorios) y si la persona es staff de Jobs.
  - Staff: autoriza descuento de salario y envía el pedido por WhatsApp.
  - No staff: ve los datos de transferencia (Banco Familiar, JOBS 22-3229987) y abre WhatsApp para enviar el comprobante.
- Los pedidos llegan por WhatsApp al 0985 105929 (+595 985 105929). No hay base de datos.

## Archivos
- `index.html`: la página completa en un solo archivo (estilos, script, logos e ilustraciones incluidos). Solo carga la fuente Inter de Google Fonts.

## Publicar en GitHub Pages
1. Crear un repositorio público `colecta-jobs` y subir `index.html` en la raíz (rama `main`).
2. En el repositorio: Settings → Pages → Source: "Deploy from a branch", Branch: `main`, carpeta `/ (root)` → Save.
3. En 1–2 minutos queda en `https://<usuario>.github.io/colecta-jobs/`.

Con GitHub CLI:
```
gh repo create colecta-jobs --public --source . --push
gh api -X POST repos/<usuario>/colecta-jobs/pages -f "source[branch]=main" -f "source[path]=/"
```
