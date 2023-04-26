Home | [Diseño](design)
---

Visor-catastro es un prototipo de aplicación web para gestión de tareas de importación del Catastro Español a OpenStreetMap.

# Situación actual

La importación no es automática, requiere la participación de colaboradores de OSM siguiendo la [guía de importación](https://wiki.openstreetmap.org/wiki/ES:Catastro_espa%C3%B1ol/Importaci%C3%B3n_de_edificios).

[CatAtom2Osm](https://github.com/OSM-es/CatAtomWeb) es la aplicación en línea de comandos necesaria para convertir edificios y direcciones de los servicios ATOM del Catastro a archivos OSM. Para facilitar el uso de esta herramienta apareció su versión [online](https://catastro.openstreetmap.es), [CatAtomAPI](https://github.com/OSM-es/CatAtomAPI) + [CatAtomWeb](https://github.com/OSM-es/CatAtomWeb).

Para que estén disponibles los archivos a importar, un colaborador debe seleccionar una zona e iniciar el proceso de conversión. Este proceso requiere llevar a cabo dos tareas antes de que los archivos estén disponibles: la [revisión del callejero](https://catastro.openstreetmap.es/doc/review) y la [corrección de errores](https://catastro.openstreetmap.es/doc/fixme).

Para que distintos editores de OSM puedan importar los archivos generados de forma coordinada, es necesario crear un proyecto en la instancia del [Gestor de Tareas](https://tareas.openstreetmap.es/explore) de OSM España.

