### Proyecto Netflix 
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