# Cómo contribuir

## Una rama por cambio

Crea una rama desde `main` para cada cambio, con `git switch -c nombre-del-cambio`.

## Mensajes de commit

- Escribe un resumen imperativo de 50 caracteres como máximo, con prefijo `feat:`, `fix:` o `docs:` según el cambio.
- Deja una línea en blanco y explica en el cuerpo por qué haces el cambio.

## Integrar y publicar

Fusiona la rama en `main` con `git merge`, publica con `git push` y borra la rama.

## Pull requests

1. Crea una rama para cada cambio.
2. Sube la rama a GitHub con `git push -u origin nombre-rama`.
3. En GitHub, entra en Pull requests y pulsa New pull request.
4. Selecciona `main` como base y tu rama como compare.
5. Pulsa Create pull request y solicita una revisión.
6. Cuando esté aprobada, integra los cambios en main.
