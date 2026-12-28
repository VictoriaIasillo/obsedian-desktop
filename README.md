# Obsedian Desktop

**Proyecto personal · Diseño de producto y desarrollo asistido por IA**

Cuando paso de investigar un tema a planificar un proyecto, tengo que volver a buscar las notas y abrir las herramientas que necesito. Creé **Obsedian Desktop**, una extensión para Obsidian que permite guardar un escritorio para cada actividad y volver a él desde un único menú.

Para definir los requisitos, partí de tres tareas frecuentes. Quería cambiar de actividad, encontrar una nota y reorganizar el espacio sin interrumpir el trabajo. Implementé y probé cada cambio en versiones sucesivas con asistencia de Codex.

![Escritorio de demostración Atlas con Central Park de fondo, accesos, tareas, paneles translúcidos y reproductor sin conectar](capturas/despues.png)

[Decisiones de producto y arquitectura](producto.md) · [Pruebas y resultados técnicos](validacion.md)

## Antes y después

| Obsidian nativo | Con Obsedian Desktop |
| :--- | :--- |
| ![Nota Plan de trabajo, explorador y panel de menciones](capturas/antes.png) | ![Inicio del proyecto Atlas con paneles configurados y dock lateral](capturas/despues.png) |
| La nota abierta ocupa el centro. El explorador y las menciones muestran cómo se relaciona con otros archivos. | El escritorio reúne el plan, los accesos del proyecto y las tareas de la semana. El dock permite cambiar de contexto y abrir la biblioteca. |

Las capturas muestran la aplicación real en un entorno aislado con notas ficticias del proyecto Atlas. Usé un fondo de Nueva York generado con IA. El reproductor de la portada está sin conectar.

## Del problema a las funcionalidades

### 1. Elegir un escritorio y encontrar un recurso

Cada actividad tiene su propia distribución. La biblioteca permite consultar las notas sin salir del escritorio. Dos accesos pueden apuntar al mismo archivo y conservar posiciones distintas.

| Gestión de escritorios | Navegación por la biblioteca |
| :--- | :--- |
| ![Selector de Estudio Atlas, Lectura e Ideas](capturas/escritorios.png) | ![Biblioteca de notas del proyecto de demostración](capturas/archivos.png) |

### 2. Personalizar los paneles y editar el espacio

Los paneles pueden heredar el fondo de cada escritorio o usar uno propio. El editor separa la manipulación de objetos de sus acciones para poder mover un acceso sin abrir la nota asociada.

| Fondo del panel | Orden y gestión de capas |
| :--- | :--- |
| ![Panel lateral con fondo heredado del escritorio](capturas/fondo.png) | ![Gestión de capas y accesos del lateral de trabajo](capturas/capas.png) |

![Edición visual de objetos con controles de posición, escala y giro](capturas/edicion.png)

### 3. Integrar herramientas sin perder el trabajo

La versión 0.10.0 incorpora listas de video locales, copias optimizadas y pausa al cambiar de escritorio. El gestor de versiones permite ensayar actualizaciones y recuperar una configuración respaldada.

**Spotify · Demostración conceptual con datos simulados.** La interfaz del widget está implementada. La captura de laboratorio de la versión 0.8.0 ilustra los formatos horizontal y vertical con una pista ficticia. La reproducción con una cuenta real sigue sin validarse.

![Prueba de diseño del tocadiscos con un proveedor simulado y una pista ficticia](capturas/spotify-laboratorio.png)

## Tecnologías y competencias aplicadas

**Diseño de producto, priorización de funcionalidades y pruebas de software.** El plugin usa **TypeScript** y la API de Obsidian. El gestor local usa **Python**. La edición visual adapta componentes de **Dollhouse**, cuya licencia se conserva en el código del proyecto.

La validación técnica cubre migración, persistencia, recuperación y consumo de recursos. Queda por medir el tiempo necesario para retomar una tarea con usuarios. La eliminación local de fondos de imágenes sigue en evaluación.

Este repositorio presenta el caso de producto y sus pruebas. El instalador y los archivos de uso personal se mantienen separados.

[Perfil de Victoria](https://github.com/VictoriaIasillo) · [Proyectos académicos](https://github.com/VictoriaIasillo/proyectos-utdt)
