# Grupo2_html_css_interactivo
### Panadería Artesanal "El Trigal" — HTML, CSS y JS interactivo (Grupo 2)

El objetivo es comparar dos versiones de la página web de una panadería ficticia: una **tradicional** y otra **interactiva y moderna**, para mostrar cómo CSS y JavaScript mejoran la experiencia de usuario.

## Estructura

| Archivo | Descripción |
|---|---|
| `index.html` | Versión tradicional: CSS básico, diseño lineal y JS mínimo. |
| `index2.html` | Versión interactiva: diseño moderno, accesibilidad, filtros, carrito y cupón. |



## Versión tradicional (`index.html`)

- Catálogo fijo de 4 productos escritos directamente en el HTML.
- Botón "Agregar al pedido" que solo suma cantidad y total.
- "Enviar pedido" muestra un `alert` con el total.
- Sin variables CSS, sin modo oscuro, sin diseño responsive.
<img width="610" height="657" alt="image" src="https://github.com/user-attachments/assets/e855db2b-04c0-4073-a605-9cda163ae7a4" />

## Versión interactiva (`index2.html`)

- **Diseño con variables CSS** 
- **Accesibilidad:** botón 🌓 para modo oscuro y 🔍 para agrandar el texto.
- **Hero con carrusel** de 4 imágenes (Unsplash) que cambia cada 4,5 s, con puntos de navegación.
- **Catálogo dinámico:** 6 productos generados desde un arreglo en JavaScript.
- **Búsqueda y filtros** combinados por texto y categoría (Panadería, Repostería, Bebidas).
- **Carrito:** agregar productos, cambiar cantidades (+/−) y total en tiempo real.
- **Cupón de descuento:** `TRIGAL10` aplica 10 %.
- **Confirmación de pedido:** modal con resumen y botón para copiarlo al portapapeles.
- **Notificaciones tipo toast** para cada acción.
<img width="610" height="679" alt="image" src="https://github.com/user-attachments/assets/6c490fdf-ec1b-4b37-aad5-1af92891d382" />

## Tecnologías

- HTML5
- CSS3 (variables)
- JavaScript puro
