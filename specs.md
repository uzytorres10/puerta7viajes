# specs.md — puerta7viajes

Especificaciones del parcial. Cada sección describe qué debe cumplir el sitio y cuándo se considera listo ese criterio.

---

## 1. Estructura y jerarquía de contenido

**Qué cambia:**
- El `<h1>` comunica claramente qué ofrece el negocio (viajes, vuelos, hospedajes, traslados y asesoría de visa).
- Las secciones principales usan `<h2>` en orden lógico: servicios, por qué elegirnos, destinos o paquetes, contacto.
- Los subtítulos de cada sección usan `<h3>` sin saltarse niveles.
- Se usan etiquetas semánticas: `<header>`, `<nav>`, `<main>`, `<section>` y `<footer>`.
- El menú contiene enlaces de ancla (`href="#sección"`) que llevan a cada sección de la página.
- Todo el contenido (servicios, datos de contacto, horarios, precios) proviene de `AGENTS.md`; sin texto de relleno.

**Listo cuando:**
- Hay exactamente un `<h1>` en toda la página.
- Los `<h2>` aparecen en orden: servicios → por qué elegirnos → destinos/paquetes → contacto.
- No existe ningún `<h3>` fuera de una sección con su `<h2>` correspondiente.
- El HTML contiene `<header>`, `<nav>`, `<main>`, al menos tres `<section>` y `<footer>`.
- Cada enlace del menú tiene un `href` que apunta a un `id` existente en la página y al hacer clic lleva a esa sección.
- No hay párrafos con "Lorem ipsum" ni datos que no estén en `AGENTS.md` o marcados como `[PENDIENTE]`.

---

## 2. Llamado a la acción

**Qué cambia:**
- Hay un botón principal visible en el área hero sin necesidad de hacer scroll, tanto en laptop como en celular.
- El texto del botón describe la acción: por ejemplo "Cotiza tu viaje por WhatsApp" o "Llámanos ahora", no "Haz clic aquí".
- El botón funciona: abre WhatsApp (`https://wa.me/524442976387`), inicia una llamada (`tel:4442976387`) o abre un correo (`mailto:...`); si el dato no está disponible, se muestra `[PENDIENTE]`.
- El llamado a la acción se repite al final de la página, en la sección de contacto.

**Listo cuando:**
- El botón principal existe dentro del `<header>` o del primer `<section>` (hero) y es visible sin scroll en una pantalla de 375 px de ancho y en una de 1280 px.
- El texto del botón no contiene las frases "clic aquí", "más información" ni "enviar" genérico.
- El atributo `href` del botón comienza con `https://wa.me/`, `tel:` o `mailto:`, o muestra `[PENDIENTE]`.
- Existe un segundo botón o enlace de acción equivalente en la sección de contacto, al final de la página.

---

## 3. Diseño visual

**Qué cambia:**
- Jerarquía tipográfica clara: `<h1>`, `<h2>`, `<h3>` y párrafos tienen tamaños de fuente visiblemente distintos.
- Espacio en blanco suficiente entre secciones; ningún bloque de texto pegado a otro sin margen o padding.
- El texto tiene contraste adecuado sobre su fondo; los botones también son legibles.
- Se usan como máximo dos familias tipográficas, ambas legibles en pantalla.
- Todos los colores (primario `#0B4F6C`, acento `#F59E0B`, fondo `#F8FAFC`, texto `#0F172A`) están definidos como variables en `:root` y se referencian desde ahí; ningún valor hexadecimal fuera de `:root`.
- Las imágenes son archivos locales del negocio o placeholders con proporción consistente y texto descriptivo; sin URLs externas.

**Listo cuando:**
- El `font-size` de `<h1>` es mayor al de `<h2>`, que es mayor al de `<h3>`, que es mayor al de `<p>`.
- Cada sección tiene al menos `padding` o `margin` de 48 px arriba y abajo (en escritorio).
- El contraste de texto sobre fondo cumple ratio mínimo de 4.5:1 (WCAG AA) verificado con Lighthouse o DevTools.
- El CSS no declara más de dos valores distintos en `font-family` (excluyendo fallbacks genéricos como `sans-serif`).
- No hay ningún valor hexadecimal de color fuera del bloque `:root { }` en el `<style>`.
- No hay atributos `src` de `<img>` con URLs de internet (http/https apuntando a dominios externos).

---

## 4. Responsivo

**Qué cambia:**
- La página no genera scroll horizontal en ninguna pantalla desde 320 px.
- El menú de navegación es usable en celular: visible o con un botón hamburguesa que lo despliega.
- El texto tiene tamaño legible sin hacer zoom en móvil (mínimo 16 px en párrafos).
- Las columnas e imágenes se apilan o reducen sin cortarse en pantallas pequeñas.
- Los botones y enlaces tienen zona de toque suficiente (mínimo 44 × 44 px).
- El diseño se ve bien en 768 px de ancho (tableta).

**Listo cuando:**
- En Chrome DevTools con viewport de 375 px no aparece barra de scroll horizontal.
- Existe un control de navegación visible en celular (menú desplegable, hamburguesa o barra simplificada) que permite acceder a todas las secciones.
- El `font-size` de los párrafos en la media query de móvil es de al menos 16 px.
- Las imágenes y columnas de contenido tienen `max-width: 100%` o equivalente para evitar desbordamiento.
- Los botones principales tienen `min-height: 44px` y `min-width: 44px` (o `padding` equivalente).
- En un viewport de 768 px el diseño es funcional: sin texto cortado, sin elementos superpuestos.

---

## 5. SEO técnico básico

**Qué cambia:**
- `<title>` único y descriptivo: incluye nombre del negocio, servicios principales y ciudad, en unos 60 caracteres.
- `<meta name="description">` de unos 150 caracteres que invita a visitar el sitio.
- Atributo `lang="es"` en la etiqueta `<html>`.
- Todas las imágenes tienen atributo `alt` que describe lo que muestran.
- Etiquetas Open Graph: `og:title`, `og:description` e `og:image`.
- Archivos `sitemap.xml` y `robots.txt` presentes en la raíz del proyecto y accesibles por URL.

**Listo cuando:**
- El `<title>` tiene entre 50 y 65 caracteres e incluye "puerta7viajes", al menos uno de los servicios y "San Luis Potosí" o la ciudad correspondiente.
- La `<meta name="description">` tiene entre 140 y 160 caracteres.
- `<html lang="es">` está presente.
- Cada `<img>` del documento tiene un atributo `alt` no vacío que describe su contenido; los placeholders tienen un `alt` que describe la imagen esperada.
- Existen las etiquetas `<meta property="og:title">`, `<meta property="og:description">` y `<meta property="og:image">` en el `<head>`.
- Los archivos `sitemap.xml` y `robots.txt` existen en `c:\Users\93937070\mi-sitio-nuevo\` y no están vacíos.

---

## 6. Rendimiento y accesibilidad

**Qué cambia:**
- El sitio obtiene puntuación de 90 o más en Rendimiento y en Accesibilidad en Lighthouse para móvil.
- Las imágenes tienen dimensiones apropiadas para el tamaño en que se muestran (sin cargar imágenes más grandes de lo necesario).
- No se cargan librerías, frameworks ni scripts externos que no se usen.

**Listo cuando:**
- Lighthouse (modo móvil) reporta Performance ≥ 90 y Accessibility ≥ 90.
- No hay etiquetas `<script src="...">` ni `<link rel="stylesheet" href="...">` apuntando a CDNs o dominios externos.
- Cada imagen tiene atributos `width` y `height` explícitos (o equivalente en CSS) para evitar saltos de layout (CLS).
- El HTML valida sin errores críticos en el validador del W3C.

---

## 7. Sin datos inventados

**Qué cambia:**
- Todos los precios, teléfonos, direcciones, años, cifras y testimonios que aparecen en el sitio son reales (tomados de `AGENTS.md`) o están marcados explícitamente como `[PENDIENTE]`.
- No se usa ningún dato que no provenga del archivo de contexto del negocio.

**Listo cuando:**
- Cada dato verificable del sitio (teléfono, dirección, precio, horario) coincide con el valor en `AGENTS.md`:
  - Teléfono: 4442976387
  - Dirección: Avenida Corregidora Norte 1047, Col. Constituyentes del Parque, C.P. 76147
  - Horarios: L–V 10:00–18:00 / S–D 11:00–15:00
  - Precio asesoría de visa: \$1,000
  - Precio de viajes/vuelos/hospedajes/traslados: cotización personalizada (sin precio fijo)
- Cualquier dato no disponible en `AGENTS.md` aparece como `[PENDIENTE]` en el HTML.
- No hay testimonios, reseñas, calificaciones ni cifras estadísticas a menos que sean reales y estén en `AGENTS.md`.

---

## 8. Proceso con el agente

**Qué cambia:**
- Existe un archivo de contexto (`AGENTS.md`) con las secciones del negocio, cliente ideal, tono, diseño, datos reales y reglas técnicas.
- Existe este archivo `specs.md` con un spec por criterio del parcial, cada uno con "qué cambia" y "listo cuando".
- El historial de git muestra al menos una sesión de verificación sin cambios seguida de una corrección.
- El repositorio tiene al menos cuatro commits con mensaje descriptivo, incluyendo uno que dice "versión aprobada".

**Listo cuando:**
- `AGENTS.md` existe en la raíz del proyecto y contiene las secciones: negocio, público objetivo, identidad visual, reglas técnicas y reglas de git.
- `specs.md` existe en la raíz del proyecto con los 8 criterios del parcial, cada uno con "qué cambia" y "listo cuando".
- `git log --oneline` muestra al menos cuatro commits con mensajes descriptivos.
- Uno de esos commits tiene el mensaje exacto "versión aprobada".
- Existe al menos un commit de corrección posterior a un commit de verificación sin cambios (documentado en el historial).
