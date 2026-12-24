# Diseñar para cambiar de actividad

La unidad de organización es el escritorio. Un mismo recurso puede servir para estudiar y para planificar, con una ubicación y un tamaño distintos en cada espacio.

## Qué se priorizó en cada etapa

| Etapa | Problema | Solución implementada |
| :--- | :--- | :--- |
| Inicio y edición | Un acceso puede quedar tapado o activarse al moverlo. | Selección y gestión de capas, bloqueo, edición y recuperación desde la biblioteca. |
| Paneles | Cada actividad requiere herramientas distintas. | Paneles configurables junto a vistas nativas y diseños reutilizables. |
| 0.9.0 y 0.9.1 | Las escenas de fondo comparten pantalla con otras tareas. | Reproducción compartida y resolución adaptada al tamaño visible. |
| 0.10.0 | Reutilizar videos en distintas listas sin perder el original. | Listas independientes, referencias comunes, procesamiento local y pausa según visibilidad. |
| Gestor local | Una actualización puede alterar la configuración existente. | Separación de perfiles, verificación de versiones, respaldo y recuperación. |

## Cómo se implementa

- **Interfaz.** El plugin usa TypeScript, la API de Obsidian y esbuild. Inicio, biblioteca, paneles y widgets tienen responsabilidades separadas. El editor de objetos y capas reutiliza componentes de Dollhouse.
- **Estado.** Los diseños guardan la configuración de los objetos y referencias a recursos. Las copias tienen identificadores propios para que editar una disposición no cambie la otra.
- **Procesamiento.** Una cola genera derivados locales con FFmpeg cuando está disponible. El reproductor distingue la vista activa de las pausadas. Conservar la fuente facilita rehacer los derivados, a cambio de ocupar espacio en disco.
- **Despliegue.** El gestor local en Python comprueba paquetes y respaldos. El ciclo de actualización se puede ensayar fuera del entorno de uso.

## Qué sigue abierto

**En evaluación, sin implementar.** La eliminación local de fondos de imágenes requiere resolver la instalación del modelo, medir el consumo y comprobar la calidad de los bordes. El diseño descarta enviar imágenes a un servicio externo. La alternativa local aún no tiene fecha comprometida.

**Validación de producto pendiente.** Una prueba futura podría pedir a cada participante que alterne entre dos tareas y recupere un recurso. Comparar tiempo, pasos y errores con su flujo habitual permitiría evaluar la utilidad del escritorio. Es una propuesta de medición.

[Volver a Obsedian Desktop](README.md) · [Ver la validación](validacion.md)
