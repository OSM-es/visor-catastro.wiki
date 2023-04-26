# Introducción

Visor-catastro es un prototipo de aplicación web para gestión de tareas de importación del Catastro Español a OpenStreetMap.

## Situación actual

La importación no es automática, requiere la participación de colaboradores de OSM siguiendo la [guía de importación](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios).

[CatAtom2Osm](https://github.com/OSM-es/CatAtomWeb) es la aplicación en línea de comandos necesaria para convertir edificios y direcciones de los servicios ATOM del Catastro a archivos OSM. Para facilitar el uso de esta herramienta apareció su versión [online](https://catastro.openstreetmap.es), [CatAtomAPI](https://github.com/OSM-es/CatAtomAPI) + [CatAtomWeb](https://github.com/OSM-es/CatAtomWeb).

Para que estén disponibles los archivos a importar, un colaborador debe seleccionar una zona e iniciar el proceso de conversión. Este proceso requiere llevar a cabo dos tareas antes de que los archivos estén disponibles: la [revisión del callejero](https://catastro.openstreetmap.es/doc/review) y la [corrección de errores](https://catastro.openstreetmap.es/doc/fixme).

Para que distintos editores de OSM puedan importar los archivos generados de forma coordinada, es necesario crear un proyecto en la instancia del [Gestor de Tareas](https://tareas.openstreetmap.es/explore) de OSM España.

## Futuro

La nueva aplicación web pretende simplificar aun más el proceso de importación realizando la conversión de los archivos de forma automática en un servidor. Ya no sería necesario preparar un proyecto de importación, existiría un macroproyecto que incluiría todos los municipios disponibles para su importación.

La importación de los archivos se gestionaría en esta aplicación web, para nuevos proyectos ya no sería necesario el gestor de tareas que quedaría libre para otros fines. 

Los usuarios gestores de proyectos en el actual gestor de tareas (tasking manager), podrán decidir si migrar a la nueva herramienta (se facilitarán los medios para ello) o continuar como ahora hasta finalizar el proyecto.

Para que esto sea posible, hace falta modificar un poco el flujo de trabajo anterior.

### Revisión del callejero
Sigue siendo necesaria, pero cambia el momento en que se hace y el alcance. Hasta ahora hacía falta revisar el municipio entero antes de realizar la conversión. Como algunos municipios son muy grandes se abrió la posibilidad de hacerlo por distritos o barrios si están definidos en OSM. Ahora la revisión se haría en el momento de seleccionar un archivo para importar como condición previa para poder descargarlo. Se utilizaría una interfaz similar a la de CatAtomWeb, pero sólo sería necesario revisar los nombres de las pocas calles incluidas en ese archivo. La corrección realizada por un usuario para una calle se almacenará de forma que reducirá el trabajo para el resto de edificios de la misma. Si se opta por importar edificios sin direcciones, este paso no será necesario.

### Corrección de errores
Durante la conversión, cuando el programa encuentra algo extraño como un edificio con un área demasiado pequeña o demasiado grande se insertan anotaciones (etiquetas fixme) para que un editor revise si se corresponden a errores, los corrija si es necesario y quite la etiqueta fixme. Se deben quitar por que no es conveniente introducir estas etiquetas de forma masiva en una importación. Se deben corregir antes de publicar para que no se suban inadvertidamente y para simplificar el trabajo de los colaboradores en la importación.

Con el nuevo flujo de trabajo, esta corrección se traslada. En vez de hacerla antes de publicar para todos los archivos del municipio, se realizaría como un paso más dentro de la revisión y combinación realizada por los editores al hacer la importación del archivo. Habría que cambiar el método actual para no incluir etiquetas fixme dentro de los archivos, sino como notas externas que presentaría la aplicación.