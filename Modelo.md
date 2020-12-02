```
$ rails g scaffold Institucion institucion
$ rails g scaffold Departamento departamento institucion_id:integer:index
$ rails g scaffold Investigador investigador:string:index orcid email departamento_id:integer:index
$ rails g scaffold Idioma idioma:string:index
$ rails g scaffold Revista revista:string:index idioma_id:integer:index
$ rails g scaffold Registro doi:string:index institucion_id:integer:index
$ rails g scaffold Publicacion unique_id:string:index origen:string:index title:string:index author doi year volume pages month publisher abstract link author_email issn eissn address affiliation article_number keywords keywords_plus research_areas web_of_science_categories da d_journal d_author d_doi registro_id:integer:index revista_id:integer:index equipo_id:integer:index investigador_id:integer:index
$ rails g scaffold Equipo equipo:string:index sha1:string:index administrador_id:integer:index
$ rails g scaffold Integrante investigador_id:integer:index equipo_id:integer:index
$ rails g scaffold Carpeta carpeta:string:index investigador_id:integer:index equipo_id:integer:index
$ rails g scaffold Clasificacion carpeta_id:integer:index publicacion_id:integer:index coleccion_id:integer:index paper_id:integer:index
$ rails g scaffold Autor investigador_id:integer:index publicacion_id:integer:index
$ rails g scaffold Carga archivo nota estado investigador_id:integer:index
$ rails g scaffold Proceso carga_id:integer:index publicacion_id:integer:index
$ rails g scaffold Evaluacion aspecto:string:index evaluacion publicacion_id:integer:index investigador_id:integer:index
$ rails g scaffold Coleccion coleccion:string:index
$ rails g scaffold Recurso --skip-migration
$ rails g scaffold Configuracion --skip-migration
$ rails g scaffold Revision --skip-migration
$ rails g scaffold Contribucion --skip-migration
$ rails g scaffold Coleccion --skip-migration
```