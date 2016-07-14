## Documentos
+ [Entrevista 01 (30/03/2016)](https://www.dropbox.com/s/vorkgbjsryjw060/Entrevista%201.doc?dl=0)

+ [Entrevista 02 (04/04/2016)](https://www.dropbox.com/s/t275vhktfd5n1zl/Entrevista%202.doc?dl=0)

+ [SRS](https://www.dropbox.com/s/wfmanhrxt80mkje/SRS.doc?dl=0)

+ [Diseño de datos](https://www.dropbox.com/s/nd0mg2smielo92g/Dise%C3%B1o%20de%20datos.doc?dl=0) ([DiagramaER.png](https://www.dropbox.com/s/t3y25icpytknav8/Diagrama%20ER.png?dl=0))

+ [PGP](https://www.dropbox.com/s/d8xvz6qeuzrskql/PGP.doc?dl=0)

+ [Riesgos](https://www.dropbox.com/s/h5d7m0jnvi28xwa/Riesgos.doc?dl=0)

+ [Diseño de Interfaces](https://www.dropbox.com/s/egt4fvujjq05o6q/Dise%C3%B1o%20de%20Interfaces.doc?dl=0)

## Daily Meetings
En el presente documento se redacta los momento y situaciones de las reuniones diarias del grupo de trabajo LST – Tech para completar los requisitos que se comprometió a desarrollar el equipo.
En función a la metodología de desarrollo Scrum, siendo esta su primera fase de demostración a cargo de Levin, Serna Ingunza designado como el Scrum Master del equipo LST – Tech, resumo como se vino dando los Daily Meetings.

Se usaron distintos puntos de encuentro en las reuniones, así también se complemento con una plataforma OnLine para facilitar la organización, en ella cada uno de los integrantes contestó a las preguntas ¿Qué ha hecho desde la última reunión de sincronización? ¿Pudo hacer todo lo que tenía planeado? ¿Qué va a hacer a partir de este momento? ¿Qué impedimentos tengo y voy a tener para cumplir mis compromisos en esta iteración y en el proyecto?,  para posteriormente facilitar el desarrollo de los requisitos.
Se encontraron pocos impedimentos en distintas situaciones de desarrollo de las historias de usuario y se descubrieron soluciones en las mismas reuniones.

### Primera reunión diaria:
En la fecha del 19 de mayo se acordó que historias de usuario deberían ser implementadas y entraría en el primer sprint, con sus respectivos puntajes: 

* Como administrador quiero dar de alta un nuevo valor de 'tipo de couch' - Puntaje: 3
* Como administrador quiero dar de baja un valor de 'tipo de couch' - Puntaje: 3
* Como administrador quiero ver la lista de tipos de couches - Puntaje: 2
* Como administrador quiero modificar un valor de 'tipo de couch' - Puntaje: 3
* Como usuario registrado y administrador quiero iniciar sesión en el sistema - Puntaje: 2
* Como usuario registrado y administrador quiero cerrar sesión - Puntaje: 1
* Como usuario registrado y no registrado quiero ver el listado de los couches - Puntaje: 5
* Como usuario no registrado quiero registrarme en el sistema: -  Puntaje: 3
* Como usuario registrado quiero adquirir el servicio premium - Puntaje: 5

No se tuvo ningún problema y se acordó hacer las historias 1 y 2. 

### Segunda reunión diaria
Se llevó a cabo el 22 de mayo,donde se hizo el implemento de los requisitos de la alta y baja de un tipo Couch. 
Se decidió por implementar las historias 3,4,5 y 6.
Se había trabajado también en la validación de los campos del tema de registrar al usuario.

### Tercera reunión diaria
El 27 de mayo se trabajó en el formulario de registro y testeo del sistema, después se habló como encarar las últimas tareas a completar.

### Cuarta reunión diaria
El 31 de mayo los impedimentos, tales como no nos cargaba bien los campos de la base de datos. Simultáneamente tuvimos una pregunta de interpretación con la historia de validación de las tarjetas de crédito, para poder adquirir el servicio premium. Se pacto en implementar una función random que simulaba al banco.

### Quinta reunión diaria
El 2 de junio nos reunimos para la última revisión del primer Scrum, y ver las soluciones implementadas a los impedimentos anteriores, también testeamos los estados de las historias para su primera demostración con el cliente. 

--------------------------------------------------------------------------------------------------------------------------

### Demo 1
Se presentó la primer demostración del sistema al cliente el día 4 de Junio, por el cual estuvo muy conforme con los resultados en cuanto al progreso e implementación de lo solicitado. Única nueva demanda por parte del cliente consistía en agregar un breve texto explicativo sobre los beneficios a la hora de suscribirse al servicio premium.

### Sexta reunión diaria
El 9 de Junio se acordó que historias de usuario deberían ser implementadas y entrarían en el segunda demostración al cliente:

* Como usuario registrado quiero recuperar mi contraseña.
* Como usuario registrado quiero modificar los datos de mi perfil.
* Como usuario registrado y no registrado quiero ver detalles de un couch.
* Como usuario registrado quiero publicar un couch para que los demas usuarios se puedan alojar en él.
* Como usuario registrado quiero deshabilitar uno de mis couches.
* Como usuario registrado quiero eliminar uno de mis couches.
* Como usuario registrado quiero modificar los datos de un couch propio.
* como usuario registrado y no registrado quiero buscar un couch.

Durante ese mismo dia, se decidió comenzar por la historia de recuperar contraseña y modificar datos del perfil.

### Séptima reunión diaria
El 16 de Junio se realizó un testeo de lo realizado hasta el momento, y surgió un impedimento en cuanto a los estilos del modal que se encargaba de mostrar el texto explicativo solicitado en la suscripción premium. Y también, se habló de agregar un nuevo campo a la historia de usuario de "recuperar la contraseña", el cual consistía en agregar la contraseña actual para una mayor seguridad del usuario.
Luego se hablo sobre la planificación de las siguientes historias de usuario e implementación de las mismas.

### Octava reunión diaria
El 23 de Junio se realizó la ultima prueba del sistema para la segunda demostración al cliente. Se pulieron y modificaron ideas en cuanto a la cantidad de fotos que se pueden poner en un couch, con un mínimo de 1 y un máximo de 3. Y también se encontraron detalles faltantes durante la eliminación de un couch, en el cual se soluciono el mismo día agregándole una alerta/aviso al usuario diciendo que se eliminó correctamente el couch deseado.

***

### Demo 2
El día 25 de Junio se realizó la segunda demostración del sistema. El cliente se encontró satisfecho con las nuevas funcionalidades del sistema y no solicitó realizar ninguna modificación.

### Décima reunión diaria
El día 1 de Julio _LST Tech_ se reunió para realizar la planificación del próximo Sprint.

Se acordó implementar las siguientes historias de usuario:

1. Como usuario quiero realizar una búsqueda avanzada de couches – 5 Puntos
1. Como usuario registrado quiero solicitar alojamiento en un couch – 5 Puntos
1. Como usuario registrado quiero aceptar una solicitud de alojamiento en mi couch para poder hospedar al usuario interesado – 5 Puntos
1. Como usuario registrado quiero rechazar una solicitud de alojamiento en mi couch – 2 Puntos
1. Como usuario registrado quiero calificar un couch en el que me haya hospedado – 3 Puntos
1. Como usuario registrado quiero calificar a otro usuario que se haya alojado en mi couch – 3 Puntos
1. Como usuario registrado quiero realizar una pregunta acerca de un couch – 2 Puntos
1. Como usuario registrado quiero responder una pregunta que realizaron en un couch propio – 2 Puntos
1. Como usuario registrado quiero ver mis couches – 2 Puntos
1. Como usuario registrado quiero ver los couches en los cuales me hospedé – 3 Puntos
1. Como administrador quiero generar el reporte de ventas premiums entre dos fechas – 3 Puntos
1. Como usuario registrado quiero ver mis solicitudes de alojamiento pendientes – 2 Puntos
1. Como usuario registrado quiero ver las solicitudes de alojamiento pendientes en mis couches – 2 Puntos

Ese mismo día se comenzó a implementar la "búsqueda avanzada de couches".

### Onceava reunión diaria
El día 8 de Julio _LST Tech_ se reunió para discutir acerca de las funcionalidades implementadas hasta el momento (1, 2, 7, 8, 9, 11).

Se decidió agregar un botón para restablecer los filtros aplicados en la búsqueda de los couches para una mejor experiencia por parte del usuario; incluir el nombre de usuario de aquel que realice/responda una pregunta al lado de la misma; y respetar el mismo diseño en el listado de couches propios/visitados que el utilizado para el listado principal. Además, se debatió acerca de la posibilidad de deshabilitar/marcar las fechas no disponibles para la reserva de un couch y así mejorar la experiencia del usuario.

### Duodécima reunión diaria
El día 14 de Julio _LST Tech_ se reunió para concretar los últimos detalles de implementación del Sprint actual. Se identificó un problema, el rango de fechas del reporte de ventas premium no había sido bien implementado, pero se logró solucionarlo ese mismo día.
_LST Tech_ realizará una última comprobación de calidad de todos los requisitos implementados en el Sprint actual, y cargará datos de prueba para la tercer Demo.