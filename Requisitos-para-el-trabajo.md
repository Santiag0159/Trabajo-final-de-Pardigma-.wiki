# Ejercicio Único

**Modifica** la implementación de **la lista de tareas** que realizaste a lo largo de todo el curso y realiza las modificaciones necesarias **para que se implementen todos los paradigmas revisados en los casos donde mejor se aplican.** Además, deben cumplirse con las buenas prácticas de cada paradigma.

Los requerimientos adicionales que están marcados con una estrella (⭐) serán tomados en cuenta para elevar la calificación final.

1) Cada Tarea debe tener un ID único numérico o basado en UUID.
2) Las tareas deben poder eliminarse. En este caso, podemos optar por una de las dos metodologías comunes:
    - **Eliminación Física (*hard delete*),** donde el registro desaparece de la estructura.
    - **Eliminación Lógica (*soft delete*),** donde el registro se marca como eliminado pero no se quita de la estructura.
3) **⭐️** Las tareas deben persistirse en un archivo (por ejemplo: *tareas.json*). Este archivo debe leerse o escribirse cuando sea necesario.
4)  # ## ### Agrega la funcionalidad de ordenar las tareas por uno de los siguientes atributos:
    - Título,
    - Fecha de Vencimiento,
    - Fecha de Creación,
    - Dificultad
5) ⭐ Agrega un conjunto de métodos para obtener estadísticas:
    - Total de Tareas,
    - Porcentaje/Cantidad de tareas en cada estado.
    - Porcentaje/Cantidad de tareas según cada dificultad.
6) ⭐ Agrega un conjunto de métodos o funciones para inferencias o consultas:
    - Listado de todas las tareas de prioridad alta.
    - Listado de tareas relacionadas a una tarea.
    - Listado de todas las tareas vencidas.
7) Todos los bonus originales mencionados en @Aplicando lo Aprendido 1 deben ser implementados como funcionalidades estándar.