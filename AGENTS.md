# AGENTS.md — puerta7viajes

Este archivo contiene el contexto del negocio y las reglas técnicas y de Git que deben seguirse en todo momento al construir y mantener el sitio web.

---

## 1. Contexto del negocio

- **Nombre del negocio:** puerta7viajes
- **Ciudad:** Querétaro
- **Qué vende (servicios):**
  - Viajes nacionales
  - Compra de vuelos y hospedajes
  - Ayuda de traslado
  - Asesorías con el trámite de visa
- **A quién le vende (público objetivo):** Todo tipo de viajeros: familias, grupos de amigos y empresas.
- **Teléfono:** 4442976387
- **Dirección:** Avenida Corregidora Norte 1047, Col. Constituyentes del Parque, C.P. 76147
- **Horarios de atención:**
  - Lunes a viernes: 10:00 a 18:00
  - Sábado y domingo: 11:00 a 15:00
- **Precios:**
  - Viajes, vuelos, hospedajes y traslados: atención y cotización personalizada según el destino (sin precios fijos).
  - Asesoría / trámite de visa: **$1,000**

---

## 2. Identidad visual, materiales y tono

- **Paleta de colores elegida (Azul Horizonte):**
  - Primario: `#0B4F6C`
  - Secundario / Acento: `#F59E0B`
  - Fondo: `#F8FAFC`
  - Texto principal: `#0F172A`
- **Logo e imágenes:**
  - El negocio ya cuenta con logo e imágenes propias. Integrados en `img/`: `logo.png`, `hero-puerta7.jpg`, `destino-vertical.jpg` y `destinos-nacionales.jpg`.
  - Siguen `[PENDIENTE]` (sin foto propia todavía): la foto de "Asesoría presencial" y la de "fachada o mapa local"; esos dos espacios se quedan como `placeholder` hasta tener una foto real.
  - **Regla de imágenes:** Nunca usar imágenes externas de internet. Mientras no estén integrados los archivos locales o si falta alguna foto, usar un recuadro visual (`placeholder`) con texto descriptivo.
- **Tono de los textos:**
  - **Cercano y confiable:** comunicación amable, clara, accesible y profesional que transmita seguridad al planear viajes o realizar trámites.

---

## 3. Reglas técnicas

- **Archivo único:** Todo el sitio debe vivir en un solo archivo `index.html` con el CSS incluido adentro (dentro de `<style>`).
- **Sin librerías externas:** Usar únicamente HTML y CSS puros (sin frameworks, sin CDNs, sin librerías externas).
- **Variables CSS en `:root`:** Definir todos los colores de la paleta dentro de `:root` usando variables CSS.
- **Jerarquía de encabezados:** Utilizar **un solo `<h1>`** en toda la página.
- **Diseño adaptable:** Debe verse y funcionar bien en celular (diseño responsivo para pantallas móviles y de escritorio).
- **Imágenes y logo:** Usar únicamente archivos locales del negocio o recuadros (`placeholder`) si algún archivo aún no está disponible; prohibido usar URLs de imágenes de internet.

---

## 4. Reglas de Git

- **Repositorio remoto autorizado:** Se permite conectar este proyecto y hacer `git push` al repositorio `https://github.com/uzytorres10/puerta7viajes.git` (`origin`).
- **Nunca borrar el historial:** No usar comandos que reescriban o eliminen el historial (por ejemplo: `git reset --hard`, `git rebase`, `git commit --amend`, ni eliminar `.git`).
- **Preguntar antes de regresar una versión:** Antes de revertir o restaurar archivos o commits a una versión anterior (`git restore`, `git checkout`, `git revert`, etc.), siempre preguntar y esperar confirmación del usuario.
