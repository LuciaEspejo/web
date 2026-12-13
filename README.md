# Mi web

Web personal mínima, publicada al recibir cambios en la rama `main`.

## Clonar la web

Registra tu clave pública en GitHub y usa
`git clone git@github.com:LuciaEspejo/web.git`.


## Configurar Git

Configura tu nombre y correo en la copia:

```sh
git config user.name "Tu nombre"
git config user.email "tu@example.com"
```

## Publicar

Fusiona los cambios en `main` y ejecuta `git push`. En el servidor Alwaysdata, un gancho `post-receive` debe copiar `main` a `www/web`.

Antes de colaborar, lee `CONTRIBUTING.md`.
