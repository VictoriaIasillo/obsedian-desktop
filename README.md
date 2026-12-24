# Obsedian Desktop

**Proyecto personal · Producto y desarrollo asistido por Codex · Plugin para Obsidian de escritorio**

Al pasar de estudiar a planificar un proyecto, cambian las notas, los accesos y los paneles que necesito. Obsedian Desktop permite preparar un escritorio para cada actividad y volver a él sin reorganizar los archivos.

## Un cambio de contexto, paso a paso

1. Al abrir Obsidian, las notas que ya estaban abiertas conservan su lugar. Cuando se cierra la última vista, aparece el escritorio de inicio.
2. Desde ahí se puede elegir un escritorio, colocar accesos y widgets, y combinar paneles propios con vistas nativas.
3. Al cambiar de actividad, se recupera otra disposición. Dos diseños pueden apuntar al mismo archivo sin duplicarlo. El contenido audiovisual del escritorio inactivo queda en pausa.

## Mi aporte y el papel de Codex

Desarrollo Obsedian Desktop como proyecto personal con asistencia de Codex en la implementación. El trabajo incluye la evolución de la experiencia de uso, la integración con Obsidian y la validación de versiones. Para la edición visual adapté componentes de **Dollhouse**. El proyecto conserva su licencia con el código adaptado.

## Decisiones de producto

| Necesidad | Decisión implementada | Cómo comprobarla |
| :--- | :--- | :--- |
| Retomar una actividad | Separar la distribución de objetos de los archivos a los que apuntan. | Reordenar una copia y comprobar que la original mantiene su disposición. |
| Personalizar sin interrumpir el trabajo | Separar edición y uso. Los objetos no ejecutan sus acciones mientras se editan. | Mover un acceso sin abrir la nota vinculada. |
| Usar medios locales sin alterar el original | Generar miniaturas y versiones optimizadas por separado. | Comparar el original con el importado y verificar la resolución de la copia. |
| Poder volver atrás | Conservar respaldos y comprobar las versiones con un gestor local. | Simular una actualización fallida en un entorno de prueba y recuperar el estado anterior. |

## Evidencia y límites

El registro de la versión **0.10.0** documenta **91 pruebas de Node y 8 de despliegue aprobadas**. También registra una corrección en la consulta del tamaño de la caché y una nueva prueba del recorrido. Los controles de recuperación del gestor se documentaron por separado.

La validación cubre comportamiento y consumo de recursos en un entorno de escritorio. Queda por medir cuánto cambia el tiempo que lleva retomar una tarea y cómo usan los escritorios otras personas.

[Decisiones, arquitectura y evolución](producto.md) · [Pruebas, resultados y recorrido de demostración](validacion.md)

Este repositorio presenta el caso de producto. La distribución instalable se mantiene separada.

[Perfil de Victoria](https://github.com/VictoriaIasillo) · [Proyectos académicos](https://github.com/VictoriaIasillo/proyectos-utdt)
