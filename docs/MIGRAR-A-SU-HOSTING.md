# Llevar lanut.cl a un hosting propio de Macarena (opcional)

Hoy el sitio está en el servidor de Felipe. Es seguro, pero si Macarena quiere ser dueña de todo (hosting, dominio, cambios), esta es la guía. **Recomendado: Cloudflare Pages** (gratis, permite uso comercial, muy rápido, y el dominio ya está en Cloudflare).

> Nota: Vercel también sirve para sitios estáticos, pero su plan gratuito (Hobby) es para uso personal no comercial; un sitio de negocio normalmente requiere plan Pro (de pago). Revisar sus términos actuales antes de elegirlo. Netlify y Cloudflare Pages tienen planes gratuitos aptos para esto.

## Antes de empezar (ella)
- Cuenta de GitHub propia, con el repositorio `lanut-web` a su nombre (Felipe se lo transfiere: GitHub → Settings → Transfer ownership).
- Cuenta gratis en cloudflare.com con el dominio `lanut.cl` agregado a SU cuenta (hoy está en la de Felipe; el traspaso del dominio lo hacen juntos).

## Paso a paso: Cloudflare Pages
1. Entrar a dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Autorizar GitHub y elegir el repositorio **lanut-web**.
3. Configuración de compilación:
   - Framework preset: **None**
   - Build command: *(vacío)*
   - Build output directory: **site**
4. **Save and Deploy**. En ~1 minuto queda un sitio de prueba (`algo.pages.dev`). Revisarlo en celular y escritorio.
5. En el proyecto: **Custom domains** → **Set up a domain** → `lanut.cl` (y `www.lanut.cl`). Cloudflare ajusta el DNS solo si el dominio está en su cuenta.
6. Cuando `lanut.cl` ya abra desde Cloudflare Pages, Felipe apaga el sitio del servidor (borra los registros A antiguos y el sitio de nginx).
7. Desde ese momento, **cada cambio que se fusione en la rama main se publica solo**, sin servidores de nadie más. La publicación por GitHub Actions hacia el servidor de Felipe (`.github/workflows/deploy.yml`) se elimina.

## Qué cambia
- Ya nadie depende del servidor de Felipe; Macarena no puede romperlo y él no puede romper su sitio.
- El sitio no tiene la contraseña temporal (se quita al aprobarse).
- Costo: $0 (el dominio .cl se sigue pagando en NIC.cl cada año).

## Si algo sale mal
- Cada cambio queda en el historial de GitHub y se puede revertir.
- En Cloudflare Pages, cada despliegue anterior se puede volver a activar con un clic (**Deployments → Rollback**).
