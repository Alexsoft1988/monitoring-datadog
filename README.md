# Datadog CI Visibility con GitHub Actions

Laboratorio práctico para observar ejecuciones de GitHub Actions desde Datadog CI/CD Optimization.

## ¿Qué incluye?

- Un workflow con jobs de validación y empaquetado.
- Ejecución manual desde GitHub Actions.
- Un fallo opcional e intencional para practicar diagnóstico.
- Instrucciones para configurar Datadog y revisar los resultados.

> **Importante:** subir el workflow al repositorio no conecta automáticamente Datadog. Primero completa el asistente de configuración de CI/CD Optimization en Datadog. En la integración básica por GitHub App no hace falta añadir una API key de Datadog como secreto del repositorio.

## 1. Configurar Datadog

En la interfaz actual de Datadog, sigue este flujo:

1. En el menú izquierdo, abre **Software Delivery**.
2. Entra a **CI/CD Optimization**. Si aparece la pantalla de bienvenida **Bring full visibility into your CI**, pulsa **Get Started**.
3. Abre la pestaña **CI/CD Setup**.
4. En **Select features**, elige **Set up your CI provider**. Para este laboratorio no necesitas configurar **Code Coverage Setup** ni **Code Security Setup**.
5. En **Select your CI provider**, selecciona la tarjeta **GitHub Actions**.
6. Sigue las instrucciones que Datadog muestra a continuación para conectar tu cuenta/repositorio de GitHub y autorizar la integración. Acepta únicamente los permisos solicitados que correspondan a la integración oficial de Datadog.
7. Si el asistente te pide seleccionar repositorios, habilita **aldo2510/monitoring-datadog**.
8. Termina la configuración y vuelve a CI/CD Optimization para consultar los pipelines.

**Importante:** la pantalla de la tarjeta **GitHub Actions** es el paso de selección del proveedor, no una confirmación de que la integración ya quedó conectada. Completa los siguientes pasos del asistente.

Documentación oficial: [GitHub Actions CI Visibility](https://docs.datadoghq.com/continuous_integration/pipelines/github/).

## 2. Ejecutar el workflow

1. Abre el repositorio: https://github.com/aldo2510/monitoring-datadog
2. Entra a la pestaña **Actions**.
3. Selecciona **Datadog CI Visibility Lab**.
4. Pulsa **Run workflow**.
5. Para la primera ejecución, deja `demo_failure` en `false` y ejecuta el workflow.
6. Cuando termine, repite la ejecución con `demo_failure` en `true`. El job opcional `Optional demo failure` fallará intencionalmente.
7. Regresa a Datadog → **Software Delivery → CI/CD Optimization** y busca el pipeline de este repositorio.

Los datos pueden tardar unos minutos en aparecer. Para ver una ejecución en Datadog, el proveedor debe estar configurado y la ejecución debe haberse completado después de habilitar la integración.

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

- **No veo la tarjeta GitHub Actions:** confirma que estás en **Software Delivery → CI/CD Optimization → CI/CD Setup**, no en Code Coverage Setup o Code Security Setup.
- **La tarjeta ya está seleccionada, pero no veo datos:** continúa el asistente hasta terminar la conexión; seleccionar la tarjeta no completa por sí solo la configuración.
- **No aparece el workflow en GitHub:** verifica que el archivo `.github/workflows/datadog-ci-visibility.yml` esté en la rama predeterminada y que GitHub Actions esté habilitado.
- **No aparece el pipeline en Datadog:** confirma que el repositorio quedó habilitado en la integración y ejecuta otra vez el workflow. Espera unos minutos.
- **El job `Optional demo failure` falla:** es el resultado esperado con `demo_failure=true`. Usa `false` para una ejecución exitosa.

## Recursos

- [Datadog: GitHub Actions CI Visibility](https://docs.datadoghq.com/continuous_integration/pipelines/github/)
- [Datadog: Getting Started with CI Visibility](https://docs.datadoghq.com/getting_started/ci_visibility/)
- [GitHub Actions: workflow_dispatch](https://docs.github.com/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch)
