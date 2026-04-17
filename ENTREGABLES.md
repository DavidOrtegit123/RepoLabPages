# Entregables del Laboratorio 1

## Entregable 1. URL del repositorio

Pendiente de completar cuando se publique el repositorio en GitHub.

## Entregable 2. URL de GitHub Pages

Pendiente de completar cuando se active `GitHub Pages` sobre la rama `staging`.

## Entregable 3. Evidencia de `develop`

Incluye una captura donde se vea:

- el workflow ejecutado sobre `develop`
- el job `quality`
- el artefacto `develop-dist`

## Entregable 4. Evidencia de promoción

Incluye una captura o explicación breve donde se vea:

- el merge de `develop` hacia `staging`
- el workflow exitoso de `staging`

## Entregable 5. Evidencia del sitio publicado

Incluye una captura del sitio desplegado en GitHub Pages donde se observe:

- `staging` como entorno actual
- la versión visible

## Entregable 6. Reflexión breve

`develop` y `staging` cumplen papeles distintos dentro del flujo de entrega. En
`develop` se integran y validan cambios antes de publicarlos, mientras que
`staging` representa un entorno controlado donde revisamos lo que sí está listo
para mostrarse. GitHub Actions automatiza la instalación, el build, la validación
y el despliegue, reduciendo errores manuales y dando trazabilidad a cada cambio.
Que la app funcione en local no es suficiente porque el entorno real de
despliegue puede fallar por rutas, builds o configuración. El pipeline confirma
que el proyecto también funciona en condiciones reproducibles antes de promoverlo.

