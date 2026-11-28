# Datadog CI Visibility con GitHub Actions

Laboratorio práctico para observar ejecuciones de GitHub Actions desde Datadog CI/CD Optimization.

## ¿Qué incluye?

- Un workflow con jobs de validación y empaquetado.
- Ejecución manual desde GitHub Actions.
- Un fallo opcional e intencional para practicar diagnóstico.
- Pasos para conectar Datadog y consultar los resultados.

> **Importante:** subir el workflow al repositorio no conecta automáticamente Datadog. Para este laboratorio usamos la configuración de proveedor de CI de Datadog. En el flujo básico por GitHub App no hace falta añadir una API key de Datadog como secreto del repositorio.

## 1. Configurar Datadog

En la interfaz actual de Datadog:

1. Abre **Software Delivery → CI/CD Optimization**.
2. Entra en la pestaña **CI/CD Setup**.
3. En **Select features**, elige **Set up your CI provider**.
4. En **Select your CI provider**, selecciona **GitHub Actions**.
5. En **Manage GitHub Accounts and Repositories**, localiza la cuenta `aldo2510` y pulsa **Enable Account**.
6. Comprueba que el botón cambie a **Account Enabled**, como confirmación de que la cuenta quedó habilitada.

En este punto, Datadog indica dos cosas importantes:

- Solo se capturan las ejecuciones de pipelines realizadas después de habilitar el proveedor.
- Los resultados históricos no se procesan retroactivamente.

**No necesitas configurar Test Suite Setup para este laboratorio básico de CI Visibility.** La prioridad es ejecutar un pipeline nuevo y comprobar que Datadog recibe sus datos.

Documentación oficial: [GitHub Actions CI Visibility](https://docs.datadoghq.com/continuous_integration/pipelines/github/).

## 2. Ejecutar el workflow

1. Abre el repositorio: https://github.com/aldo2510/monitoring-datadog
2. Entra a la pestaña **Actions**.
3. Selecciona **Datadog CI Visibility Lab**.
4. Pulsa **Run workflow**.
5. Para la primera ejecución, deja `demo_failure` en `false` y ejecuta el workflow.
6. Espera a que finalice. Después vuelve a Datadog → **Software Delivery → CI/CD Optimization** y revisa los resultados.
7. Si quieres practicar diagnóstico, vuelve a ejecutar el workflow con `demo_failure` en `true`. El job opcional `Optional demo failure` fallará intencionalmente.

Puedes dejar abierta la sección **Waiting for pipeline results** en Datadog mientras ejecutas el workflow. La página explica que solo aparecerán resultados nuevos después de habilitar el proveedor.

Los datos pueden tardar unos minutos en aparecer. Si no los ves, confirma que el workflow terminó y que la cuenta sigue apareciendo como **Account Enabled**.

## 3. Actividad sugerida para la clase

1. Ejecutar el pipeline sin fallos.
2. Identificar el workflow, los jobs y su duración.
3. Ejecutarlo con `demo_failure=true` y encontrar el job fallido.
4. Comparar el resultado exitoso con el fallido.
5. Modificar los tiempos de espera del workflow y comparar las duraciones observadas.

## 4. ¿Qué se observa?

- Estado de las ejecuciones y los jobs.
- Duración e historial de pipelines.
- Fallos que permiten practicar troubleshooting.

Este laboratorio observa el proceso de CI de GitHub Actions. No configura APM ni instrumenta automáticamente la aplicación que pudiera construirse o desplegarse.

## 5. Solución de problemas

- **La cuenta no está habilitada:** vuelve a **CI/CD Setup → GitHub Actions → Manage GitHub Accounts and Repositories** y pulsa **Enable Account**.
- **No aparece el workflow en GitHub:** verifica que el archivo `.github/workflows/datadog-ci-visibility.yml` esté en la rama predeterminada y que GitHub Actions esté habilitado.
- **No aparece el pipeline en Datadog:** ejecuta una nueva ejecución después de habilitar la cuenta, espera unos minutos y vuelve a consultar CI/CD Optimization. Los datos anteriores a la activación no se procesan retroactivamente.
- **El job `Optional demo failure` falla:** es el resultado esperado con `demo_failure=true`. Usa `false` para una ejecución exitosa.
- **Datadog ofrece continuar a Test Setup:** puedes omitir ese paso para esta demo básica, porque aquí no configuramos métricas de pruebas ni cobertura.

## Recursos

- [Datadog: GitHub Actions CI Visibility](https://docs.datadoghq.com/continuous_integration/pipelines/github/)
- [Datadog: Getting Started with CI Visibility](https://docs.datadoghq.com/getting_started/ci_visibility/)
- [GitHub Actions: workflow_dispatch](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch)
