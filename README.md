# Infografía Interactiva: Balonmano para Niños 🤾‍♂️👶

Este repositorio contiene el código fuente de una **Infografía Interactiva y Accesible** sobre las dinámicas, reglas y tácticas del balonmano, diseñada especialmente para un público infantil y escolar. El proyecto está estructurado en un único archivo HTML autocontenido (`index.html`) que funciona como una **Progressive Web App (PWA)** y cuenta con soporte para el modo offline y accesibilidad avanzada.

---

## 🚀 Características Principales

- **Diseño Estilo "Bento Grid" Amigable:** Organización visual moderna, limpia y atractiva mediante tarjetas de bordes redondeados y colores vibrantes adaptados para niños.
- **Interactividad Educativa:** Incluye un cuestionario lúdico interactivo (Quiz) con retroalimentación inmediata para consolidar el aprendizaje de los fundamentos.
- **Accesibilidad Avanzada (A11y):**
  - Botón de **Alto Contraste** para usuarios con baja visión.
  - Enlaces de salto para lectores de pantalla (`.saltar-contenido`).
  - Navegación e indicadores visuales claros mediante teclado (`:focus-visible`).
- **PWA Incorporada:** Manifiesto web en formato Data URI y Service Worker embebido mediante un Blob en línea para garantizar su funcionamiento sin conexión a internet de manera 100% autónoma.
- **Responsivo y Ligero:** Maquetado con **Bootstrap 5** y **Bootstrap Icons** cargados mediante CDN.

---

## 📖 Resumen Temático del Contenido

Basado en la documentación técnica oficial del deporte, la infografía aborda de forma lúdica los siguientes temas:

1. **Fundamentos e Historia:** Los orígenes del deporte desde la antigua Grecia hasta su consolidación moderna, introduciendo el juego clásico de 7 contra 7 en partidos de dos tiempos de 30 minutos.
2. **El Balón y la Técnica:** Explicación del agarre reglamentario con las *yemas de los dedos* utilizando balones de cuero para un control total.
3. **El Campo de Juego:** Representación interactiva y visual de una cancha reglamentaria de **40x20 metros**, detallando el área del portero (6m) y la línea de penalti (7m).
4. **Roles y Posiciones:** Fichas de perfil de jugador para el *Portero* (el iniciador de contraataques), el *Central* (cerebro del equipo), los *Extremos* (velocistas de banda) y el *Pivote* (gladiador de área).
5. **Tipos de Lanzamiento:** Desglose interactivo mediante acordeones de los tiros en *Suspensión*, en *Apoyo* y de *Cadera*.

---

## 🛠️ Tecnologías Utilizadas

- **HTML5** & **CSS3** (Variables nativas, animaciones fluidas de microinteracción y soporte `@media (prefers-reduced-motion)`).
- **JavaScript (ES6+)** para la lógica del quiz dinámico, el renderizado de datos, el cambio de contraste y el registro del Service Worker.
- **Bootstrap 5.3.2** para la estructura de rejilla y componentes.
- **Bootstrap Icons 1.11.1** para la iconografía amigable.

---

## 📦 Instrucciones de Instalación y Uso

Al tratarse de un desarrollo monofichero autocontenido, no requiere ningún tipo de compilación, base de datos ni servidor web avanzado:

1. Descarga o copia el contenido del archivo `index.html` en tu equipo local.
2. Haz doble clic sobre `index.html` para abrirlo directamente en cualquier navegador web moderno (Google Chrome, Mozilla Firefox, Microsoft Edge, Safari, etc.).
3. Si deseas probar las características de la PWA o simular la instalación en dispositivos móviles, se recomienda servir el archivo utilizando un servidor local ligero (como la extensión *Live Server* de VS Code o ejecutando `python -m http.server` en la terminal).

---

## 📄 Créditos y Coordinación
- **Coordinador del Contenido Base:** F.A. Anguis
- **Textos:** Carolina G. Miranda
- **Diseño del Código e Interfaz:** Alejandra Lozano

---
*Desarrollado con fines educativos y de divulgación deportiva infantil.*
