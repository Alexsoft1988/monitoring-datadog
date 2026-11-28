# Datadog CI Visibility con GitHub Actions

Laboratorio práctico para visualizar ejecuciones de GitHub Actions en Datadog CI/CD Optimization (CI Visibility).

## ¿Qué incluye?

- Un workflow de ejemplo con varios jobs y pasos medibles.
- Ejecución manual mediante `workflow_dispatch`.
- Un fallo intencional opcional para practicar diagnóstico.
- Pasos para conectar la cuenta de GitHub con Datadog.

> **Importante:** El workflow por sí solo no conecta GitHub con Datadog. Primero habilita el proveedor GitHub Actions desde la integración de Datadog. Para el método mediante GitHub App no necesitas una API key de Datadog ni un secreto de Datadog en este repositorio.

## 1. Conectar GitHub Actions a Datadog

En Datadog:

1. Abre **Integrations → GitHub**: https://app.datadoghq.com/integrations/github/
2. Conecta o crea la GitHub App de Datadog para tu cuenta personal.
3. Concede el permiso **Actions: Read only** y termina la instalación en GitHub.
4. En Datadog abre **Software Delivery → CI/CD Optimization → Add a Pipeline Provider → GitHub**. En la interfaz anterior, ve a **Software Delivery → CI Visibility → Add a Pipeline Provider**.
5. Habilita CI Visibility para tu cuenta o selecciona el repositorio `aldo2510/monitoring-datadog`.
6. En GitHub, confirma que Actions esté habilitado en el repositorio.

La integración oficial recopila información sobre workflows, jobs y ejecuciones. Este laboratorio básico no requiere instalar un Datadog Agent en una VM.

Documentación oficial: https://docs.datadoghq.com/continuous_integration/pipelines/github/

## 2. Ejecutar el laboratorio

1. En GitHub abre la pestaña **Actions**.
2. Selecciona **Datadog CI Visibility Lab**.
3. Pulsa **Run workflow**.
4. Para una ejecución exitosa, deja `demo_failure` en `false`.
5. Para practicar el diagnóstico, vuelve a ejecutarlo con `demo_failure` en `true`. El job opcional fallará intencionalmente.
6. En Datadog, vuelve a CI/CD Optimization / CI Visibility y busca el pipeline del repositorio.

Los datos pueden tardar unos minutos en aparecer. Si no los ves, revisa la instalación de la GitHub App, el permiso de lectura de Actions y que CI Visibility esté habilitado para el repositorio.

## 3. Actividad para los alumnos

1. Ejecutar un pipeline exitoso.
2. Identificar workflow, jobs y duración.
3. Ejecutar con `demo_failure=true` y localizar el job fallido.
4. Comparar la ejecución fallida con la exitosa.
5. Cambiar las pausas de demostración y observar el efecto en la duración.

## 4. Qué aporta Datadog y qué no

- **CI Visibility:** visualiza ejecuciones, estados, duración y fallos de pipelines de GitHub Actions.
- **No equivale a APM de la aplicación:** este ejercicio observa el CI, no instrumenta automáticamente la aplicación desplegada.
- **No requiere claves de Datadog en GitHub Secrets** para la integración básica por GitHub App.
- Algunas funciones y costes dependen del plan y la configuración de Datadog. Revisa el trial antes de habilitar funciones adicionales como el almacenamiento de logs.

## 5. Solución de problemas

- **No aparece ningún pipeline:** revisa la GitHub App, el permiso Actions: Read only y que CI Visibility esté habilitado para el repositorio.
- **No aparece el botón Run workflow:** confirma que el YAML está en `.github/workflows/` de la rama predeterminada y que Actions está habilitado.
- **Quiero una ejecución exitosa:** usa `demo_failure=false`.
- **El job demo-failure falla:** es el resultado esperado con `demo_failure=true`; ejecuta de nuevo con `false` para la siguiente actividad.

## Recursos

- [Datadog: GitHub Actions CI Visibility](https://docs.datadoghq.com/continuous_integration/pipelines/github/)
- [Datadog: Getting Started with CI Visibility](https://docs.datadoghq.com/getting_started/ci_visibility/)
- [GitHub Actions: workflow_dispatch](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch)
