# LANUT — Pendientes

Sitio en vivo: https://lanut.cl (código en `site/`, publicar con `bash deploy.sh`).

## Hecho
- [x] Sitio publicado en lanut.cl con HTTPS, SEO/GEO, agenda y compra vía Encuadrado, WhatsApp e Instagram real
- [x] Testimonios reales (María F. y usuario anónimo, de Encuadrado) + el de -17 kg

## Pendientes de Felipe / Claude
- [ ] **Migración al hosting de Macarena (Paso A)**: seguir `docs/PASO-A-MIGRAR-HOSTING.md`. Felipe debe cambiar los name servers en NIC.cl cuando ella se los pase, y luego limpiar su servidor/Cloudflare.
- [ ] **Quitar la contraseña del sitio cuando esté aprobado** (hoy lanut.cl pide usuario y clave; la vista previa de WhatsApp está exceptuada). Se quita borrando las 3 líneas `auth_basic...`/`X-Robots-Tag` de `/etc/nginx/sites-available/lanut.cl` en el servidor y recargando nginx (pídeselo a Claude). La clave se guarda en `/etc/nginx/.htpasswd-lanut`, no en esta carpeta.
- [ ] **Crear un blog** (recetas, tips, artículos; ayuda al SEO/GEO)
- [ ] Conectar el formulario del newsletter (hoy no guarda correos) y el eBook de regalo
- [ ] Traspaso a Macarena: repo privado `lanut-web` (felipedlpd) con código subido y publicación automática probada (OK). Falta invitar a Macarena (necesita su usuario de GitHub) y hacer la primera prueba con ella en su PC. Guías: `docs/PROMPT-MACARENA.md` y `docs/MIGRAR-A-SU-HOSTING.md` (opcional, Cloudflare Pages)
- [ ] Mejorar el dibujo de la libélula (ilustración más fina)

## Paso a paso para Macarena (para que ella pueda alimentar la página)
1. **Crear cuenta de GitHub** (gratis) en github.com y pasarle su usuario a Felipe, para que la invite al repositorio privado de LANUT.
2. **Instalar la app de Claude para escritorio (Windows)** desde claude.ai/download e iniciar sesión. Confirmar que su plan permita usar Claude Code (plan de pago; revisar precio actual en claude.ai).
3. Abrir la pestaña **Code**, elegir el repositorio de LANUT y pegar el prompt inicial que dejará Felipe.
4. Pedirle los cambios a Claude en lenguaje normal (textos, precios, fotos, artículos). Al aprobarlos, el sitio se publica solo.
5. **Reunir material para el blog:** tipo de artículos que quiere publicar, frecuencia, y fotos propias de sus recetas.
6. **Reseñas reales:** ir sumando más testimonios (con permiso de las personas) para reemplazar/ampliar los actuales.
7. **Foto:** buscar una foto suya de mejor calidad (o más fotos) para el inicio y "Sobre mí".
8. **eBook de regalo:** tener el archivo listo (PDF) para conectarlo al newsletter.
