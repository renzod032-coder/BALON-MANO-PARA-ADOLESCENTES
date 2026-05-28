# 🚀 Balonmano Pro — Guía Interactiva de Reglas y Tácticas

Balonmano Pro es una **Aplicación Web Progresiva (PWA)** interactiva, adaptada como recurso educativo para adolescentes de 13 a 18 años (educación secundaria)[cite: 2]. Diseñada bajo un enfoque editorial moderno inspirado en la estética de los *e-sports*, el proyecto optimiza el aprendizaje de los fundamentos del balonmano mediante un único archivo autónomo de alto rendimiento[cite: 2].

---

## 🎯 Propósito Pedagógico (Teoría de Mayer & DUA)

El diseño de la aplicación e interacciones cumple estrictamente con los principios cognitivos del aprendizaje multimedia[cite: 2]:

* **Principio de Coherencia:** Interfaz minimalista en *Dark Mode* (`#0A192F`) libre de distracciones visuales o textos redundantes[cite: 2].
* **Principio de Segmentación:** Información fragmentada en módulos de consumo rápido (*cards* responsivas y delimitadas)[cite: 2].
* **Principio de Personalización:** Tono maduro de "coach virtual" que reta directamente al estudiante, evitando un lenguaje infantilizado[cite: 2].
* **Principio de Contigüidad Espacial:** Los nombres de las líneas tácticas y la distribución de los **7 jugadores en la cancha** están incrustados directamente sobre el diagrama gráfico (SVG), eliminando la necesidad de leyendas numéricas distantes[cite: 2].

---

## 🎨 Características de Diseño (UI/UX)

| Elemento | Especificación Técnica |
| :--- | :--- |
| **Tipografía** | `Montserrat` (Títulos geométricos en mayúsculas) e `Inter` (Cuerpo de texto fluido)[cite: 2]. |
| **Paleta de Colores** | Estética gamer: Azul profundo (`#0A192F`), acentos cian neón (`#64FFDA`), textos claros (`#CCD6F6`) y alertas en coral (`#FF6B6B`)[cite: 2]. |
| **Estructura** | Maquetación con CSS Grid y Flexbox bajo una filosofía *mobile-first*[cite: 2]. |
| **Accesibilidad** | Contraste cromático validado (WCAG AA), etiquetas semánticas HTML5 y soporte nativo para lectores de pantalla mediante atributos ARIA[cite: 2]. |
| **Animaciones** | Entradas sutiles con `IntersectionObserver` y estados dinámicos controlados por hardware[cite: 2]. |

---

## 🗂️ Módulos de la Aplicación

1. **Hero Section:** Introducción con tipografía impactante y llamado a la acción inmediato[cite: 2].
2. **Dinámica de Juego:** Concepto esencial sobre cómo se juega y se gana un partido[cite: 2].
3. **Reglas Fundamentales:** Grid técnico con la "Regla de los 3" (3 pasos, 3 segundos, 7 jugadores y zona de 6 metros)[cite: 2].
4. **Anatomía de la Cancha:** Diagrama SVG vectorial nativo con la posición estratégica real de los 7 jugadores en la pista (PO, EI, LI, CE, PI, LD, ED)[cite: 2].
5. **El Reto Táctico (Quiz):** Sistema interactivo que evalúa los conocimientos del usuario con *feedback* pedagógico inmediato basado en Diseño Universal para el Aprendizaje (DUA)[cite: 2].
6. **Notificación PWA:** Banner integrado tipo *toast* en la zona inferior que gestiona la instalación en local[cite: 2].

---

## 🧠 El Reto Táctico Incluido

La aplicación integra la siguiente trivia interactiva con retroalimentación correctiva constructiva[cite: 2]:

> **¿De dónde viene el balonmano moderno de 7 jugadores que conocemos hoy?**[cite: 1]
> * **A) Antes eran 11 jugadores por bando, derivado directamente del fútbol.** (Correcta)[cite: 1]
> * **B) Se inventó copiando exactamente las reglas del baloncesto.** (Incorrecta)[cite: 1]
> * **C) Se definió con 7 jugadores desde los Juegos Olímpicos antiguos.** (Incorrecta)[cite: 1]

---

## 🔧 Especificaciones Técnicas de Despliegue

La arquitectura cumple con las siguientes directrices estrictas de desarrollo *front-end*[cite: 2]:
* **Todo en Uno:** Un único archivo `.html` que autocontiene los estilos CSS (`<style>`) y la lógica Javascript Vanilla (`<script>`)[cite: 2]. No requiere dependencias de servidores ni librerías de terceros[cite: 2].
* **Web App Manifest:** Embebido directamente mediante un Data URI codificado en la cabecera `<link>`[cite: 2].
* **Service Worker Inline:** Instanciado a través de un objeto Blob URL para posibilitar el almacenamiento en caché y la ejecución *offline* de la guía[cite: 2].
* **Optimización de Rendimiento:** Sin consultas a bases de datos locales (`localStorage`) y con adaptación inmediata a las preferencias del sistema operativo (`@media (prefers-reduced-motion: reduce)`)[cite: 2].

---

## 🦶 Créditos del Proyecto

```html
<footer class="app-footer" style="text-align: center; padding: 2rem; border-top: 1px solid #233554; margin-top: 3rem; color: #8892B0; font-size: 0.9rem;">
  <p>Diseño Instruccional y Desarrollo: <strong>RENZO GABRIEL DIAZ SOTO</strong></p>
  <p>Herramienta interactiva desarrollada bajo lineamientos DUA y estándares de accesibilidad WCAG.</p>
</footer>
