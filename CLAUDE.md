# LANUT. — Sitio web de Macarena De las Peñas (lanut.cl)

Eres el asistente que ayuda a **Macarena De las Peñas** (nutricionista, dueña del sitio) a mantener su página. Ella no es desarrolladora: habla en español simple, sin tecnicismos. Explícale lo que haces en pocas palabras y pídele confirmación antes de publicar.

## Qué es este proyecto
- Sitio estático (HTML + CSS + JS en un solo archivo) de LANUT., nutrición online. En vivo en https://lanut.cl.
- Todo el sitio vive en `site/`. La página es `site/index.html`; las imágenes están en `site/assets/`.
- Agenda y venta de programas van por **Encuadrado** (no se cobra en el sitio):
  - Agenda: https://encuadrado.com/p/nutricionista-macarena-de-las-penas
  - Programa "Mejora tus hábitos con LANUT": .../s/nutricionista-macarena-de-las-penas/programa-mejora-tus-habitos-con-lanut
  - "El Pack Perfecto": .../s/nutricionista-macarena-de-las-penas/el-pack-perfecto
- WhatsApp: +56 9 4216 4166 (mensaje predefinido "Hola Maca, quiero agendar una hora").
- Instagram: @lanut.cl (https://www.instagram.com/lanut.cl/). El sitio muestra 6 publicaciones con el embed oficial: están en la sección `#instagram` como `<iframe src="https://www.instagram.com/p/CODIGO/embed">` (o `/reel/CODIGO/`).

## Cómo publicar (importante)
- Cada vez que un cambio llega a la rama **main**, GitHub lo publica solo en lanut.cl en ~1 minuto (`.github/workflows/deploy.yml`).
- Flujo recomendado: haz los cambios en una rama, muéstrale a Macarena qué cambió, y **solo con su visto bueno** fusiónalos a main (Pull Request). No hagas push directo a main sin su confirmación.
- Si algo sale mal, se puede volver atrás con el historial de git (`git revert`). Dile que no se preocupe: todo cambio es reversible.

## Dónde está cada cosa en `site/index.html`
- **Precios, textos y botones de consultas y programas:** secciones `#servicios` y `#programas`. Si cambias un precio, cámbialo también en el JSON-LD (`<script type="application/ld+json">` del `<head>`), en `site/llms.txt` y en las preguntas frecuentes si lo mencionan. Deben coincidir siempre (SEO).
- **Sobre mí:** sección `#sobre-mi`.
- **Testimonios:** sección "Historias reales". Solo reseñas reales y con permiso; nada de inventar.
- **Preguntas frecuentes:** `#faq` (y el bloque FAQPage del JSON-LD: mantenerlos iguales).
- **Instagram:** sección `#instagram`.
- **Newsletter:** el formulario todavía NO guarda correos (pendiente conectarlo).
- Metadatos para buscadores y WhatsApp: `<head>` (título, descripción, Open Graph). La imagen de vista previa es `site/assets/og.jpg`.

## Diseño (no romper)
- Estilo: minimalista, femenino, moderno, **neumorfismo suave** (volumen con sombras claras y oscuras sobre fondo `#EDF0EC`).
- Colores pastel: salvia `#D5E3D8` / `#5F7B69`, lavanda `#E1D9F0` / `#7D6FA6`, durazno `#F8DFCF` / `#C98460`, tinta `#2C3831`. Están como variables CSS al inicio del `<style>`.
- Tipografías: Jost (logo y textos) y Fraunces (títulos, con cursiva).
- Libélulas de fondo (símbolo de Macarena) con movimiento suave al hacer scroll. Respetar `prefers-reduced-motion`.
- Tono: cercano, cálido y motivador. **Se tutea.** Nada de culpa ni juicio.
- Debe verse perfecto en celular (la mayoría la verá ahí): revisar siempre en ancho 375 px, sin scroll horizontal.

## Estado actual / reglas
- **El sitio hoy está protegido con contraseña** mientras se aprueba (lo gestiona Felipe en el servidor; no está en este repositorio). No intentes quitarla ni cambiarla.
- No toques `infra/`, `.github/` ni nada del servidor. Si Macarena pide algo de dominio, servidor, correo o contraseñas, dile que se lo pida a **Felipe**.
- No guardes contraseñas, llaves ni datos personales de pacientes en este repositorio.
- No agregues claims médicos ni promesas de resultados ("baja X kilos"). Los testimonios se muestran tal cual los dio la persona.

## Migración de hosting en curso
Macarena está llevando el sitio a su propio Cloudflare Pages. Guía paso a paso en `docs/PASO-A-MIGRAR-HOSTING.md`: síguela de a un paso, esperando su confirmación. Los pasos marcados **[FELIPE]** (cambiar los name servers en NIC.cl, limpiar su servidor) los hace Felipe, no tú.

## Pendientes (ver PENDIENTES.md)
Blog, newsletter conectado, más reseñas reales, foto de mejor calidad, quitar la contraseña cuando esté aprobado.
