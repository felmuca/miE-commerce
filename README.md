# 🛒 Mi E-commerce – Uniformes Clínicos

Proyecto desarrollado como parte del **Desafío: Layout de e-commerce con Grid**, cuyo objetivo es validar el uso correcto de **CSS Grid** y **Flexbox** en la construcción de layouts web responsivos.

El sitio representa una **tienda online básica de uniformes clínicos**, compuesta por un menú de navegación, barra lateral de categorías, grilla de productos y pie de página.

---

## 📌 Objetivo del Proyecto

Maquetar una vista de e-commerce que cumpla estrictamente con los requerimientos del desafío, aplicando:

- CSS Grid para el layout general y la grilla de productos.
- Flexbox para la barra lateral y las tarjetas de productos.
- Código estructurado, semántico y correctamente comentado.

---

## 🧱 Arquitectura del Proyecto

### 📁 Estructura de carpetas

    ecommerce-uniformes/
    ├─ index.html
    ├─ css/
    │  └─ styles.css
    └─ assets/
       ├─ imágenes de productos (.jpg / .png / .webp)

### Responsabilidad de cada archivo

- index.html  
  Define la estructura semántica del sitio (header, aside, main y footer) y contiene el marcado del layout y las tarjetas de producto.

- css/styles.css  
  Implementa todos los estilos del sitio, utilizando CSS Grid para el layout general y la grilla de productos, y Flexbox para los componentes internos.

- assets/  
  Contiene las imágenes de los productos utilizadas en la tienda.

---

## 🧭 Layout General (CSS Grid + grid-template-areas)

El layout principal se construye utilizando **CSS Grid** junto con la propiedad `grid-template-areas`, lo que permite definir claramente las zonas estructurales del sitio:

- nav → menú superior  
- aside → barra lateral  
- main → grilla de productos  
- footer → pie de página  

Este enfoque mejora la legibilidad del código, facilita el mantenimiento y permite escalar el layout fácilmente.

---

## 🧩 Grilla de Productos (CSS Grid)

La sección principal de productos utiliza **CSS Grid** para distribuir las tarjetas de forma responsiva.

Características principales:
- Uso de columnas flexibles con `auto-fit` y `minmax`.
- Adaptación automática a distintos tamaños de pantalla.
- Espaciado uniforme entre tarjetas.

---

## 📂 Barra Lateral (Flexbox)

La barra lateral se implementa con **Flexbox en orientación vertical**, cumpliendo con el requerimiento específico del desafío.

- Organización en columna.
- Espaciado consistente entre categorías.
- Alineación horizontal entre el nombre de la categoría y su contador.

---

## 🧾 Tarjetas de Producto (Flexbox)

Cada tarjeta de producto está construida utilizando **Flexbox**, lo que permite controlar de forma precisa la disposición de sus elementos internos:

- Imagen del producto.
- Nombre del producto.
- Precio.
- Botón de acción.

Se utiliza la propiedad `margin-top: auto` en el botón para asegurar que este se mantenga alineado al final de la tarjeta, independientemente del contenido.

---

## 📱 Diseño Responsivo

El proyecto incorpora una media query para mejorar la visualización en pantallas pequeñas:

- El layout se adapta a una sola columna.
- La barra lateral se posiciona sobre el contenido principal.
- Se mejora la legibilidad en dispositivos móviles.

---

## ✅ Cumplimiento de Requerimientos del Desafío

- Layout general con CSS Grid y grid-template-areas: ✅  
- Grilla de productos construida con CSS Grid: ✅  
- Barra lateral implementada con Flexbox: ✅  
- Tarjetas de productos construidas con Flexbox: ✅  
- Código ordenado, comentado y semántico: ✅  

---

## 📝 Conclusión

Este proyecto aplica correctamente **CSS Grid** para la estructura general del sitio y la grilla de productos, y **Flexbox** para la barra lateral y la composición interna de las tarjetas. El resultado es un layout claro, responsivo, mantenible y alineado con las buenas prácticas solicitadas en el desafío.

---

## 👤 Autor

Felipe Andrés Muñoz Cárcamo
