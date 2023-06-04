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
Prototipo (hacer zoom sobre Madrid): https://visor-catastro.cartobase.es/

## Barra de navegación

Implementada ([#6](https://github.com/OSM-es/visor-catastro/issues/6)). Incluiría 

* logo (https://cat.cartobase.es/img/logo.c0537e58.svg), 
* título: visor-catastro
* menús: Iniciar sesión/perfil de usuario, ayuda

## Búsqueda

Cuadro de texto para buscar proyectos/localidades. TODO: Podría estar en el panel de información.

## Mapa

Se extiende al 100% de la anchura  y altura de la ventana (menos la barra de navegación). Actualmente visualiza las tareas haciendo zoom a niveles altos. 

Herramientas: Implementadas dos, aumentar zoom (+) y disminuir zoom (-).

TODO: Añadir colores según estado de la tarea. Desarrollo ([#7](https://github.com/OSM-es/visor-catastro/issues/7))

TODO: En los niveles más bajos, donde las tareas son demasiado pequeñas para representarlas, hay dos opciones.

a) Se puede usar un complemento para agregar nubes de puntos como [supercluster](https://blog.mapbox.com/clustering-millions-of-points-on-a-map-with-supercluster-272046ec5c97) con el número de tareas (similar al explorador de proyectos del tasking manager). 

b) Se pueden usar los proyectos con un número representativo (número de tareas o porcentaje completado). Según se amplia zoom se va pasando de visualizar proyectos por comunidades autónomas, a provincias, municipios, distritos o barrios.

Desarrollo ([#10](https://github.com/OSM-es/visor-catastro/issues/10))

TODO: Al hacer clic en un proyecto, se muestran las tareas sólo de ese proyecto y  en el panel de información sus estadísticas.

TODO: Al hacer clic en una tarea previsualizar sus edificios y en el panel de información sus datos. 

## Panel de información

Ocuparía un porcentaje de la pantalla. TODO: en el lado izquierdo ¿o derecho?, ¿superpuesto al mapa o en columna aparte? Debería poder minimizarse.

Antes de registrarse mostraría información de bienvenida. Al seleccionar un proyecto sus estadísticas. Al seleccionar una tarea sus datos.

# Información de Proyecto

Ruta para visualizar un proyecto concreto: /<proyecto>

Debería permitir acceder tanto por código como por nombre del área administrativa. Por ejemplo /38900 == /Santa Cruz de Tenerife

La misma interfaz que Index. En el panel de información estadísticas y subproyectos que cuelgan de el. En el mapa, los subproyectos o, si no tiene, las tareas.

Enlace al proyecto si existe en el tasking_manager.

# Información de la tarea

Ruta para visualizar una tarea concreta: /<proyecto/<localid>

La misma interfaz que Index. En el panel de información los datos de la tarea, en el mapa una previsualización de los edificios.

Si la tarea pertenece a un proyecto actual en el Tasking Mánager, se mostrará enlace para hacer la edición en el mismo en lugar de aquí.

Entre los datos de la tarea estarán los fixmes. Los edificios con fixme se mostrarán con un color diferenciado y su información se mostrará con un popup.

En la primera importación los fixme serán problemas detectados durante la fase de conversión que el usuario debe revisar. 

Si la tarea es una reimportación debido a una actualización de Catastro,  los fixme indicarán los cambios a realizar (modificaciones de etiquetas, geometrías, eliminar el edificio, añadirlo).

Sería útil que una casilla de verificación para que el usuario pueda llevar la cuenta de los fixme revisados.

TODO: Actualmente los fixme se incluyen como etiquetas en los archivos OSM. No se pueden importar, por lo que habría que eliminarlas antes de descargar el archivo o, registrarlos en un archivo aparte y combinarlos al visualizar.

Según el estado de la tarea y el usuario, se muestra la acción correspondiente. Si el usuario no ha iniciado sesión, tendrá que hacerlo al hacer clic en la acción.
* _READY_FOR_ADDRESSES_ revisar direcciones, opción para mapear sólo edificios.
* _LOCKED_FOR_ADDRESSES_ mapear para el usuario que la bloquea, ninguna para el resto, opción para mapear sólo direcciones.
* _READY_FOR_MAPPING_ mapear, opción para mapear sólo direcciones.
* _LOCKED_FOR_MAPPING_ marcar como finalizada para el usuario que la bloquea, ninguna para el resto.
* _MAPPED_ validar para todos los usuarios excepto el que la mapeó.
* _LOCKED_FOR_VALIDATION_ marcar como validada o invalidada para el usuario que la bloquea, ninguna para el resto.
* _VALIDATED_ abrir en OSM.
* _INVALIDATED_ remapear.
* _LOCKED_BY_SYSTEM_ ninguna.
* _NEED_UPDATE_ remapear.

Cada acción consiste en:

* Revisar direcciones: interfaz específica. La tarea pasa a LOCKED_FOR_ADDRESSES.
* Mapear: Abrir el archivo usando el control remoto de JOSM, opción para descargar el archivo. Los usuarios no autenticados no podrán acceder al archivo. La tarea pasa a LOCKED_FOR_MAPPING.
* Marcar como finalizada: La tarea pasa a MAPPED.
* Validar: Al hacer click se descarga la zona de la tarea en JOSM (no el archivo). Se muestran botones para validar/invalidar. Con el primero se pasa al estado VALIDATED, con el segundo a IN VALIDATED.
* Remapear: Al hacer click se descarga la zona de la tarea en JOSM (no el archivo).

# Revisión de calles

Ruta para revisar las direcciones de una tarea concreta: /<proyecto/<localid>/addresses

La misma interfaz que Index. En el panel de información la lista de calles, en el mapa los viales y portales de forma similar a la implementada en cat.cartobase.es, pero mostrando sólo las calles de esta tarea.

* Lista de calles:
 + Columna nombre de la calle en Catastro
 + Origen: OSM / Catastro
 + Conversión del nombre de la calle (editable).
 + Botones para validar, deshacer o eliminar.
* Mapa:
 +Muestra la calle seleccionada en la lista de calles.
* Botón para enviar cuando estén todas validadas.

TODO: Pensar como manejar conflictos por dos usuarios revisando la misma calle.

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

Ver en base de datos la nota sobre pedir cuenta de importación.
