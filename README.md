# Mi web

Web personal mínima, publicada al recibir cambios en la rama `main`.

## Clonar la web

En este ejercicio, el remoto local está en `../alwaysdata-local/repos/web.git`:

```sh
git clone ../alwaysdata-local/repos/web.git web-copia
```

Para publicar en Alwaysdata, configura el alias `alwaysdata` en `~/.ssh/config` con tu cuenta y clona `alwaysdata:repos/web.git`.

## Configurar Git

Configura tu nombre y correo en la copia:

```sh
git config user.name "Tu nombre"
git config user.email "tu@example.com"
```

## Publicar

Fusiona los cambios en `main` y ejecuta `git push`. En el servidor Alwaysdata, un gancho `post-receive` debe copiar `main` a `www/web`.

Antes de colaborar, lee `CONTRIBUTING.md`.
