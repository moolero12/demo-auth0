# demo-auth0

Demostración local del registro, el inicio de sesión y la validación de un access token emitido por Auth0.

## Flujo de trabajo

El repositorio usa [delivery-workflow](https://github.com/venturars/delivery-workflow) `v2.2.1` para Codex. Tras clonar, instala las dependencias de APM con `apm install --frozen --target codex` y consulta `apm audit --ci`. Las skills y los agentes generados se mantienen locales.

El flujo necesita un archivo `.env` local con `GITHUB_TOKEN` y nunca se versiona. Node 24, Git Bash, GitHub CLI y APM son requisitos del paquete.
