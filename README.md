# 💼 Portafolio Profesional - Richard Stalyn Rodriguez Villarreal

Portafolio web para presentar mi perfil profesional, experiencia, stack y proyectos reales.

## 🚀 Versión publicada

🌐 **https://riccijandro.cyrshop.app/**

Publicado con **GitHub Pages** desde la rama `main` (raíz del repositorio). El dominio está en `CNAME` y en
Cloudflare apunta con un registro CNAME a `riccijandroupec.github.io` (sin proxy). Cada `git push` a `main`
actualiza el sitio en uno o dos minutos.

## 📝 Descripción

Marca personal de Richard Stalyn Rodriguez Villarreal, Ingeniero en Computación en Ibarra, Ecuador, con enfoque en:

- 💻 Sistemas de gestión con **Laravel** y apps **Android en Flutter y Kotlin**
- 🧾 Puntos de venta con **facturación electrónica del SRI**
- 🤖 Automatización de procesos con IA (Playwright + Gemini/DeepSeek)
- 🌍 Código abierto

## 🗂️ Proyectos que muestra

| Proyecto | Qué es | Enlace |
|---|---|---|
| Valkyria | Web, panel y app Flutter para un box de CrossFit (cliente real) | [valkyria.cyrshop.app](https://valkyria.cyrshop.app/) |
| Daness | Agenda, fichas clínicas, seguimiento de medidas, vista TV y página pública del spa (cliente real) | [daness.cyrshop.app](https://daness.cyrshop.app/) (panel privado) |
| Quindello | Walkie talkie sin internet en Kotlin: red mesh por Bluetooth, voz Opus, SOS, cifrado y firmas | [quindello.cyrshop.app](https://quindello.cyrshop.app/) |
| Quinde POS | Punto de venta con facturación SRI: escritorio (Java, GPL) y Android (Flutter) | [quindepos.cyrshop.app](https://quindepos.cyrshop.app/) |
| POS multi-tenant | SaaS de punto de venta y facturación para varios comercios | privado |
| Bot de WhatsApp | Recargas y pagos con IA y Playwright | [GitHub](https://github.com/RiccijandroUpec/WebScraper) |
| RickTech | Gestión de catering con IA generativa | privado |
| Dietas hospitalarias | Seguimiento de dietas de pacientes | [GitHub](https://github.com/RiccijandroUpec/dietas-hospital) |
| CyR Shop | Tienda en línea con pedido por WhatsApp | [cyrshop.app](https://cyrshop.app/) |
| Agenda de Crédito | App Android de uso interno (Flutter + Kotlin, SQLCipher) | privado |
| Kiosko de Impresiones | El cliente sube su archivo desde el celular, el local confirma el pago con PIN y se imprime (Laravel, Node.js, Flutter). Bot de WhatsApp en piloto | [kiosko.cyrshop.app](https://kiosko.cyrshop.app/) |
| Spranger Lab | Plataforma y generador de libros de Computación, Inicial a 7.º EGB (Node.js, WebSocket) | uso en el laboratorio de la U.E. Eduard Spranger |
| Cambio | Calculadora de vuelto con modo práctica, sin internet ni permisos (Android, 13 KB), como destacado con capturas | prueba cerrada en Google Play |

## 🧭 Secciones

Proyectos · **Servicios** (sistemas a medida para negocios, con proceso de trabajo y botón de WhatsApp propio) · Stack · Experiencia · Sobre mí · Contacto.

## ✨ Características

- 📱 Diseño adaptable a móvil, con tema claro y oscuro
- 📊 Métricas de GitHub en vivo desde la API pública
- 💬 Contacto directo por WhatsApp (sin backend)
- 🔍 SEO técnico: Open Graph, Twitter Cards, JSON-LD (`Person`), canonical, robots y sitemap
- 🖼️ Imágenes en WebP con carga diferida

## 📂 Estructura

| Archivo | Para qué sirve |
|---|---|
| [index.html](index.html) | Página principal |
| [styles.css](styles.css) | Estilos |
| [script.js](script.js) | Menú, tema, animaciones y métricas de GitHub |
| [img/](img/) | Foto (`avatar.webp` en la portada; `avatar.png` lo usan los CV) y capturas de proyectos en WebP |
| [Riccijandro-CV.html](Riccijandro-CV.html) / [Riccijandro-CV.pdf](Riccijandro-CV.pdf) | **CV de desarrollador** (2 páginas A4) en web y el PDF que se descarga desde el sitio. Sin teléfonos de referencias ("disponibles bajo solicitud") |
| [cv comercial/](cv%20comercial/) | CV comercial de 2 páginas |
| [og-image.png](og-image.png) | Imagen al compartir el enlace (WhatsApp, LinkedIn, Facebook) |
| `robots.txt`, `sitemap.xml`, `site.webmanifest`, `favicon.svg`, `CNAME`, `.nojekyll` | Buscadores, ícono, dominio y GitHub Pages |

## 🧪 Ejecución local (XAMPP)

1. La carpeta está en `C:/xampp/htdocs/portafolio`.
2. Inicia Apache desde el panel de XAMPP.
3. Abre `http://localhost/portafolio/`.

## ⚙️ Cómo actualizar

- **Textos, proyectos y experiencia:** [index.html](index.html).
- **Capturas nuevas:** guárdalas en `img/` en **WebP** (unos 1200 px de ancho las de escritorio y 540–600 px las
  de celular), con `width`, `height`, `alt` y `loading="lazy"`.
- **CV en PDF:** edita [Riccijandro-CV.html](Riccijandro-CV.html) y genera el PDF con Chrome (respeta fuentes y diseño):
  `chrome --headless=new --no-pdf-header-footer --print-to-pdf=Riccijandro-CV.pdf http://localhost/portafolio/Riccijandro-CV.html`
  (o ábrelo en Chrome → Imprimir → Guardar como PDF, márgenes "Ninguno"). Debe quedar en 2 páginas.
- Si cambias mucho el contenido, actualiza la fecha de `sitemap.xml`.

## 📬 Contacto

El botón de contacto abre WhatsApp (`wa.me/593983185069`) con un mensaje precargado. Se edita en el enlace dentro
de [index.html](index.html).

## 📄 Licencia

Uso personal y profesional de portafolio.
