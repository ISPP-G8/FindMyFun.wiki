# Definición de Listo (DoL)
Consideramos que una TAREA está LISTA para pasar al Sprint Backlog una vez que este definida previamente con título y descripción. Además, debe tener un esfuerzo definido asociado y convertirse en una ISSUE con su etiqueta correspondiente para monitorear su progreso más fácilmente.

# Definición de Hecho (DoH)
Consideramos que una TAREA está HECHA cuando corresponde al boceto y pasa las pruebas de aceptación definidas, aunque esta validación en algunos casos puede ser manual y su pull request asociado es revisado por al menos un superior.
Si la es una TAREA ÉPICA, tiene tareas asociadas, por lo tanto está HECHA cuando todas sus tareas lo están. 

# Nomenclatura de Ramas
Todos los nombres de las ramas deben estar primera en mayúscula y el resto en minúsculas con palabras separadas por guión (-). El tipo de funcionalidad se pondrá entre paréntesis. Todas las ramas deben tener un nombre claro que refleje su propósito y cierta jerarquía, comenzando desde el punto más general hasta uno más específico. 

**Por ejemplo: Vista-catalogo-(frontend), Iniciar-sesion-administrador-(backend), Eliminar-producto-catálogo-(bug)**

# Mensajes de Commits
Formato a seguir: <tipo>: <descripción en imperativo>

Por ejemplo: feat: Cambia la rejilla de visualización de las tarjetas de catálogo

## Tipos de commits:
* feat: Una nueva característica
* design: Un código relacionado con el estilo
* refactor: Un código que no soluciona un error ni agrega una característica. (por ejemplo: puede usar esto cuando hay cambios semánticos como cambiar el nombre de una variable/ función)
* fix: Corrección de un error
* test: Agregar una nueva prueba o hacer cambios en una prueba existente
* docs: Agregar documentación