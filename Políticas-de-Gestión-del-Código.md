# Políticas de Gestión del Código

## Definición de Listo (DoL)
Consideramos que una TAREA está LISTA para pasar al Sprint Backlog una vez que este definida previamente con título y descripción. Además, debe tener un esfuerzo definido asociado y convertirse en una ISSUE con su etiqueta correspondiente para monitorear su progreso más fácilmente.

## Definición de Hecho (DoH)
Consideramos que una TAREA está HECHA cuando corresponde al boceto y pasa las pruebas de aceptación definidas, aunque esta validación en algunos casos puede ser manual y su pull request asociado es revisado por, al menos, tres desarrolladores.
Si la User Story tenía tareas asociadas (por ejemplo: elementos de trabajo), está HECHA cuando todas sus tareas lo están. La User Story debe mantenerse en la Revisión del Sprint mientras se implementan sus tareas y solo se mueve a la columna HECHO en el Product Backlog cuando todas sus tareas ya están en esta última columna.

## Nomenclatura de Ramas
Todos los nombres de las ramas deben estar en minúsculas con palabras separadas por guión bajo (_). En caso de que se especifique un tipo de rama, debe preceder al resto del nombre de la rama y seguirse de una barra diagonal (/). Todas las ramas deben tener un nombre claro que refleje su propósito y cierta jerarquía, comenzando desde el punto más general hasta uno más específico. 

**Por ejemplo: feat/page_listings_catalog, feat/page_listings_details, feat/scrapping, bug/logo_alignment, etc.**

Esto resulta de una simplificación de las Mejores Prácticas presentadas en los siguientes sitios web relacionados con este tema:
[Convención de nomenclatura de rama de Git: 7 mejores prácticas a seguir](https://hackernoon.com/git-branch-naming-convention-7-best-practices-to-follow-1c2l33g2)
[Convención de nomenclatura de ramas de Git: mejores prácticas](https://codingsight.com/git-branching-naming-convention-best-practices/)

## Mensajes de Commits
Formato a seguir: <tipo>: <descripción en imperativo>

Por ejemplo: feat: Cambia la rejilla de visualización de las tarjetas de catálogo

Tipos de commits:
* feat: Una nueva característica
* design: Un código relacionado con el estilo
* refactor: Un código que no soluciona un error ni agrega una característica. (por ejemplo: puede usar esto cuando hay cambios semánticos como cambiar el nombre de una variable/ función)
* fix: Corrección de un error
* test: Agregar una nueva prueba o hacer cambios en una prueba existente
* docs: Agregar documentación