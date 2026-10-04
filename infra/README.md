# Infraestructura (solo Felipe)

- Servidor Oracle (Ubuntu 22.04), nginx + Let's Encrypt. Sitio en `/var/www/lanut`.
- DNS en Cloudflare (registros A `@` y `www`, solo DNS).
- `nginx-lanut.conf`: configuración base del sitio (el servidor tiene además HTTPS de certbot y la contraseña temporal).
- Publicación: GitHub Actions (`.github/workflows/deploy.yml`) con una llave SSH restringida a `rrsync /var/www/lanut`: solo puede copiar archivos a esa carpeta.
- Los datos del servidor, la llave principal y las claves NO están en este repositorio.
