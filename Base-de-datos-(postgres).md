# Tarea

Ver [backend/models/task.py](https://github.com/OSM-es/visor-catastro/blob/main/backend/models/task.py)

# Calle

Hay que comprobar la traducción de nombres de calle en Catastro a OSM. El programa registra los nombres de calle de cada municipio a partir de la salida de la conversión por CatAtom2OSM. Antes de poder importar una tarea hay que comprobar los nombres de las calles de las direcciones que aparezcan en ella. Al descargar el archivo, se sustituyen los que sea necesario.

# Usuario

Los usuarios se identifican usando su cuenta de OSM. El acceso es mediante OAuth y no se almacenan contraseñas.

Convendría que el usuario añada su correo electrónico para notificaciones. TODO: para casos urgentes que no exista correo, estudiar si se puede usar la api OSM para mandar mensajes.

Podría haber distintos roles de usuario:
- Sólo lectura: para banear a usuarios que incumplan las normas de importación.
- Aprendiz: No ha hecho el tutorial, no puede editar (quizá las calles si). En el tutorial se pregunta por las cuentas principal y de importación para vincularlas.
- Editor: Ha hecho el tutorial, puede editar.
- Validador: Cuando lleve un número determinado de ediciones o lo asigne un administrador
- Administrador: Puede entrar en las páginas de administración. Cuando lo asigne otro administrador.

Los usuarios tendrían un nivel de edición que comienza en principiante y se va incrementando según se hacen ediciones. TODO: Determinar si se limitan las tareas complicadas a los usuarios principiantes o sólo se hacen recomendaciones.

El requisito de usar una cuenta secundaria dedicada para la importación está controlado por el tutorial de ayuda. El nombre de usuario debe contener las palabras 'import' o 'catastro'. Si no, se solicita vincular con un segundo inicio de sesión.

# Proyecto

En el visor no es necesario definir proyectos, como en el gestor de tareas, pero los usuarios querrán poder visualizar y acceder a estadísticas para zonas delimitadas. Estas zonas serían como mínimo los municipios, ya que es la unidad en que vienen y se convierten los datos ATOM y ya está indicado en los datos de las tareas.

TODO: Otras divisiones posibles serían las registradas en límites administrativos en OSM: comunidades autónomas, provincias, distritos, barrios. Sería conveniente añadirlos de forma automática.

Existirán atributos para las estadísticas (número de tareas total, completadas, validadas…)
Cada proyecto tendrá un nivel de dificultad que tendrá que ser calculado por el programa a partir del número de tareas (los proyectos se generan automáticamente, no por el usuario). TODO ¿los administradores podrán modificar esta asignación automática de dificultad?

TODO: Habrá que identificar los proyectos que tengan un equivalente activo en el tasking manager. Habrá que redirigir al tasking manager los intentos de importación para estos proyectos. En ese caso las estadísticas saldrán del TM. Nota: el TM tiene una API accesible desde fuera.
Cada proyecto cuelga de uno superior: barrio de distrito, distrito de barrio, municipio de provincia, etc.
