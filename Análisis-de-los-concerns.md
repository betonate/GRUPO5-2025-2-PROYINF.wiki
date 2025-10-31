## Identificación de Concerns

Se ha podido identificar los siguientes concerns del StakeholdeR:

1. “El sistema debe ser flexible y permitir adaptarse fácilmente”

Este concern indica que el sistema debe poder adaptarse hacia los diversos cambios que puede llegar a enfrentar la prueba de admisión a lo largo de los años mediante la revisión, edición y adición de preguntas según lo establecido por el MINEDUC a lo largo del tiempo.

2. “El sistema debe permitir cargar datos de los resultados oficiales e históricos de las instituciones de acceso a la educación superior, así como el de los ensayos, facilitando la recopilación de datos.”

Este concern explica la necesidad de automatizar y facilitar la carga de los datos, permitiendo una inclusión más fluida, eficiente y directas de estos, por lo que el sistema debe poder realizar esto de forma eficaz y organizada para separar, discriminar, organizar y verificar la información de los ensayos a nivel general.

3. “El sistema debe permitir la visualización de resultados historicos de las evaluaciones en la pagina”

Este concepto indica que los datos deben ser fáciles de interpretar y acceder en las herramientas del tipo de usuario correspondiente, sin importar la experiencia previa.

## Impacto de los concerns:

En los concern podemos observar los siguientes impactos en la arquitectura del proyecto:

1. Este concern influye en la escalabilidad e interoperabilidad dado a que como se va a buscar actualizar y adaptar los ensayos y preguntas cada ciertas temporadas, se debe tener la capacidad de poder actualizar la información de forma que no se requiera tanta intervención humana para realizar esto, permitiendo que el sistema se adapte a lo largo del tiempo.

2. En este concern observamos que impacta en la escalabilidad y usabilidad puesto a que con ello se va a recopilar y manejar una gran cantidad de información respecto a las diversas instituciones de educación superior, así como de los ensayos y pruebas históricas mediante una API y base de datos eficiente que cumpla con ello, sin mencionar que estos deben ser accedidos y seleccionados propiamente mediante un front-end que cumpla con el propósito anteriormente descrito.

3. Este concern tiene un impacto en la usabilidad y rendimiento del sistema, partiendo por el hecho de que la API que nos permita revisar y recopilar las estadísticas propiamente tal debe ser capaz de entregar y manejar la información global del sistema de forma que cuando el usuario decida revisar las estadísticas, estas sean de fácil acceso, además de ser lo más ágil posible a la hora de visualizarlo y que no colapse con la carga de datos del sistema

## Análisis del diseño abordado por los requisitos derivados de los concerns

Podemos observar cómo a partir de los concerns se observa que nuestra solución busca la resolución de la problemática planteada por el cliente.

En base a los concerns anteriores:

1. La solución implementa herramientas de edición, revisión y creación de preguntas accesibles para los docentes los cuales podrán crear ensayos que se adecuen al estándar que el MINEDUC establezca a lo largo de los años venideros usando el método POST de la base de datos para poder almacenar esos ensayos en conjunto con poder tener todos estos datos a la mano. S i bien esta solución permite poder adaptar los ensayos fácilmente a los estándares modernos, también puede presentar algunos problemas de escalamiento debido a que es necesario una intervención humana potente para poder realizar tales cambios, por lo que es posible sugerir que exista alguna forma de poder automatizar el proceso mediante algún sistema que permita tomar referencias de pruebas recientes para ayudar a flexibilizar el sistema en ese aspecto.

2. En este caso la solución debe implementar una forma de poder subir datos de los ensayos anteriores, siendo almacenados en la base de datos, pues por ahora se pueden crear ensayos, pero aún falta que se puedan subir datos históricos que puedan ayudar a contrastar los ensayos disponibles en la página actualmente, esto acompañado de una API que pueda ayudar a dicho contraste, por lo que al menos el proyecto le falta abordar esto a nivel general.

3. Por ahora la solución implementa una revisión de las estadísticas de los ensayos realizados mediante el perfil de un director de la institución el cual puede revisar los resultados históricos de la página, revisando el puntaje obtenido por el alumno en cada ensayo, sin embargo, faltaría abordarlo de una forma más completa, admitiendo alguna API que apoye la visualización de gráficos, permitir agrupar los datos de una forma más eficiente, además de permitir que los profesores puedan ver estos resultados igualmente, además de buscar una forma eficiente de implementar estos atributos faltantes sin afectar al rendimiento del proyecto en cuestión considerando que va a abarcar una gran gran cantidad de datos de los ensayos realizados históricamente.

## Trade-off y riegos

1. Al admitir diversas herramientas que permiten flexibilizar el sistema a medida que pasan los años, permite la mejora del escalamiento del sistema pero a costa de aumentar la manualidad del sistema, puesto a que por ahora no hay una forma de automatizar ciertos aspectos. El riesgo asociado está en una posible falta de control de calidad a la hora de asegurar que el sistema se encuentre adaptado a los estándares del MINEDUC o bien el incremento del costo del tiempo que toma realizar dichos cambios necesarios.

2. Una opción para poder implementarlo y asegurar buen rendimiento es el uso de base de datos pagadas y rápidas que permitan un gran almacenamiento de la información que va a ser subida a la página, sin embargo, el costo es un aspecto que debe ser discutido con cautela para escoger el servicio más conveniente para esta tarea. El riesgo asociado está que independiente del servicio estos pueden llegar a desconectarse, caerse o dejar de prestar servicio en algún momento, por lo que podría estar en la posibilidad de tener que migrar en algún momento.

3. La opción de la utilización de una API para la visualización gráficos estadísticos sin bien es una alternativa rápida y segura, en caso de que escojamos bien, es probable que se tenga que pagar una suscripción por ella está siendo claramente una desventaja, aún en el caso de que encontremos una API de visualización de gráficos estadísticos corremos el riesgo de que la API se caiga, ya que depende de una entidad externa.

