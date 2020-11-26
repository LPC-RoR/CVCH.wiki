## Repositorio de Citas de Vertebrados Chilenos

Se trata de un proyecto que ya tuvo una exitosa versión anterior. Existe una cantidad significativa de citas ya catalogadas en formatos _excel_ y _word_ disponibles para una carga inicial, a las que periódicamente se le sumarán en el tiempo las generadas por el proceso de revisión sistemática de cientos de revistas especializadas. Los objetivos de esta segunda versión son:

1. Resolver en el menor tiempo posible la disponibilidad de la colección de citas. Por ello la primera etapa del proyecto se concentra en este objetivo.
1. Incorporar a la funcionalidad de proyecto las herramienta que permiten el mantenimiento del repositorio, especialmente el ingreso de nuevas citas. Esta incorporación debe ser realizada proporcionando herramientas para facilitar el proceso, fijando como estándar que el ingreso pueda ser realizado directamente en la plataforma no siendo necesario ocupar un formato intermedio.
1. Dotar a la plataforma de aspectos de manejo de comunidades. Específicamente que los usuarios se puedan registrar y manejar una lista de citas personalizada. Sabemos lo arduo que es el trabajo de recopilación de referencia, labor que se debe realizar muchas veces partiendo desde cero.

### Proceso de Revisión de Revistas Científicas

Cuando nos preguntamos ¿Por qué no es posible saber con precisión si se obtuvo el total de publicaciones que requiere una revisión exhaustiva? la respuesta es: porque entre el usuario y la colección de datos hay un buscador. Sí, la herramienta que nos facilita consultar grandes volúmenes de datos a la vez nos impide obtener colecciones de datos bien definidas. Este proyecto tiene una gran ventaja es este punto en particular. No sólo se trata de colecciones de citas clasificadas ya por temas específicos. Es una colección que se ha alimentado por una revisión sistemática y ordenada de una colección específica de revistas. Es decir, un usuario que accede a la colección puede saber con precisión cuantas revistas han sido revisadas para construir esta colección y que tan actualizada (hasta que volumen/fecha) está la revisión de una revista en particular. Esto es de gran valor par el usuario y por ello es fundamental que dicho proceso esté disponible como funcionalidad y como información.

1. En consecuencia, nuestra propuesta de repositorio consta de un registro de revistas, registro en el que cada revista mantiene en el tiempo información de su proceso de revisión. Volumen revisado, fecha de publicación del volumen, y toda la información que sea importante para caracterizar el estándar de actualización actual de la colección de citas.

1. Adicionalmente incorporaremos un conjunto de herramientas que faciliten el proceso de revisión, poniendo como estándar que el proceso pueda ser realizado directamente en el repositorio evitando el uso de un formato intermedio.

1. En el caso específico de revistas cuya revisión sea realice a través de una plataforma con buscador, registrar los eventos de actualización y de ser necesario explicitar el formato de búsqueda usado.

1. Esta versión estará abierta a la comunidad de usuarios, por ello consideramos la posibilidad de que usuarios de la plataforma puedan aportar a la colección de citas. Esta característica será auditada por uno editor (o un equipo de ellos) que verificarán el origen de la cita y la información de la misma antes de incorporarla a la colección. Esperamos potenciar esta característica en el tiempo para migrar a una plataforma colaborativa.

Ya sea si la revisión se realiza agotando un volumen específico de una revista o a través de una plataforma digital dotada de un buscador, nuestra aplicación debe contar con herramientas para el registro rápido de una publicación. El objetivo es disminuir al máximo el trabajo de _ingreso y corrección de formato_ de la información dotando a la plataforma de herramientas de análisis-corrección de textos incorporados después de una simple acción de copias-pegar. Este proceso de revisión y carga debe quedar formalizado (registrado para cada revista) para que el estándar de actualización de la colección esté siempre visible.

### Carga inicial

Se construirá un proceso de _carga automática_ desde un archivo excel para facilitar el proceso inicial y eliminar la posibilidad de errores debidos a un proceso de carga uno a uno. Si bien esta funcionalidad podría ser útil para incorporar información procesada fuera de la plataforma, es un buen objetivo a lograr que la plataforma cuente con herramientas que hagan preferible trabajar en ella que realizar procesos paralelos.

### Control de unicidad

La plataforma contará con mecanismos para el _control de unicidad_ de las citas. El candidato por excelencia para dicho propósito es el identificador _DOI_ de la publicación pero lamentablemente no está disponibles para publicaciones anteriores a su implementación. Por ello implementaremos un control adicional basado en el reconocimiento de citas idénticas utilizado la tecnología adecuada para este propósito (_SHA1_).

### Buscador

Si bien se trata de una de las herramientas más populares de internet, dada la calidad de la colección nos parece necesario evaluar y personalizar su uso con el fin de construir una estructura mixta. Es en este punto donde nos topamos con un problema recurrente en el uso de repositorios que albergan grandes cantidades de elementos: no existe un estructura que permita a un usuario particular seleccionar y poner en una lista personal lo _ya seleccionado_ y marcar lo que se reviso y no se consideró, con el propósito de que, en un posterior ejercicio de búsqueda, no tenga que _volver a procesar lo que ya procesó anteriormente._ Es en este punto donde aparece por primera vez la necesidad que que los usuarios se registren como usuarios.

### Usuarios, Equipos & Comunidad

Dando por hecho que la plataforma contará con usuarios administradores que resolverán problemas. Nos focalizamos en este punto en dos tipos de usuarios:

* Los que colaboran en la mejora y crecimiento de la colección
* Los que utilizan la plataforma para como usuarios de consultas

El punto anterior nos arroja luces respecto al valor de que ambos sean usuarios registrados, (lo cual no elimina la posibilidad de que se pueda visitar la plataforma como usuario anónimo). Creemos valioso que en ambos tipos de usuarios se puedan conformar _equipos de trabajo_ en torno a los cuales un grupo de usuarios comparte colecciones. En el caso de usuarios congregados para agregar citas a la colección, estas pueden ser trabajadas distribuidamente por todos alimentando una lista del grupo, la cual pasado un proceso de revisión sea integrada a la colección general. En el caso de los usuarios de consulta, imaginamos a un grupo de usuarios trabajando en torno a un subtema generando una subcolección específica. La cual puede ser privada o pública, extendiendo así su trabajo hacia la comunidad de usuarios, algunos de los cuales podrían querer participar el el tiempo en el equipo gestor.

### Desarrollo Colaborativo

Las aplicaciones exitosas son las que se usan. Y esto se logra sólo con revisiones sistemáticas y correcciones durante el proceso de fabricación de la plataforma. La experiencia de usuario, la adaptabilidad de la aplicación a dispositivos móviles, etc. Son aspectos fundamentales de éxito. El proyecto debe por lo tanto estar disponible en todas sus etapas para su revisión y mejora. Para ello proponemos dos medidas:

* Poner toda la información del proyecto en un repositorio GitHub para que esté disponible para todos los participantes del proyecto.
* Como primer hito del proyecto levantar un servidor donde alojar la aplicación para que la última versión esté siempre disponible para su revisión.
* Reuniones periódicas de evaluación

### Plazos

El objetivo del proyecto en términos de plazo es terminar este año 2020, en forma extraordinaria considerar un plazo dentro del próximo enero. EL proyecto que proponemos es imposible de realizar bien en ese plazo. Pero me parece una buena solución dividir el proyecto en tres etapas y que la primera, la única que puede estar dentro de esos plazos sea la de tener un repositorio montado y disponible para toda la comunidad con la colección completa de citas cargadas. El detalle de las etapas sería el siguiente:

1. Etapa I: Repositorio público disponible con la colección completa en línea
1. Etapa II: Autenticación de usuarios (_registro_), administración de la plataforma y administración de sub-colecciones de usuarios.
1. Etapa III: Herramientas de uso colaborativo de la plataforma + Lo que se nos fue ocurriendo y que nos de tiempo incluir.

Cada una de estas etapas tienen un mes de duración, con una flexibilidad de una semana adicional para imprevistos. Semana que debe ser debidamente justificada si fuera necesario tomarla.

Hablamos entonces de un proyecto de 3 meses de duración, que podría tener una extensión máxima de 3 meses y tres semanas.

### Valor del proyecto y costos complementarios

1. El primer costo a considerar es contar con un hosting donde almacenar el repositorio. Este servicio puede ser contratado directamente por ustedes o a través de nuestra empresa. Yo recomiendo un hosting de Google y contratar el servicio de datos con ellos mismos. La razón de esto es asegurarnos de las aspectos de seguridad y estar preparados para el crecimiento sin que el costo de ellos corra por nuestra cuenta.
1. Dominio de internet: debe ser comprado por quien corresponda en nic.cl, recordar que los dominios tienen dueños!
1. El valor del proyecto es de $ 3.000.000.- Un millón por etapa. Las semanas adicionales se cobrarán en proporción al mes SOLO si utilizan para incorporar funcionalidades nuevas no consideradas en esta propuesta aprobadas por ustedes.
1. Recomiendo considerar gastos para promover el lanzamiento del proyecto en sus distintas etapas. Los montos y la pertinencia de este es completamente de ustedes pero en términos técnicos es importante recibir usuarios en las primeras semanas de uso para poder evaluar aspectos de carga y detectar los errores que burlaron todas nuestras pruebas.
