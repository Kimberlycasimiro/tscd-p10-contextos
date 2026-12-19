# tscd-p10-contextos

Workflow de GitHub Actions que inspecciona variables de contexto sin mostrar
secretos y que toma decisiones segun el evento que lo dispara.

- Fichero: `.github/workflows/contextos.yml`
- Disparadores: push a `main` y ejecucion manual (`workflow_dispatch`) con las
  entradas `entorno`, `nivel` y `mensaje`.
- Contextos usados: `github`, `env`, `vars`, `inputs`, `job`, `steps`,
  `runner`, `strategy`, `matrix`, `needs` y `secrets` (solo para comprobar que
  el token existe, nunca para imprimirlo).
- Variable del repositorio: `NOMBRE_PROYECTO` (Settings > Secrets and
  variables > Actions > Variables). Es opcional y no es sensible.
