# Tarea

Es la unidad mínima de trabajo de la importación. Está representada por la geometría de un área delimitadora. Tiene asociado un archivo conteniendo las direcciones y edificios a importar.

Se corresponde con una parcela catastral pero no existe una relación uno a uno. El programa de conversión, para intentar mantener una dificultad uniforme, agrupa en una tarea algunas parcelas adyacentes pequeñas, mientras que intenta dividir las parcelas más grandes. La limitación es que los edificios con paredes colindantes se mantienen en la misma tarea.

Estos son sus principales atributos.
* *muncode* es el código de Catastro del municipio. Coincide en ocasiones con el código postal o código INE, pero no siempre.
* *localId* es un identificador único asignado por el programa conversor a partir de la referencia catastral de la parcela. No es inmutable por que las parcelas pueden segregarse o agregarse.
* *type* Urbana / Rústica
* *parts* número de partes de edificio (secciones diferenciadas por número de alturas). Es un indicador de la dificultad de la tarea y se puede traducir de forma automática en una escala de dificultad fácil/media/alta.
* *task_status*:
  + _READY_FOR_ADDRESSES_ disponible para revisar los nombres de las calles
  + _LOCKED_FOR_ADDRESSES_ un usuario está revisando los nombres de las calles
  + _READY_FOR_MAPPING_ el archivo está listo para importar
  + _LOCKED_FOR_MAPPING_ un usuario ha descargado el archivo
  + _MAPPED_ el usuario terminó de importar
  + _LOCKED_FOR_VALIDATION_ un usuario está validando la tarea
  + _VALIDATED_ un usuario ha dado la tarea por buena
  + _INVALIDATED_ un usuario da una validación negativa, hace falta mapeo adicional.
  + _BLOCKED_BY_SYSTEM_ bloqueado para actualización.
  + _NEED_UPDATE_ Se ha producido una actualización de Catastro, hay cambios que es necesario mapear.

Los bloqueos impuestos por los usuarios tendrán un tiempo de caducidad.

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

TODO: Existe el requisito de usar una cuenta secundaria dedicada para la importación. Hay que decidir si se indica con una nota al descargar el archivo o si se fuerza a usar para acceder a la web. En ese caso, el nombre de usuario debería contener las palabras 'import' o 'catastro'. Si no contiene esas palabras después del primer inicio de sesión se forzaría un segundo inicio de sesión.

# Proyecto

En el visor no es necesario definir proyectos, como en el gestor de tareas, pero los usuarios querrán poder visualizar y acceder a estadísticas para zonas delimitadas. Estas zonas serían como mínimo los municipios, ya que es la unidad en que vienen y se convierten los datos ATOM y ya está indicado en los datos de las tareas.

TODO: Otras divisiones posibles serían las registradas en límites administrativos en OSM: comunidades autónomas, provincias, distritos, barrios. Sería conveniente añadirlos de forma automática.

Existirán atributos para las estadísticas (número de tareas total, completadas, validadas…)
Cada proyecto tendrá un nivel de dificultad que tendrá que ser calculado por el programa a partir del número de tareas (los proyectos se generan automáticamente, no por el usuario). TODO ¿los administradores podrán modificar esta asignación automática de dificultad?

TODO: Habrá que identificar los proyectos que tengan un equivalente activo en el tasking manager. Habrá que redirigir al tasking manager los intentos de importación para estos proyectos. En ese caso las estadísticas saldrán del TM. Nota: el TM tiene una API accesible desde fuera.
Cada proyecto cuelga de uno superior: barrio de distrito, distrito de barrio, municipio de provincia, etc.
