# Catálogo Maranello - venta de productos

## Estructura
- `index.html`: página principal del catálogo.
- `assets/`: logo y fotos optimizadas de los productos.

## Para agregar más productos
1. En el Excel `Inventario_VentaProductos_Depurado_V2.xlsx`, agregar una nueva fila en la hoja `Inventario_Depurado`.
2. Diligenciar como mínimo: ITEM, Categoría, Nombre sugerido, Descripción comercial, Precio COP, Estado y Fotos.
3. Nombrar las fotos con el número del producto:
   - Producto 15: `15.jpeg`, `15.1.jpeg`, `15.2.jpeg`
   - Producto 16: `16.jpeg`, `16.1.jpeg`
4. Guardar las fotos en la carpeta de fotos fuente o en `assets` usando el patrón optimizado:
   - `producto-15-1.jpg`, `producto-15-2.jpg`
5. Regenerar el catálogo para que el HTML tome los nuevos datos.

## WhatsApp directo
En `index.html`, buscar:
`const WHATSAPP_NUMBER = "";`

Cambiarlo por el número con indicativo, sin signos ni espacios. Ejemplo Colombia:
`const WHATSAPP_NUMBER = "573001112233";`
