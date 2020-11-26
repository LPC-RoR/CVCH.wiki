## Repositorio de Citas de Vertebrados Chilenos

Se trata de un proyecto que ya tuvo una exitosa versión anterior. Existe una cantidad significativa de citas ya catalogadas en formatos _excel_ y _word_ disponibles para una carga inicial, a las que periódicamente se le sumarán en el tiempo las generadas por el proceso de revisión sistemática de cientos de revistas especializadas. Los objetivos de esta segunda versión son:

1. Resolver en el menor tiempo posible la disponibilidad de la colección de citas. La primera etapa del proyecto se concentra en este objetivo.
1. Incorporar a la funcionalidad de la plataforma las herramientas que permiten el mantenimiento del repositorio, especialmente el ingreso de nuevas citas. Estas herramientas deben simplificar el proceso, fijando como estándar que el ingreso pueda ser realizado directamente en la plataforma sin necesitar un formato intermedio.
1. Incorporar funcionalidad de manejo de comunidades. Específicamente que los usuarios se puedan registrar y manejar una lista de citas personalizada. Sabemos lo arduo que es el trabajo de recopilación de referencias, labor que se debe realizar muchas veces partiendo desde cero.

### Proceso de Revisión de Revistas Científicas

Cuando nos preguntamos ¿Por qué no es posible saber con precisión si se obtuvo el total de publicaciones que requiere una revisión exhaustiva? la respuesta es: porque entre el usuario y la colección de datos hay un buscador. Sí, la herramienta que nos facilita consultar grandes volúmenes de datos a la vez nos impide obtener colecciones de datos bien definidas. Este proyecto tiene una gran ventaja en este punto en particular, pues su colección de citas no sólo están previamente clasificadas por temas específicos, es producto de una revisión sistemática y ordenada de una selección de revistas. Es decir, un usuario que accede a la colección puede saber con precisión cuantas revistas han sido revisadas para construir esta colección y que tan actualizada (hasta que volumen/fecha) está la revisión de una revista en particular. Esto es de gran valor para el usuario y por ello es fundamental que dicho proceso esté disponible como funcionalidad y como información.

1. En consecuencia, nuestra propuesta de repositorio consta de un registro de revistas, registro en el que cada revista mantiene en el tiempo información de su proceso de revisión: volumen revisado, fecha de publicación del volumen, y toda la información que sea importante para caracterizar el estándar de actual de la colección de citas.

1. Adicionalmente incorporaremos un conjunto de herramientas que faciliten el proceso de revisión, poniendo como estándar que el proceso pueda ser realizado directamente en el repositorio evitando el uso de un formato intermedio.

1. En el caso específico de revistas cuya revisión sea realice a través de una plataforma con buscador, registrar los eventos de actualización y de ser necesario explicitar el formato de búsqueda usado.

1. Esta versión estará abierta a la comunidad de usuarios, por ello consideramos la posibilidad de que usuarios de la plataforma puedan aportar a la colección de citas. Esta característica será auditada por uno editor (o un equipo de ellos) que verificarán el origen de la cita y la información de la misma antes de incorporarla a la colección. Esperamos potenciar esta característica en el tiempo para migrar a una plataforma completamente colaborativa.

Ya sea si la revisión se realiza agotando un volumen específico de una revista o a través de una plataforma digital dotada de un buscador, nuestra aplicación debe contar con herramientas para el registro rápido de una publicación. El objetivo es disminuir al máximo el trabajo de _ingreso y corrección de formato_ de la información, dotando a la plataforma de herramientas del análisis y corrección de textos incorporados después de una simple acción de copias-pegar. Este proceso de revisión y carga debe quedar formalizado (registrado para cada revista) para que el estándar de actualización de la colección esté siempre visible.

### Control de unicidad

La plataforma contará con mecanismos para el _control de unicidad_ de las citas. El candidato por excelencia para dicho propósito es el identificador _DOI_ de la publicación pero lamentablemente no está disponibles para publicaciones anteriores a su implementación. Por ello implementaremos un control adicional basado en el reconocimiento de citas idénticas utilizado la tecnología adecuada para este propósito (verificación de citas a través de la aplicación del algoritmo _SHA1_ al título de la cita).

### Carga inicial

Se construirá un proceso de _carga automática_ desde un archivo excel para facilitar el proceso de carga inicial y eliminar la posibilidad de errores debidos a un proceso de carga uno a uno. El formato ya se reviso verificando la factibilidad de este proceso.

### Buscador

Una experiencia cotidiana frente a un repositorio de publicaciones es ejecutar una búsqueda y al presenciar el despliegue de varias páginas de resultados, enfrentarse a una revisión llena de tareas innecesarias: ignorar lo que ya se revisó alguna vez, eliminar las publicaciones que no corresponden a lo buscado, etc.

Si contamos con una colección que se actualiza ordenadamente la pregunta es ¿por qué no podemos heredar ese orden al usuario y permitirle construir también colecciones personales producto de un proceso de revisión ordenada? Lo primero que debemos hacer para lograr esto, es permitirles a través de la plataforma administrar listas de publicaciones las cuales se construyen producto de su trabajo de revisión de la colección. Esta característica posibilita un resultado fundamental, que al ingresar a la plataforma un usuario pueda ver en forma diferenciada las nuevas publicaciones, las que se incorporarán a las publicaciones aún no revisadas por él. No habrá que volver a procesar lo ya procesado. Esta es una economía de tiempo tremenda.

Luego, el uso de un buscador será evaluado e incorporado solo ahí donde complemente el valor de la colección evitando que interfiera en la relación directa del usuario con la misma.

### Usuarios, Equipos de trabajo & Comunidad

Esta versión del proyecto promueve en forma significativa el trabajo colaborativo. Específicamente permite que usuarios externos puedan aportar con citas y, dado que un usuario particular tiene la posibilidad de clasificar las publicaciones en carpetas personales, permite además la conformación de equipos de trabajo que realicen en forma colaborativa ese trabajo para beneficio de todos. Esta posibilidad no sólo permite incorporar proyectos con una identidad clara sino promueve el uso de la colección para procesos de clasificación más profundos, realizados en forma colaborativa por un grupo de usuarios.

Respecto al manejo de usuarios anónimos, se puede o no dar acceso a la colección a un usuario que sólo visita el sitio. Si bien los repositorios especializados hoy día favorecen el acceso exclusivo (sólo usuarios registrados), la opción esta abierta para ambas alternativas. Es un tema muy simple de implementar o modificar.

Hay un aspecto importante. Un usuario/equipo luego de invertir tiempo en construir sub-colecciones podría hacerlas públicas, es decir hacerlas disponibles para cualquier otro usuario registrado. Esto nos permitiría profundizar el valor de la colección desarrollando en el tiempo temas específicos y grupos que de forma colaborativa los mantengan actualizados.

### Desarrollo Colaborativo de la aplicación

Las aplicaciones exitosas son las que se usan activamente. Y esto se logra sólo con revisiones sistemáticas y correcciones durante el proceso de fabricación de la plataforma. La experiencia de usuario, la adaptabilidad de la aplicación a dispositivos móviles, etc. Son aspectos fundamentales de éxito. El proyecto debe por lo tanto estar disponible en todas sus etapas para su revisión y mejora. Para ello proponemos lo siguiente:

* Poner toda la información del proyecto en un repositorio GitHub publico para que esté disponible para todos los participantes del proyecto.
* Como primer hito del proyecto levantar un servidor donde alojar la aplicación para que la última versión esté siempre disponible para su revisión.
* Reuniones periódicas de evaluación

### Etapas del Proyecto

Proponemos realizar el proyecto en tres etapas: cada una de ellas de un mes de duración, dejando una semana adicional para la solución de problemas que requirieran especial atención pudiendo llegar a un plazo máximo de tres meses y tres semanas. El detalle de las etapas es el siguiente:

### Primera Etapa : Repositorio público disponible con la colección completa en línea

Hitos de la etapa

1. Disponibilidad de un servidor de datos par alojar el repositorio referenciado a través de un dominio específico.
1. Cargar la colección de Citas actual a una base de datos mediante un proceso de carga automática.
1. Desarrollar una primera versión de la plataforma que despliegue la colección de citas en internet.

### Segunda Etapa : Administración de la plataforma

Hitos de la etapa

1. Habilitar el registro de usuarios de administración 
1. Habilitar el ambiente y funcionalidades necesarios para la administración de la plataforma, específicamente los procesos de carga y la mediación para recibir contribuciones externas de citas, además de la administración de usuarios.

### Tercera Etapa : Herramienta para el usuario y equipos de trabajo

1. Habilitar el registro de usuarios externos.
1. Habilitar la creación de listas de citas personalizadas.
1. Habilitar la constitución de grupos de trabajo.
1. Habilitar la creación de listas públicas construidas por equipos de trabajo.

### Plazos

El plazo original era terminar este año 2020, y en forma extraordinaria considerar un plazo dentro del próximo enero. El proyecto que proponemos es imposible de realizar en este plazo. Pero una buena solución es dividir el proyecto en tres etapas y que la primera, la única que puede estar dentro de esos plazos sea la de tener un repositorio sólo con la información de las citas montado y disponible para toda la comunidad con la colección completa de citas cargadas.

Cada una de estas etapas tienen un mes de duración, con una flexibilidad de una semana adicional para imprevistos. Semana que debe ser debidamente justificada si fuera necesario tomarla.

Hablamos entonces de un proyecto de 3 meses de duración, que podría tener una extensión máxima de 3 meses y tres semanas.

### Valor del proyecto y costos complementarios

* Costos Complementarios 
_Corren por cuenta del cliente y no están considerados en los valores de esta cotización._

1. El primer costo a considerar es contar con un hosting donde almacenar el repositorio. Este servicio puede ser contratado directamente por ustedes o a través de nuestra empresa. Yo recomiendo un hosting de Google y contratar el servicio de datos con ellos mismos. La razón de esto es asegurarnos de las aspectos de seguridad y estar preparados para el crecimiento sin que el costo de ellos corra por nuestra cuenta. Este es el primer costo del proyecto, la implementación del servidor es la primera tarea de la primera etapa.
1. Dominio de internet: debe ser comprado por quien corresponda en nic.cl, recordar que los dominios tienen dueños!
1. Recomiendo considerar gastos para promover el lanzamiento del proyecto una vez terminadas todas sus etapas. Los montos y la pertinencia de este es completamente suya, pero en términos técnicos es importante recibir usuarios en las primeras semanas de uso para poder evaluar aspectos de carga y detectar los errores que burlaron todas nuestras pruebas.

* Valor del Desarrollo de la Aplicación

El valor del proyecto es de $ 3.000.000.- Un millón por etapa. Las semanas adicionales se cobrarán en proporción al mes SOLO si utilizan para incorporar funcionalidades nuevas no consideradas en esta propuesta aprobadas por ustedes. _(Valor no consideran impuestos)_
