# Migrar lanut.cl al hosting de Macarena — "Paso A"

> **Para Claude (asistente de Macarena):** guía a Macarena paso a paso, en español simple, de a un paso por vez, esperando que confirme cada uno. Usa **Cloudflare Pages** (gratis, uso comercial permitido). Aquí SÍ puedes explicar y ayudar con esta migración, aunque en `CLAUDE.md` diga que no toques el servidor: lo que no debes hacer es tocar el servidor de Felipe ni sus claves. Las partes que dependen de Felipe están marcadas **[FELIPE]**; no las intentes hacer tú.

## Qué se logra
El sitio pasa del servidor de Felipe a la cuenta de Macarena en Cloudflare Pages. El dominio `lanut.cl` **sigue a nombre de Felipe** en NIC.cl; solo cambia a dónde apunta. Sin caída si se respeta el orden.

## Antes de empezar (Macarena)
- [ ] Cuenta gratis en **cloudflare.com** (con su correo; guardar bien la clave).
- [ ] Su cuenta de GitHub `LANUT-lab` con acceso a `lanut-web` (ya lo tiene).
- [ ] Decidir: el sitio hoy está con contraseña. **Al migrar quedará público**, porque su nuevo hosting no la tendrá. Confirmar que ya está aprobado.

## Paso 1 — Publicar el sitio en Cloudflare Pages (sin tocar el dominio todavía)
1. Entrar a dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Autorizar GitHub y elegir el repositorio **lanut-web**.
3. Configuración:
   - Framework preset: **None**
   - Build command: *(dejar vacío)*
   - Build output directory: **site**
4. **Save and Deploy**. En ~1 minuto queda una dirección de prueba tipo `lanut-web.pages.dev`.
5. Abrir esa dirección y revisar en celular y PC: foto, libélulas, botones de WhatsApp/Encuadrado, posts de Instagram, preguntas frecuentes. Si algo se ve mal, **no seguir**; avisar a Felipe.

## Paso 2 — Agregar el dominio a su Cloudflare
1. En su Cloudflare: **Domains** → **Onboard a domain** → escribir `lanut.cl` → plan **Free**.
2. Cloudflare le mostrará **dos name servers nuevos** (ej. `xxxx.ns.cloudflare.com` y `yyyy.ns.cloudflare.com`). **Copiarlos exactos y enviárselos a Felipe.** Ojo: pueden ser distintos a los que usa Felipe hoy.
3. NO crear registros A apuntando al servidor de Felipe. Lo siguiente es conectar el dominio a Pages (Paso 4).

## Paso 3 — [FELIPE] Cambiar los name servers en NIC.cl
1. Entrar a su cuenta en nic.cl → seleccionar `lanut.cl` → modificar la **delegación / servidores de nombres**.
2. Reemplazar `austin.ns.cloudflare.com` y `olivia.ns.cloudflare.com` por los dos que Macarena le pasó. Guardar.
3. Avisar a Macarena. La propagación suele tardar de minutos a unas horas.

## Paso 4 — Conectar `lanut.cl` a Cloudflare Pages
1. Cuando Cloudflare muestre el dominio como **Active** en la cuenta de Macarena (botón **Check nameservers now** si tarda):
2. **Workers & Pages** → proyecto `lanut-web` → **Custom domains** → **Set up a domain** → `lanut.cl`, y repetir con `www.lanut.cl`.
3. Cloudflare crea los registros DNS y el HTTPS solo. Esperar a que el estado diga **Active**.

## Paso 5 — Verificar
- Abrir https://lanut.cl y https://www.lanut.cl: deben cargar sin pedir contraseña y con candado.
- Compartir el link por WhatsApp y comprobar que sale la vista previa (logo + fondo).
- Revisar que el sitio sea el de Cloudflare: cambiar algo mínimo en el repositorio y ver que se publica solo (Cloudflare Pages publica cada vez que se fusiona un cambio en `main`).

## Paso 6 — Limpieza (cuando todo funcione)
1. **[FELIPE]** Sacar `lanut.cl` de su propia cuenta de Cloudflare (ya sin uso) y apagar el sitio en su servidor (nginx + `/var/www/lanut`).
2. **[FELIPE o Macarena]** Eliminar `.github/workflows/deploy.yml` del repositorio y los secretos `DEPLOY_*`, porque ya no se publica en el servidor de Felipe (si queda, falla sin hacer daño).
3. Actualizar `PENDIENTES.md`: quitar el pendiente de la contraseña y marcar la migración como hecha.

## Si algo sale mal
- Antes del Paso 3 nada cambió en el dominio: se puede abandonar sin riesgo.
- Si después del Paso 3 el sitio no abre: Felipe puede volver a poner los name servers anteriores (`austin` y `olivia`) en NIC.cl y el sitio vuelve a su servidor.
- Cada versión anterior del sitio se puede reactivar en Cloudflare Pages: **Deployments → Rollback**.

## Más adelante (opcional)
Traspaso formal del dominio a nombre de Macarena en NIC.cl ("Cambio de Titular"): ella crea una cuenta de usuario en nic.cl y Felipe inicia el trámite. Se hace al final, cuando todo esté estable.
