# Catálogo Industrial — Mantenimiento

Una aplicación web diseñada para mostrar, buscar y administrar un catálogo de equipamiento profesional y consumibles de uso rudo. Permite a los usuarios explorar herramientas por categorías y subcategorías, además de incluir un panel privado para que el administrador agregue o elimine productos fácilmente[cite: 7, 8].
* Acceder a la pagina: https://mainsermasoporte.github.io/-mainsermasoporte/
---

## ¿Qué hace este proyecto?

* **Catálogo dinámico:** Carga y muestra automáticamente los productos guardados en una base de datos en la nube (Firebase Firestore), mostrando su imagen, nombre, calificación, precio, descripción y un botón directo para verlos en Amazon[cite: 8].
* **Buscador y filtros inteligentes:**
  * Permite buscar productos por palabra clave en tiempo real.
  * Genera botones dinámicos para filtrar por **categorías principales** y **subcategorías** según los artículos disponibles.
    
* **Panel de Administración:**
  * Incluye un inicio de sesión mediante ventana modal para activar los controles de administrador.
  * Permite **publicar nuevos productos** ingresando un enlace de Amazon y **eliminar productos** existentes directamente desde la interfaz.
  * Guarda la sesión activa en el navegador (`localStorage`) para mayor comodidad.
---

## Tecnologías utilizadas

* **HTML5:** Estructura del catálogo, barra de búsqueda, navegación y ventanas modales.
* **CSS3:** Diseño moderno y responsivo tipo tienda en línea (Grid y Flexbox) con paleta oscura y acentos en naranja[cite: 9].
* **JavaScript (ES Modules):** Lógica de filtrado en tiempo real, control de sesión, manipulación del DOM y conexión con la base de datos[cite: 7, 8].
* **Firebase Firestore:** Base de datos NoSQL en tiempo real para almacenar, consultar y borrar los productos del catálogo[cite: 8].

---

## Estructura de archivos

* `index.html` — Página principal con el encabezado, buscador, cuadrícula de productos y modales de acceso y publicación.
* `style.css` — Hojas de estilo para las tarjetas de productos, botones de filtro, ventanas emergentes y diseño adaptable.
* `script.js` — Conexión con Firebase, sistema de login, filtros dinámicos y funciones para crear o eliminar artículos.
* `.gitignore` — Archivo de configuración para evitar subir carpetas del sistema (`node_modules/`, `.DS_Store`) o archivos con credenciales secretas (`.env`, `config.secret.js`) al repositorio.
---

## Autoría y Contacto

* **Desarrollado por:** Fernanda F Ibarra
* **Correo de soporte / proyecto:** mainsermasoporte@gmail.com
