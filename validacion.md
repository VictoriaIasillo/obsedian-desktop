# Qué se comprobó en Obsedian Desktop

**Versión 0.10.0 · Obsidian 1.15.1 · Ubuntu X11 · 1366 × 741**

El manifiesto requiere Obsidian de escritorio 1.15.0 o posterior. Estos resultados provienen del informe de validación de la versión 0.10.0 y de las pruebas posteriores del gestor.

## Recorrido funcional documentado

| Prueba | Resultado observado |
| :--- | :--- |
| Importar un clip sintético de 4 segundos | Se conservó la copia original de 960 × 540 a 30 fps. Se verificó un derivado H.264 de 640 × 360 a 24 fps con AAC. |
| Duplicar una lista y cambiar el orden en una sola | Las listas compartieron recursos y conservaron su orden independiente tras reiniciar. |
| Cambiar de escritorio durante la reproducción | El video se pausó y se pudo reanudar al volver. |
| Consultar espacio de caché | Se corrigió un bloqueo, se repitió el recorrido y se probaron cancelación y reintento. |
| Migración y despliegue | Pasaron 91 pruebas de Node y 8 de despliegue. Incluyeron migración, listas, recursos compartidos y cola de procesamiento. |
| Gestor local, prueba posterior | Tras interrumpir una actualización en un entorno temporal se recuperaron los archivos anteriores. También se ensayó el regreso a la versión 0.9.1. |

## Consumo del conjunto de procesos

| Escenario | Duración | CPU media en núcleos | Memoria media |
| :--- | ---: | ---: | ---: |
| Referencia 0.9.1 | 61,81 s | 0,353 | 463,3 MiB |
| 0.10.0 activa, primer arranque de prueba | 61,84 s | 0,358 | 493,1 MiB |
| 0.10.0 activa, listas guardadas | 61,80 s | 0,367 | 433,4 MiB |
| 0.10.0 inactiva | 61,66 s | 0,00038 | 463,9 MiB |

Las dos mediciones activas son anteriores al último arreglo de caché. La medición en pausa corresponde a la compilación entregada. Se dejó fuera la conversión de video. Los períodos son breves, en un único entorno, y la memoria varía entre arranques. La presencia de la pista AAC se comprobó técnicamente, sin evaluación auditiva.

## Cómo repetir la demostración con datos ficticios

Con el plugin instalado en un entorno vacío, crear dos escritorios de prueba y agregar un acceso a una nota ficticia. Duplicar la disposición, mover el acceso de la copia y abrirlo en ambas vistas. Importar un clip sintético breve, duplicar la lista y alterar el orden de una sola. Cambiar de escritorio, volver y reiniciar la aplicación. Comprobar que los enlaces apuntan a la misma nota y que se mantuvieron las posiciones y las listas independientes.

[Volver a Obsedian Desktop](README.md) · [Ver las decisiones de producto](producto.md)
