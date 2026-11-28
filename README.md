# Datadog CI Visibility con GitHub Actions

Laboratorio práctico para observar ejecuciones de GitHub Actions desde Datadog CI/CD Optimization.

## ¿Qué incluye?

- Un workflow con jobs de validación y empaquetado.
- Ejecución manual desde GitHub Actions.
- Un fallo opcional e intencional para practicar diagnóstico.
- Pasos para conectar Datadog, visualizar pipelines y repetir el laboratorio en clase.

> **Importante:** subir el workflow al repositorio no conecta automáticamente Datadog. Para este laboratorio usamos la configuración de proveedor de CI de Datadog. En el flujo de integración por GitHub App no hace falta añadir una API key de Datadog como secreto del repositorio.

## 1. Configurar Datadog

En la interfaz actual de Datadog:

1. Abre **Software Delivery → CI/CD Optimization**.
2. Entra en **CI/CD Setup**.
3. En **Select features**, elige **Set up your CI provider**.
4. En **Select your CI provider**, selecciona **GitHub Actions**.
5. En **Manage GitHub Accounts and Repositories**, localiza la cuenta `aldo2510` y pulsa **Enable Account**.
6. Confirma que el botón muestre **Account Enabled**.

Datadog solo captura ejecuciones nuevas después de habilitar el proveedor; no procesa retroactivamente los resultados históricos.

**No necesitas configurar Test Suite Setup para este laboratorio básico de CI Visibility.**

Documentación oficial: [GitHub Actions CI Visibility](https://docs.datadoghq.com/continuous_integration/pipelines/github/).

## 2. Ejecutar el workflow

1. Abre el repositorio: https://github.com/aldo2510/monitoring-datadog
2. Entra a **Actions**.
3. Selecciona **Datadog CI Visibility Lab**.
4. Pulsa **Run workflow**.
5. Para una ejecución exitosa, deja `demo_failure` en `false` y ejecuta el workflow.
6. Para practicar diagnóstico, vuelve a ejecutarlo con `demo_failure` en `true`. El job `Optional demo failure` fallará intencionalmente.

## 3. Ver los resultados en Datadog

1. Abre [CI/CD Optimization](https://app.datadoghq.com/ci/ci-cd).
2. Selecciona **Explorer** y luego la vista **Executions**, si no aparece seleccionada.
3. En el filtro de repositorio, busca `github.com/aldo2510/monitoring-datadog`.
4. Ajusta el rango de tiempo en la esquina superior derecha para incluir la hora de la ejecución.
5. En la tabla de resultados, abre el **Pipeline ID** para inspeccionar una ejecución.
6. Compara una ejecución exitosa con la fallida.

En el laboratorio de ejemplo, se observaron dos ejecuciones: una exitosa y otra fallida. El fallo fue intencional. Los tiempos y la cantidad de ejecuciones variarán según las nuevas pruebas.

Si los resultados no aparecen inmediatamente, espera unos minutos y actualiza la vista. Confirma también que el workflow haya terminado y que la cuenta de GitHub siga como **Account Enabled**.

## 4. Actividad sugerida para la clase

1. Ejecutar el pipeline con `demo_failure=false`.
2. Encontrar la ejecución en Explorer y revisar la duración.
3. Ejecutarlo con `demo_failure=true`.
4. Abrir el Pipeline ID fallido e identificar el job que falló.
5. Comparar la ejecución exitosa con la fallida.
6. Modificar los tiempos de espera del workflow y comparar las duraciones.

## 5. Preparar una demostración desde cero

No hace falta borrar el repositorio ni desinstalar la GitHub App para repetir el laboratorio.

1. En Datadog Explorer, establece un rango de tiempo corto, por ejemplo **Past 15 Minutes**, si está disponible.
2. Conserva el filtro del repositorio `github.com/aldo2510/monitoring-datadog`.
3. Ejecuta el workflow exitoso y luego el fallido durante la demostración.

**Importante:** cambiar el rango de tiempo oculta las ejecuciones antiguas fuera de ese intervalo, pero no las elimina. Borrar una ejecución de GitHub Actions tampoco garantiza que desaparezca de Datadog. No desinstales la GitHub App ni deshabilites la cuenta solo para limpiar la vista.

Si necesitas un historial completamente separado para otro grupo de alumnos, considera utilizar un repositorio de laboratorio nuevo y habilitarlo en Datadog.

## 6. ¿Qué se observa?

- Estado e historial de ejecuciones.
- Duración del pipeline.
- Repositorio y rama asociados.
- Jobs y fallos que permiten practicar troubleshooting.

Este laboratorio observa el proceso de CI de GitHub Actions. No configura APM ni instrumenta automáticamente la aplicación que pudiera construirse o desplegarse.

## 7. Solución de problemas

- **La cuenta no está habilitada:** ve a **CI/CD Setup → GitHub Actions → Manage GitHub Accounts and Repositories** y pulsa **Enable Account**.
- **No aparece el workflow en GitHub:** verifica que `.github/workflows/datadog-ci-visibility.yml` esté en la rama predeterminada y que GitHub Actions esté habilitado.
- **No aparece el pipeline en Datadog:** comprueba el rango de tiempo, el filtro de repositorio, que la cuenta esté habilitada y que la ejecución haya finalizado. Espera unos minutos y actualiza.
- **El job `Optional demo failure` falla:** es esperado con `demo_failure=true`. Usa `false` para una ejecución exitosa.
- **Datadog ofrece continuar a Test Setup:** puedes omitir ese paso para esta demostración básica.

## Recursos

- [Datadog: GitHub Actions CI Visibility](https://docs.datadoghq.com/continuous_integration/pipelines/github/)
- [Datadog: Getting Started with CI Visibility](https://docs.datadoghq.com/getting_started/ci_visibility/)
- [GitHub Actions: workflow_dispatch](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch)
