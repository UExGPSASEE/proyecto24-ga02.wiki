## Proyecto Netflix 
 Empresa onix

somos una empresa de desarrollo de software que crea soluciones innovadoras para el entretenimiento digital. Nuestra misión es ofrecer plataformas robustas y escalables para el streaming, con la visión de liderar el desarrollo de aplicaciones web centradas en la experiencia del usuario

Ubicación: Av. de la Universidad, universidad de Extremadura politécnica , Norte, 10003 Cáceres

Servicios: Desarrollo de aplicaciones web para plataformas de 
Streaming con soluciones basadas en la nube. 
> la definición de la empresa 'Ónix' no es solo un detalle formal , si no que está centrada en el desarrollo de plataformas de streaming con soluciones en la nube. Su misión es ofrecer productos innovadores y escalables, optimizando la experiencia del usuario. Esta definición permite un marco realista para el proyecto, guiando la toma de decisiones estratégicas y técnicas, y alineando cada funcionalidad con la visión de liderar el sector del entretenimiento digital, para garantizar adaptabilidad y entrega de valor continuo.
***

## Equipo de Trabajo


Número de empleados: 1

Estructura organizacional:

Product Owner el asignado a este rol es Jesús Santiago Velasco. 

Scrum Máster el asignado a este rol es Jesús Santiago Velasco.

Desarrolladores senior el asignado a este rol es Jesús Santiago Velasco.

Desolladores juniores el asignado a este rol es Jesús Santiago Velasco.

> El equipo de trabajo está compuesto por un solo empleado porque es el único que cuenta la empresa ónix , Jesús Santiago Velasco, lo cual es una decisión estratégica para centralizar la toma de decisiones y agilizar la implementación del proyecto. Al ser el único responsable de los todos los roles , se asegura un control completo sobre cada aspecto del desarrollo. Aunque se trata de un equipo unipersonal, se utilizan herramientas como Jira, GitHub y Slack para gestionar tareas y mantener una estructura organizada.

***
## Scrum

Los cambios que va a tener el modelo Scrum a un equipo de un solo integrante son los siguientes. la fusión de roles, donde el mismo individuo asume las funciones de Product Owner y Scrum Master, gestionando tanto la visión del producto como el proceso. Se omiten las reuniones diarias formales, permitiendo que el integrante reflexione sobre su progreso de manera independiente. Las revisiones y retrospectivas se simplifican a un autoanálisis al final de cada sprint, y la planificación de sprints se vuelve más flexible, ajustándose al ritmo y capacidades del desarrollador. Además, se busca feedback externo de forma informal y continua, y se van a utilizar , el uso de herramientas digitales para facilitar la organización y el seguimiento de tareas sin necesidad de reuniones estructuradas.
> Se decidió implementar estos cambios en el modelo Scrum debido a que el equipo está compuesto por un solo integrante. Esta adaptación es esencial para optimizar el proceso de trabajo, permitiendo una mayor agilidad y eficiencia en el desarrollo. Al fusionar roles y simplificar las reuniones, se busca maximizar la productividad del empleado y facilitar la gestión del proyecto de manera más efectiva.


***

## Idea Netflix 
Plataforma de streaming para películas, series y documentales.

Objetivo: Mejorar la experiencia de usuario mediante la entrega de series y películas en cualquier dispositivo conectado a internet. 

Público objetivo: Usuarios entre 18 a 68 años interesados en contenido multimedia. 
>La decisión de desarrollar una plataforma de streaming como Netflix surge de la creciente demanda de contenido multimedia accesible en la era digital, donde los usuarios prefieren el streaming sobre métodos tradicionales. Esta necesidad se traduce en la creación de una solución que ofrezca una amplia variedad de películas, series y documentales, garantizando que los usuarios puedan disfrutarlos en cualquier sitio conectado a Internet y en cualquier momento. Al centrarse en mejorar la experiencia del usuario a través de recomendaciones personalizadas y una interfaz intuitiva, Netflix busca diferenciarse de la competencia y satisfacer las necesidades de un público diverso, que abarca desde jóvenes adultos hasta personas mayores. Además, la naturaleza digital de la plataforma permite una rápida adaptación a las cambiantes tendencias del mercado, asegurando así escalabilidad y flexibilidad en un entorno donde las preferencias de los consumidores pueden cambiar rápidamente

***
## Definición de los requisitos.

Historia de Usuario 1: Crear una cuenta

Como usuario nuevo,

me gustaría poder crear una cuenta utilizando mi correo electrónico (si fuera en este que me dé para poner una contraseña) o redes sociales, para acceder al contenido.

Criterios de Aceptación:

* 	Creación de cuenta por correo electrónico con validación de datos, verificación y protección de contraseña.
* 	Creación de cuenta por redes sociales con extracción automática de datos básicos y vinculación a la cuenta.
* 	Formulario de registro del usuario disponible, con campos obligatorios y opcionales.
* 	Opción de completar o editar la información personal tras el registro.
* 	Cumplimiento con normativas de seguridad y protección de datos.
* 	Notificaciones claras ante errores y manejo de fallos durante el registro.

>La decisión de incluir la Historia de Usuario 1 , se basa en la necesidad de ofrecer a los nuevos usuarios un acceso sencillo y seguro al contenido, lo que es fundamental para atraer y retener suscriptores. Los criterios de aceptación incluyen la creación de cuentas mediante correo electrónico y redes sociales para facilitar el registro y eliminar barreras de entrada; la validación de datos y la protección de contraseñas es para garantizar un entorno seguro que genera confianza; la opción de editar información personal para personalizar la experiencia del usuario; el cumplimiento de normativas de seguridad para proteger la información del usuario; y notificaciones claras ante errores para asegurar una experiencia fluida y positiva desde el primer contacto.

Historia de Usuario 2 : crear Iniciar sesión 

Como usuario registrado,

me gustaría poder iniciar sesión fácilmente para acceder al contenido.

Criterios de Aceptación:

* Inicio de sesión mediante correo electrónico y contraseña.

* 	Inicio de sesión mediante redes sociales.
* 	Autenticación de dos factores opcional para mayor seguridad.
* 	Capacidad de restablecer la contraseña en caso de olvido.
* 	Recuperación de cuenta disponible mediante correo electrónico o redes sociales.
* 	Notificación de inicio de sesión exitoso o fallido para el usuario.

>La decisión de incluir la Historia de Usuario 2 en la plataforma de streaming responde a la necesidad de proporcionar a los usuarios registrados un acceso ágil y seguro al contenido, lo cual es crucial para mantener su lealtad. Los criterios de aceptación garantizan una experiencia más confiable y satisfactoria gracias a las medidas de seguridad implementadas y a la claridad de la información.

Historia de Usuario 3: Eliminar mi cuenta

Como usuario registrado,

me gustaría poder eliminar mi cuenta del sistema,

para asegurarme de que mis datos personales ya no estén almacenados.

Criterios de Aceptación:

* 	Opción de eliminar mi cuenta mediante una solicitud eliminar utilizando mi email o red social.
* 	Proceso de confirmación para evitar eliminaciones accidentales (por ejemplo, solicitar la contraseña o una confirmación adicional).
* 	Notificación clara de éxito o fallo tras intentar eliminar la cuenta (código 200 para éxito, 404 si la cuenta no existe).
* 	Información sobre la recuperación de datos antes de eliminar la cuenta.

>La decisión de incluir la Historia de Usuario 3 responde a la necesidad de otorgar a los usuarios control sobre sus datos personales, lo que es esencial para fomentar la confianza y garantizar el cumplimiento de las normativas de protección de datos. Los criterios de aceptación se han diseñado para asegurar un proceso seguro y transparente, que incluye la opción de solicitar la eliminación de la cuenta a través de correo electrónico o redes sociales, un proceso de confirmación para evitar eliminaciones accidentales, y notificaciones claras sobre el resultado de la acción (éxito o fallo). Además, se proporciona información sobre la recuperación de datos antes de proceder con la eliminación, asegurando así una experiencia satisfactoria y responsable para el usuario.

Historia de Usuario 4 : Ver todos los usuarios

Como administrador de la aplicación,

me gustaría poder obtener una lista de todos los usuarios registrados en el sistema,

para gestionar la información y mantener un control adecuado.

Criterios de Aceptación:

* 	Acceso a la lista de usuarios mediante una solicitud ..
* 	La lista debe incluir información básica de cada usuario, como nombre, correo electrónico y estado de la cuenta.
* 	Opción de paginación para manejar grandes volúmenes de usuarios.
* 	Notificación clara en caso de error al obtener la lista (por ejemplo, si hay un error del servidor).
* 	La lista debe ser retornada en formato JSON.

>La decisión de incluir la Historia de Usuario 4:  aparece de la necesidad de los administradores de gestionar eficazmente la información de los usuarios registrados. Este acceso es crucial para mantener un control adecuado sobre la plataforma y garantizar un servicio de calidad. Los criterios de aceptación se establecen para asegurar que los administradores puedan acceder a una lista que incluya información básica como nombre, correo electrónico y estado de la cuenta. La opción de paginación y notificación es fundamental para manejar grandes volúmenes de usuarios sin comprometer el rendimiento del sistema., así como el retorno de la información en formato JSON, lo que facilita la integración con otras herramientas y procesos administrativos.

Historia de Usuario 5: Cambio de Perfiles

Como usuario,

me gustaría poder cambiar entre diferentes perfiles fácilmente,

para tener una experiencia personalizada según el perfil seleccionado.

Criterios de Aceptación:

* 	Opción para seleccionar un perfil desde la pantalla principal de la aplicación.
* 	Visualización clara de los perfiles disponibles, incluyendo nombre y foto (si corresponde).
* 	Posibilidad de agregar, editar o eliminar perfiles desde la configuración de usuario.
* 	Confirmación visual al cambiar de perfil, mostrando el nombre y la imagen del perfil seleccionado.
* 	Carga rápida de los datos específicos del perfil seleccionado, como historial de visualización, recomendaciones y preferencias.
* 	Notificación de error si el perfil seleccionado no está disponible o hay un problema al cargarlo.
* 	Los cambios en las preferencias y configuraciones deben guardarse de forma independiente para cada perfil.
* 	Opción para volver al perfil principal o al anterior con facilidad.

>La inclusión de la Historia de Usuario 5: es base en la necesidad de ofrecer a los usuarios una experiencia personalizada, permitiéndoles gestionar múltiples perfiles dentro de una misma cuenta. Esta funcionalidad es esencial para mantener el interés y la satisfacción del usuario. Los criterios de aceptación garantizan que los usuarios puedan seleccionar fácilmente su perfil desde la pantalla principal, visualizar los perfiles disponibles, y agregar, editar o eliminar perfiles desde la configuración. Además, se proporcionará una confirmación visual al cambiar de perfil, con carga rápida de datos específicos y notificaciones de error en caso de problemas. Las preferencias y configuraciones se guardarán de forma independiente para cada perfil, reforzando la personalización y aumentando la lealtad del usuario hacia la plataforma

Historia de Usuario 6: Añadir un nuevo contenido

Como administrador de la aplicación,

me gustaría poder añadir un nuevo contenido multimedia,

para que esté disponible para los usuarios en la plataforma.

Criterios de Aceptación:

* 	Opción de crear un nuevo contenido mediante una solicitud ala base de datos
* 	Rellenar un formulario
* 	Notificación clara de éxito tras la creación del contenido (código 201).
* 	Validación de los datos proporcionados y manejo de errores adecuado (código 400 para solicitudes incorrectas).

>La inclusión de la Historia de Usuario 6: en la plataforma de streaming responde a la necesidad del administrador de actualizar el catálogo, asegurando que los usuarios accedan a un contenido diverso y atractivo. Para ello, se permitirá la creación de nuevos contenidos mediante una solicitud a la base de datos y un formulario de ingreso de datos. Se notificará al administrador con un mensaje de éxito tras la creación, y se llevará a cabo una validación de los datos ingresados, manejando errores adecuadamente, lo que garantiza un proceso ágil y seguro.

Historia de Usuario 7 : Ver todos los contenidos

Como usuario registrado,

me gustaría poder ver una lista de todos los tipos de contenidos multimedia disponibles,

para elegir lo que quiero consumir.

Criterios de Aceptación:

* 	Acceso a la lista de contenidos mediante un  clik a una seccion todos.
* 	La lista debe incluir información básica de cada contenido, como título, tipo y duración.
* 	La respuesta debe estar en formato JSON.
* 	Se debe mostrar una imagen del producto y titulo al usuario
* 	Notificación clara en caso de error al obtener la lista (por ejemplo, si hay un error del servidor).

>La inclusión de la Historia de Usuario 6: en la plataforma de streaming responde a la necesidad del administrador de actualizar el catálogo, asegurando que los usuarios accedan a un contenido diverso y atractivo. Para ello, se permitirá la creación de nuevos contenidos mediante una solicitud a la base de datos y un formulario de ingreso de datos. Se notificará al administrador con un mensaje de éxito tras la creación, y se llevará a cabo una validación de los datos ingresados, manejando errores adecuadamente, lo que garantiza un proceso ágil y seguro

Historia de Usuario 8 : Ver un contenido específico

Como usuario registrado,

me gustaría poder ver los  contenido específico por su genero o tipo o palabras clave com su titulo,

para ver el producto (serie o pelicula o ducumental).

Criterios de Aceptación:

* 	El usuario puede acceder a los detalles del contenido al hacer clic en el título.
* 	Se muestra información como título, género, sinopsis y duración.
* 	El usuario puede filtrar contenidos por género o tipo.
* 	Es fácil regresar a la lista de contenidos desde la página de detalles.
* 	Se muestra un mensaje si el contenido no se encuentra

>La inclusión de la Historia de Usuario 8: se fundamenta en la necesidad de los usuarios registrados de acceder fácilmente a la información detallada sobre películas, series o documentales que les interesen. Al hacer clic en un título, los usuarios podrán visualizar información relevante como el título, género, sinopsis y duración del contenido, lo que enriquecerá su experiencia. También se permitirá filtrar contenidos por género o tipo, facilitando la búsqueda. Además, se garantiza una navegación sencilla al poder regresar fácilmente a la lista de contenidos y se mostrará un mensaje claro si el contenido no se encuentra, asegurando así una experiencia de usuario fluida y eficiente.

Historia de Usuario 9: Actualizar un contenido

Como administrador de la aplicación,

me gustaría poder actualizar la información de un contenido existente,

para asegurar que los datos sean precisos y estén al día.

Criterios de Aceptación:

* 	Opción de actualizar un contenido mediante una solicitud ala base da daro.
* 	La solicitud debe incluir los nuevos datos en formulario.
* 	Notificación clara de éxito o fallo tras intentar actualizar el contenido .
* 	Validación de los datos proporcionados.

>La decisión de incluir la Historia de Usuario 9: aparece necesidad del administrador de mantener la precisión y actualidad de la información sobre los contenidos disponibles. Esto es fundamental para asegurar que los usuarios tengan acceso a datos confiables y relevantes. Los criterios de aceptación aseguran que el administrador pueda realizar la actualización de contenido de manera efectiva, incluyendo la opción de enviar una solicitud a la base de datos con un formulario que contenga los nuevos datos, junto con una validación de los datos proporcionados, lo que garantiza un proceso transparente y eficaz.

Historia de Usuario 10: Selección de Métodos de Pago

Como usuario,

me gustaría poder seleccionar entre diferentes métodos de pago al suscribirme,

para elegir la opción que mejor me convenga.

Criterios de Aceptación:

* 	Opción para seleccionar entre múltiples métodos de pago (tarjeta de crédito, débito, PayPal, etc.).
* 	Proceso de entrada de información de pago que garantice la seguridad de los datos del usuario, utilizando cifrado y cumplimiento de normativas.
* 	Confirmación visual de que el método de pago ha sido agregado correctamente, mostrando un resumen de la información.
* 	Opción para guardar métodos de pago para futuras suscripciones o renovaciones, con posibilidad de editar o eliminar.
* 	Notificación clara sobre la expiración o problemas con el método de pago seleccionado, incluyendo alertas antes de que expire.
* 	Opción para cambiar o eliminar métodos de pago en cualquier momento desde la configuración de la cuenta.
* 	Información visible sobre cualquier tarifa asociada con el método de pago elegido, con claridad sobre los costos adicionales.

>La decisión de incluir la Historia de Usuario 10 : surge de la necesidad de ofrecer a los usuarios flexibilidad y conveniencia al suscribirse. Permitir la selección entre múltiples métodos de pago es fundamental para satisfacer las preferencias de los usuarios y fomentar su lealtad. Los criterios de aceptación garantizan una experiencia segura y eficiente en la gestión de pagos, incluyendo un proceso que asegura la protección de los datos mediante cifrado y cumplimiento normativo

Historia de Usuario 11 : Cancelación o Pausa de Suscripción

Como usuario suscrito,

me gustaría poder cancelar o pausar mi suscripción en cualquier momento,

para tener control total sobre mis pagos y el estado de mi cuenta.

Criterios de Aceptación:

* 	Opción para cancelar la suscripción desde la configuración de la cuenta, con un aviso claro de la acción.
* 	Opción para pausar la suscripción por un período definido, con la opción de reactivarla automáticamente o manualmente al finalizar el periodo de pausa.
* 	Notificación visual que confirme la cancelación o pausa de la suscripción, proporcionando detalles sobre el estado.
* 	Confirmación de la fecha de finalización de la suscripción activa antes de la cancelación, con información sobre el acceso hasta esa fecha.
* 	Notificaciones sobre el estado de la suscripción pausada o cancelada, incluyendo recordatorios para reactivar antes de la fecha límite.
* 	Posibilidad de reanudar la suscripción sin perder la información de perfil ni el historial de visualización, garantizando una experiencia continua al volver.

>La decisión de incluir la Historia de Usuario 11 en la plataforma de streaming responde a la necesidad de otorgar a los usuarios control total sobre sus pagos y el estado de su cuenta. Facilitar la opción de cancelar o pausar la suscripción en cualquier momento es esencial para fomentar la satisfacción y la lealtad del usuario. Los criterios de aceptación aseguran una experiencia transparente y fácil de usar, incluyendo notificaciones claras sobre la cancelación o pausa de la suscripción, así como confirmaciones sobre el estado y fecha de finalización.

Historia de Usuario 12: Visualización de Contenido

Como usuario,

me gustaría poder visualizar el contenido de forma sencilla y fácil de comprender,

para navegar y seleccionar lo que deseo ver sin complicaciones.

Criterios de Aceptación:

* 	Interfaz de usuario intuitiva y atractiva, similar a la de Netflix.
* 	Presentación de contenido en forma de tarjetas, mostrando el título, la imagen y la duración.
* 	Opción de filtrar contenido por género, popularidad y recomendaciones.
* 	Acceso rápido a los detalles del contenido al hacer clic en la tarjeta.
* 	Visualización de un resumen o sinopsis al seleccionar un contenido.
* 	Funcionalidad de búsqueda eficiente para encontrar rápidamente títulos específicos.
* 	Opción para marcar contenido como "me gusta" o añadir a la lista de deseos desde la vista principal.

>La decisión de incluir la Historia de Usuario 12 se basa en la necesidad de ofrecer a los usuarios una experiencia de navegación intuitiva y atractiva para acceder al contenido de manera sencilla. Una interfaz intuitiva , junto con la presentación del contenido en tarjetas, facilita la identificación y selección de títulos. Los criterios de aceptación aseguran que los usuarios puedan filtrar contenido por género y popularidad, acceder rápidamente a detalles, y utilizar una búsqueda eficiente para encontrar títulos específicos

***

## Relaciones entre requisitos
![image](https://github.com/user-attachments/assets/a0022411-1620-4ed4-a3b1-27d435c15213)
> la relación entre los requisitos en épicos y las historias de usuario está fundamentada en la creación de un entorno que prioriza la usabilidad, la seguridad y la flexibilidad, asegurando así que tanto usuarios como administradores puedan interactuar con la plataforma de manera efectiva y satisfactoria.

>La estructura de épicos y sus respectivas historias.: El Épico 1: Gestión de Recursos se centra en las funcionalidades relacionadas con las cuentas de usuario, abarcando historias como UH 1 , UH 2, UH 3 , UH 4 y UH 5 . Estas historias son fundamentales para establecer un entorno seguro y accesible, garantizando la satisfacción del usuario y fomentando la lealtad, mientras que la capacidad del administrador para gestionar la información permite un control más eficaz.

>El Épico 2: Gestión de Pagos incluye las historias UH 10 y UH 11 abordan las necesidades de los usuarios en términos de flexibilidad y control financiero. Esto contribuye a una experiencia positiva y genera confianza en la plataforma. Por otro lado, el Épico 3: Gestión de Contenidos agrupa las historias UH 6, UH 9, UH, UH 8 y UH 12 , garantizando que los usuarios tengan acceso a un catálogo atractivo y actualizado. En conjunto, estas relaciones forman un sistema cohesivo que mejora la experiencia general del usuario y asegura la eficacia en la gestión de la plataforma. .

***
## Calculo Esfuerzo del Equipo
![image](https://github.com/user-attachments/assets/db24f841-97f5-4aad-a051-361df7e74c95)
>El cálculo del esfuerzo del equipo se basa en un análisis detallado de mi disponibilidad de tiempo. Diariamente, inicio mis actividades a las 8:30 AM y concluyo a las 8:00 PM, lo que me brinda un total de 11.5 horas. De este tiempo, resto las horas dedicadas a otras materias y proyectos, así como 0.5 horas para actividades personales. También se deducen 4 horas destinadas a mis roles en las actividades de Scrum. Este análisis me permite determinar que tengo aproximadamente 3 horas diarias disponibles para el proyecto. Multiplicando este tiempo por 5, que es la duración de un sprint en mi proyecto, se obtiene un total de 15 horas de esfuerzo por sprint. Este enfoque garantiza un tiempo adecuado para realizar cada actividad y gestionar eficientemente mis responsabilidades académicas.



