# Home

URL: /
Menú: No. Enlace en el logo/brand de la barra de navegación.

Página de aterrizaje para usuarios no registrados. Redirigir a usuarios registrados hacia tutorial (si no lo ha hecho) o mapa.

# Ayuda

URL: /learn
Menú: Aprende

Adaptación del contenido de la [guía de importación](https://openstreetmap.es/catastro) en formato tutorial interactivo con enlaces a los vídeos y pidiendo que el usuario complete algunas acciones (registro con cuenta de importación) y preguntas. Desarrollado parcialmente ([#9](https://github.com/OSM-es/visor-catastro/issues/9))

# Mapa

URL: /explore
Menú: Explora
Prototipo (ya probado para toda España): https://visor-catastro.cartobase.es/

## Barra de navegación

Implementada ([#6](https://github.com/OSM-es/visor-catastro/issues/6)). Incluiría 

* logo (https://cat.cartobase.es/img/logo.c0537e58.svg), 
* título: visor-catastro
* menús:
  * centro: Aprender Explora
  * Derecha Iniciar sesión/ajustes de usuario

## Búsqueda

Cuadro de texto para buscar proyectos/localidades. TODO: Podría estar en el panel de información o en el menú superior.

## Mapa

Se extiende al 100% de la anchura  y altura de la ventana (menos la barra de navegación y panel lateral). Actualmente visualiza provincias, municipios y las tareas según zoom. 

Colores de tarea según estado. Implementado ([#7](https://github.com/OSM-es/visor-catastro/issues/7))

En los niveles más bajos, donde las tareas son demasiado pequeñas para representarlas, había dos opciones.

a) Se descartó usar un complemento para agregar nubes de puntos como [supercluster](https://blog.mapbox.com/clustering-millions-of-points-on-a-map-with-supercluster-272046ec5c97) con el número de tareas (similar al explorador de proyectos del tasking manager). 

b) Se ha usado la geometría de provincias y municipios. Falta ponerle estadísticas (número de tareas o porcentaje completado).

Desarrollo ([#10](https://github.com/OSM-es/visor-catastro/issues/10))

TODO: Al hacer clic en un proyecto, se muestran las tareas sólo de ese proyecto.
TODO: Al poner el ratón sobre un proyecto, se muestran en el panel de información sus estadísticas

Al hacer clic en una tarea se muestran sus edificios y en el panel de información sus datos. 

## Panel de información

Ocupa un porcentaje de la pantalla a la derecha. Se recoloca debajo en dispositivos pequeños.

Antes de registrarse mostraría información de bienvenida. Al seleccionar un proyecto sus estadísticas. Al seleccionar una tarea sus datos.

# Información de Proyecto

Ruta para visualizar un proyecto concreto: /explore/<proyecto>

Debería permitir acceder tanto por código como por nombre del área administrativa. Por ejemplo /38900 == /Santa Cruz de Tenerife

La misma interfaz que /explore. En el panel de información si es municipio sus tareas, si es provincia ¿lista de municipios?.

Enlace al proyecto si existe en el tasking_manager.

# Información de la tarea

Ruta para visualizar una tarea concreta: /explore/task/<id>

Interfaz similar a explore. En el panel de información los datos de la tarea, en el mapa una previsualización de los edificios.

Si la tarea pertenece a un proyecto actual en el Tasking Mánager, se mostrará enlace para hacer la edición en el mismo en lugar de aquí.

Entre los datos de la tarea estarán los fixmes. Los edificios con fixme se muestran con un marcador y su información con un popup y en el panel de tareas.

En la primera importación los fixme serán problemas detectados durante la fase de conversión que el usuario debe revisar. 

Si la tarea es una reimportación debido a una actualización de Catastro, los fixme indicarán los cambios a realizar (modificaciones de etiquetas, geometrías, eliminar el edificio, añadirlo).

TODO: Sería útil que una casilla de verificación para que el usuario pueda llevar la cuenta de los fixme revisados.

TODO: Los fixme se incluyen como etiquetas en los archivos OSM. No se pueden importar, por lo que hay que eliminarlas antes de descargar el archivo.

Según el estado de la tarea y el usuario, se muestra la acción correspondiente. Si el usuario no ha iniciado sesión y tiene acceso de edición (completar tutorial), tendrá que hacerlo al hacer clic en la acción.

Antes de poder importar direcciones, es necesario revisar sus calles.

* READY, INVALIDATE, NEED_UPDATE: Se puede bloquear para mapear. Si los estados de direcciones son READY en ambos caso, se puede dedicir importar sólo direcciones o sólo edificios.
* Bloqueada para mapear: Abrir el archivo usando el control remoto de JOSM, opción para descargar el archivo. Los usuarios no autenticados no podrán acceder al archivo. Al terminar se marca como MAPPED o se cancela el bloqueo si no está completa.
* MAPPED: Se puede bloquear para validar.
* Bloqueada para validar: Al hacer click se descarga la zona de la tarea en JOSM (alternativamente el archivo). Se muestran botones para validar/invalidar. Con el primero se pasa al estado VALIDATED, con el segundo a INVALIDATED.

Pestañas para ver fotos de fachada, historial de cambios.

# Revisión de calles

Ruta para revisar las direcciones de una tarea concreta: /explore/<mun_code>/street/<cat_name>

La interfaz /explore con un listado de calles encima. En el panel de información las fotos de fachada, en el mapa los viales y portales de forma similar a la implementada en cat.cartobase.es.

* Lista de calles:
 + Columna nombre de la calle en Catastro
 + Columna nombre de la calle propuesto por CatAtom2Osm
 + Origen: OSM / Catastro
 + Conversión del nombre de la calle (editable).
 + Botones para validar, deshacer o eliminar (no importar).
* Mapa:
 +Muestra la calle seleccionada en la lista de calles.
 +Muestra los portales con enlace a la foto de fachada.
* Botón para navegar por las calles, regresar a la tarea seleccionada, ordenar, filtrar.

El usuario que accede a una calle bloquea su edición.
Se puede editar con el usuario OSM, no hace falta el de importación.

# Autorización

Implementado ([#5](https://github.com/OSM-es/visor-catastro/issues/5)).

El flujo de autorización es complejo. Estas son unas notas para recordarlo.

Se inicia cuando el usuario hace clic en el botón Iniciar sesión. Se abre una ventana nueva con la url api/login.

La entrada api/authorize hace una redirección a openstreetmap.org/oauth2/authorize pasando el identificador de la aplicación OSM_CLIENT_ID.

Si no ha iniciado sesión se redirige a openstreetmap.org/login para hacerlo.

De vuelta en oauth2/authorize se pide al usuario autorización para la aplicación. Cuando se concede, se redirige a api/authorize y se pasa un código por parámetro. El código, si el secreto OSM_CLIENT_SECRET es correcto, permite obtener un token de autorización.

Con el token se hace una llamada a la api de OSM para obtener user/details.json. Al token se le añade una fecha de expiración, se firma (JWT) con la clave secreta de Flask y se añade a los datos del usuario. Los datos del usuario se guardan en la sesión, que es una cookie firmada por Flask. Finalmente, se redirige a /auth.

En /auth, se cierra la ventana de login y se comunica a la ventana que la abrió (opener) que finalizó la operación enviando un evento a la página original para recargar los datos del usuario.

El método manejador, al detectar el detalle '/auth', ejecuta invalidate para que sveltekit vuelva a recargar los datos del usuario.

Para todas las rutas, lo primero que se ejecuta es la función handle de hooks.server.js. Esta función recibe en el parámetro event los datos de la petición y en el parámetro resolve una función para obtener la respuesta. Descodifica los datos del usuario desde la cookie de sesión y los pone en la respuesta en locals.

Lo siguiente que se ejecuta en la ruta es el código del lado servidor. Por ejemplo, para la cabecera, +layout.server.js. La función load coge los datos del usuario de locals y los pasa al cliente en la propiedad data.

Al hacer click en cerrar sesión, se hace una llamada a /api/logout para quitar los datos del usuario de la sesión

Si hace falta acceso autenticado desde el lado cliente, hay una puerta trasera, /papi se usa para quitar los bloqueos de calle al salir de la página de Revisión de calles
