***

# 💡 Definición de la Idea/Producto a Desarrollar

##  Netflix

### Actas de Reunion 

[Realiza click aquí para ir alas Actas de reunión ](https://github.com/UExGPSASEE/proyecto24-ga02/wiki/Actas-de-las-reuniones)


### Links de La planificación de Proyect Libre en drive 

[Planificación por Sprint ](https://drive.google.com/file/d/17jcsw_vIDOofGA4AM3mep1zkgnP8hZSO/view?usp=drive_link )

[Planificación por Epicas ](https://drive.google.com/file/d/17jcsw_vIDOofGA4AM3mep1zkgnP8hZSO/view?usp=drive_link )

### Objetivo: 
Proporcionar una experiencia de usuario optimizada, permitiendo el acceso a series, películas y documentales en cualquier dispositivo con conexión a internet.

### Público objetivo: 

Personas de entre 18 y 68 años interesadas en contenido multimedia.

## Motivación de La Idea: 

La creación de una plataforma de streaming como Netflix responde a la creciente demanda de acceso inmediato y flexible a contenido audiovisual en la era digital. Los usuarios valoran la conveniencia del streaming por encima de los métodos tradicionales, lo que impulsa el desarrollo de una solución que ofrezca una extensa selección de películas, series y documentales, accesibles en cualquier momento y lugar. Netflix busca satisfacer estas necesidades ofreciendo una experiencia de entretenimiento accesible, moderna y ajustada a los hábitos de consumo de un público amplio.

Para destacar en un mercado competitivo, Netflix se enfoca en mejorar la experiencia del usuario mediante recomendaciones personalizadas basadas en hábitos de visualización y una interfaz intuitiva que facilita la navegación y búsqueda de contenido relevante. La plataforma está diseñada para adaptarse rápidamente a las tendencias emergentes, garantizando escalabilidad y flexibilidad en un entorno de consumo en constante evolución. Además, Netflix se asegura de mantener una experiencia homogénea y de alta calidad en todos los dispositivos, integrándose sin problemas en smartphones, tablets, televisores y computadoras, para cumplir las expectativas de una audiencia diversa que busca entretenimiento digital accesible y personalizado.


# 📦 Definición de los Requisitos (HU)

***

### Historias de Usuario:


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

## 🤝 Relaciones entre requisitos

###  diagrama de las relaciones entre requisitos

![image](https://github.com/user-attachments/assets/2c2c38de-090d-4c27-8978-17ef5f10206b)



la relación entre los requisitos en épicos y las historias de usuario está fundamentada en la creación de un entorno que prioriza la usabilidad, la seguridad y la flexibilidad, asegurando así que tanto usuarios como administradores puedan interactuar con la plataforma de manera efectiva y satisfactoria.


| Épico              | Área                 | ID    | Historia de Usuario                                                                                                 |
|--------------------|----------------------|-------|---------------------------------------------------------------------------------------------------------------------|
| **EP 1**            | GESTIÓN DE RECURSOS   | UH 1  | Como usuario nuevo, me gustaría poder crear una cuenta utilizando mi correo electrónico o redes sociales, para acceder al contenido. |
|                    |                      | UH 2  | Como usuario registrado, me gustaría poder iniciar sesión fácilmente para acceder al contenido.                      |
|                    |                      | UH 4  | Como administrador de la aplicación, me gustaría poder obtener una lista de todos los usuarios registrados en el sistema, para gestionar la información. |
|                    |                      | UH 5  | Como usuario, me gustaría poder cambiar entre diferentes perfiles fácilmente, para tener una experiencia personalizada según el perfil seleccionado. |
|                    |                      | UH 3  | Como usuario registrado, me gustaría poder eliminar mi cuenta del sistema, para asegurarme de que mis datos personales ya no estén almacenados. |
| **EP 2**            | GESTIÓN DE PAGOS      | UH 10 | Como usuario, me gustaría poder seleccionar entre diferentes métodos de pago al suscribirme, para elegir la opción que mejor me convenga. |
|                    |                      | UH 11 | Como usuario suscrito, me gustaría poder cancelar o pausar mi suscripción en cualquier momento, para tener control total sobre mis pagos y mi cuenta. |
| **EP 3**            | GESTIÓN DE CONTENIDOS | UH 6  | Como administrador de la aplicación, me gustaría poder añadir un nuevo contenido multimedia, para que esté disponible para los usuarios en la plataforma. |
|                    |                      | UH 9  | Como administrador de la aplicación, me gustaría poder actualizar la información de un contenido existente, para asegurar que los datos sean precisos. |
|                    |                      | UH 7  | Como usuario registrado, me gustaría poder ver una lista de todos los tipos de contenidos multimedia disponibles, para elegir lo que quiero consumir. |
|                    |                      | UH 8  | Como usuario registrado, me gustaría poder ver el contenido específico por su género o tipo o palabras clave con su título, para ver el producto. |
|                    |                      | UH 12 | Como usuario, me gustaría poder visualizar el contenido de forma sencilla y fácil de comprender, para navegar y seleccionar lo que deseo ver sin complicaciones. |





La estructura de épicos y sus respectivas historias.: El Épico 1: Gestión de Recursos se centra en las funcionalidades relacionadas con las cuentas de usuario, abarcando historias como UH 1 , UH 2, UH 3 , UH 4 y UH 5 . Estas historias son fundamentales para establecer un entorno seguro y accesible, garantizando la satisfacción del usuario y fomentando la lealtad, mientras que la capacidad del administrador para gestionar la información permite un control más eficaz.

El Épico 2: Gestión de Pagos incluye las historias UH 10 y UH 11 abordan las necesidades de los usuarios en términos de flexibilidad y control financiero. Esto contribuye a una experiencia positiva y genera confianza en la plataforma. Por otro lado, el Épico 3: Gestión de Contenidos agrupa las historias UH 6, UH 9, UH, UH 8 y UH 12 , garantizando que los usuarios tengan acceso a un catálogo atractivo y actualizado. En conjunto, estas relaciones forman un sistema cohesivo que mejora la experiencia general del usuario y asegura la eficacia en la gestión de la plataforma.

***

## ⏳ Priorización y Estimación de Requerimientos

| **Épico**           | **Área**             | **ID**  | **Historia de Usuario**                                                                                                | **Estimado (horas-esfuerzo)** | **Prioridad** | **Escala de estimación (Planning Poker)** | **Justificación de la estimación**                                                                                                                                         |
|---------------------|---------------------|--------|------------------------------------------------------------------------------------------------------------------------|-------------------------------|---------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **EP 1**            | GESTIÓN DE USUARIOS  | **UH 1** | Como usuario nuevo, me gustaría poder crear una cuenta utilizando mi correo electrónico o redes sociales, para acceder al contenido. | 8                             | 1             | 8                                          | Complejidad alta debido a integraciones con redes sociales y validaciones necesarias. Es esencial para el negocio.                                                         |
|                     |                     | **UH 2** | Como usuario registrado, me gustaría poder iniciar sesión fácilmente para acceder al contenido.                         | 3                             | 2             | 5                                          | Baja complejidad (autenticación estándar). Prioridad alta, ya que es esencial para el flujo del usuario.                                                                    |
|                     |                     | **UH 4** | Como administrador de la aplicación, me gustaría poder obtener una lista de todos los usuarios registrados en el sistema, para gestionar la información. | 5                             | 3             | 5                                          | Moderada complejidad, requiere acceder a la base de datos y generar informes.                                                                                               |
|                     |                     | **UH 5** | Como usuario, me gustaría poder cambiar entre diferentes perfiles fácilmente, para tener una experiencia personalizada según el perfil seleccionado. | 7                             | 4             | 13                                         | Complejidad moderada-alta por el manejo de múltiples perfiles por cuenta. Mejora la experiencia del usuario.                                                                |
|                     |                     | **UH 3** | Como usuario registrado, me gustaría poder eliminar mi cuenta del sistema, para asegurarme de que mis datos personales ya no estén almacenados. | 2.5                           | 5             | 3                                          | Baja complejidad, implica eliminación de datos en la base de datos y notificaciones.                                                                                        |
| **EP 2**            | GESTIÓN DE PAGOS     | **UH 10** | Como usuario, me gustaría poder seleccionar entre diferentes métodos de pago al suscribirme, para elegir la opción que mejor me convenga. | 4                             | 6             | 3                                          | Complejidad moderada por las integraciones con sistemas de pago externos. Es crítico para generar ingresos.                                                                 |
|                     |                     | **UH 11** | Como usuario suscrito, me gustaría poder cancelar o pausar mi suscripción en cualquier momento, para tener control total sobre mis pagos y mi cuenta. | 5                             | 7             | 5                                          | Complejidad media por la necesidad de manejar el estado de las suscripciones y la interacción con la API de pagos.                                                          |
| **EP 3**            | GESTIÓN DE CONTENIDOS| **UH 6** | Como administrador de la aplicación, me gustaría poder añadir un nuevo contenido multimedia, para que esté disponible para los usuarios en la plataforma. | 5                             | 8             | 5                                          | Moderada complejidad debido a la integración con la base de datos de contenidos. Depende de la gestión de usuarios y pagos.                                                  |
|                     |                     | **UH 9** | Como administrador de la aplicación, me gustaría poder actualizar la información de un contenido existente, para asegurar que los datos sean precisos. | 2                             | 9             | 2                                          | Baja complejidad, solo implica edición de registros en la base de datos.                                                                                                   |
|                     |                     | **UH 7** | Como usuario registrado, me gustaría poder ver una lista de todos los tipos de contenidos multimedia disponibles, para elegir lo que quiero consumir. | 5                             | 10            | 5                                          | Complejidad media por la interacción con la base de datos y API de búsqueda.                                                                                                |
|                     |                     | **UH 8** | Como usuario registrado, me gustaría poder ver el contenido específico por su género o tipo o palabras clave con su título, para ver el producto. | 5                             | 11            | 3                                          | Moderada complejidad por la implementación de filtros avanzados.                                                                                                           |
|                     |                     | **UH 12** | Como usuario, me gustaría poder visualizar el contenido de forma sencilla y fácil de comprender, para navegar y seleccionar lo que deseo ver sin complicaciones. | 6                             | 12            | 5                                          | Moderada complejidad, requiere diseño de interfaz intuitiva y fácil navegación, optimizada para mejorar la experiencia del usuario.                                          |
| **Total**           | **Horas esfuerzo**   |        |                                                                                                                        | **57.5**                      |               |                                              |                                                                                                                                                                             |

***

## Justificación de la estimación de los requisitos

Para justificar la estimación de los requisitos, desglosamos más claramente los criterios utilizados para priorizar y estimar el esfuerzo de cada historia de usuario, relacionando valor para el negocio, dependencias técnicas, complejidad técnica y valor para el usuario. Cada uno de estos factores fue clave para definir tanto la prioridad como la cantidad de horas estimadas.

### 1. Valor para el negocio
>El objetivo principal de la plataforma es captar usuarios y generar ingresos a través de suscripciones. Por lo tanto, las funcionalidades relacionadas con el registro de usuarios, la gestión de cuentas y la realización de pagos son esenciales. Estas funcionalidades forman la base del flujo de trabajo de la plataforma, siendo imprescindibles para su éxito comercial. Sin estos elementos fundamentales, el modelo de negocio no podría sostenerse, ya que no habría usuarios ni ingresos.

> * Ejemplo: UH 1 (Crear cuenta). La historia de usuario que permite a los usuarios crear una cuenta es una puerta de entrada esencial. Sin esta funcionalidad, los usuarios no podrían interactuar con la plataforma, lo que hace imposible que puedan consumir contenidos o suscribirse a los servicios. Debido a su importancia estratégica, tiene alta prioridad y una estimación de 8 horas debido a la complejidad de las integraciones con redes sociales y validaciones.

>Otras funcionalidades, como el método de pago (UH 10), también son críticas para asegurar que los usuarios puedan pagar y activar sus suscripciones, lo cual es clave para asegurar ingresos.

> * Ejemplo: UH 10 (Selección de método de pago). Aunque la complejidad técnica de esta historia es menor que la creación de cuentas, es esencial para generar ingresos. Se estimaron 4 horas por la necesidad de integrarse con sistemas de pago de terceros.


### 2. Dependencias técnicas

>Se consideraron cuidadosamente las interdependencias entre las historias de usuario. Algunas funcionalidades no pueden implementarse antes de que otras estén completadas. Esto influye en la secuencia de desarrollo, ya que las dependencias técnicas dictan qué historias deben completarse primero.

> * Ejemplo: EP 3 (Gestión de contenido). Antes de que los administradores puedan gestionar el contenido multimedia en la plataforma, se requiere que los usuarios estén registrados y se hayan implementado los métodos de pago (EP 1 y EP 2). Si no hay usuarios en el sistema ni formas de pago, la gestión del contenido no tiene sentido. Esta dependencia técnica significa que las historias relacionadas con usuarios y pagos deben completarse primero.

>Por esta razón, la historia UH 6 (Añadir contenido multimedia) se priorizó después de la implementación de los módulos de usuarios y pagos, con una estimación de 5 horas debido a las integraciones necesarias con las bases de datos de contenido.

### 3. Complejidad técnica (Planning Poker)

>Se empleó la técnica de Planning Poker para evaluar la complejidad y el esfuerzo necesario para implementar cada historia de usuario. Este proceso colaborativo involucró a todos los miembros del equipo, quienes aportaron sus perspectivas sobre las tareas y la lógica subyacente de cada funcionalidad. Se consideraron varios factores:

>Número de integraciones necesarias con APIs o bases de datos.
Lógica interna de la aplicación.
Pruebas necesarias para asegurar la funcionalidad y estabilidad.
Cada historia fue evaluada individualmente y se acordó el esfuerzo en horas. Historias más simples recibieron estimaciones de 2.5 a 3 horas, mientras que las más complejas, como aquellas que implican múltiples integraciones o lógica de negocio intrincada, fueron estimadas entre 7 y 8 horas.

> * Ejemplo: UH 5 (Cambio de perfil). Esta historia requiere implementar la funcionalidad de gestionar múltiples perfiles por cuenta, lo que implica configuraciones personalizadas, autentificación y manejo de estados de usuario. Dada la complejidad de manejar varios perfiles en una misma cuenta, la historia se estimó en 7 horas.

>Por otro lado, historias más simples, como UH 3 (Eliminar cuenta), solo implican la eliminación de datos y notificaciones, lo que llevó a una estimación de 2.5 horas.

### 4. Valor para el usuario

>Se dio prioridad a las funcionalidades que mejoran directamente la experiencia del usuario, una vez que se cubrieron los elementos críticos (usuarios y pagos). Esto incluye características como la personalización de perfiles, la búsqueda avanzada de contenido, y la visualización optimizada de los mismos. Estas funcionalidades son clave para mejorar la satisfacción y retención de usuarios a largo plazo.

> * Ejemplo: UH 8 (Búsqueda avanzada). Esta historia fue priorizada después del registro y pago de usuarios, ya que se considera una mejora que facilita la navegación y selección de contenido por parte del usuario. Dado que incluye filtros avanzados como género, palabras clave y categorías, se estimó en 5 horas.

> Asimismo, la personalización de perfiles (UH 5) es una funcionalidad importante para mejorar la experiencia de los usuarios, ya que les permite adaptar la plataforma a sus preferencias personales. Sin embargo, fue priorizada después de las funcionalidades básicas y críticas.

***

## ⚖️ Requisitos Fuera de alcance

No ay ningún requisito fuera de alcance

Esta decisión se fundamenta en que todas las historias de usuario y requisitos han sido seleccionados y priorizados meticulosamente para alinearse con los objetivos del proyecto, que abarcan un período de desarrollo de 4 semanas. Considerando las  horas de esfuerzo semanal del equipo que son 20 , se alcanzarían un total de 60 horas disponibles en esas 4 semanas . Las Horas Totales de los Requisitos se estiman en 57.5 horas, lo que refleja que ay suficientes horas esfuerzo necesario para implementar cada una de las historias de usuario, asegurando así un enfoque equilibrado en la asignación de recursos y tiempo durante el desarrollo.
También se consideró La inclusión de todas las funcionalidades necesarias para el registro, la gestión de cuentas, los métodos de pago y la visualización de contenido garantiza que se aborden todas las áreas críticas del proyecto, sin dejar ningún aspecto importante sin atender. Este enfoque integral favorece un desarrollo eficiente y eficaz, asegurando que cada requisito contribuya al éxito general del proyecto y proporcione una experiencia satisfactoria para los usuarios

***

# 🗂️ Estimación del Proyecto 

## 📈 Viabilidad 

El proyecto "Netflix" tiene una duración estimada 4 semanas. Durante este período, se tiene contemplado un total de 78.5 horas de esfuerzo, distribuidas entre las actividades de desarrollo y las actividades relacionadas con Scrum.

Distribución del tiempo:

* Horas de esfuerzo de desarrollo: 57.5 horas dedicadas específicamente al desarrollo técnico y la implementación de requisitos del proyecto, a cargo de los desarrolladores junior y senior.

* Horas de actividades de Scrum: 21 horas asignadas a las actividades de gestión del proceso Scrum, que incluyen reuniones como Sprint Planning, Sprint Review, y Retrospectivas.

El cumplimiento de estos 30 días permitirá lograr los objetivos propuestos dentro del tiempo y esfuerzo previstos.



### Planificación de los Sprint

El proyecto "Netflix" tiene una planificación detallada que incluye tanto el esfuerzo de desarrollo como las actividades relacionadas con el proceso Scrum. Además de las horas de desarrollo, se asignarán 10 horas al proyecto grooming, que se llevará a cabo antes del inicio de los sprints, para asegurar que las historias de usuario estén bien definidas y preparadas para el desarrollo.

Distribución por sprints con Project Grooming:
Duración de proyecto grooming: 10 horas
Esta fase inicial de grooming se enfocará en la revisión y refinamiento de las historias de usuario, así como la priorización de tareas. Al completarse, el equipo estará preparado para comenzar los sprints de manera eficiente, con todas las tareas alineadas con los objetivos del proyecto.

Número de sprints: 4

Duración de cada sprint: 1 semana

Número máximo de horas por sprint: 21 horas

Distribución por sprints:

1. SPR 1: Creación de Usuario
 Duración: 20 horas
 Requisitos cubiertos: 3
 Descripción: En este primer sprint, el equipo se centrará en la implementación de la creación de cuentas para usuarios nuevos y el inicio de sesión.

2. SPR 2: Funcionalidad de Gestión de Usuario
Duración: 14.5 horas
Requisitos cubiertos: 3
Descripción: En este sprint se abordará la gestión de perfiles de usuario, así como la capacidad de eliminar cuentas y visualizar la lista de usuarios desde el panel de administración.

3. SPR 3: Interpretación de Pagos
Duración: 15 horas
Requisitos cubiertos: 3
Descripción: Este sprint estará centrado en las funcionalidades de pago, donde los usuarios podrán seleccionar métodos de pago, gestionar suscripciones, y cancelarlas o pausarlas según sus necesidades.

4. SPR 4: Creación de Contenido
Duración: 20 horas
Requisitos cubiertos: 3
Descripción: Este sprint cubrirá todo lo relacionado con la carga, actualización y visualización de contenidos multimedia, con filtros avanzados por género, tipo, y palabras clave.

#### IMAGEN DE LA PLANIFICACION EN PROYECT PLANNING POR SPRINTS 
![image](https://github.com/user-attachments/assets/97b78cb5-6512-4e84-9793-9096e497bb90)


### IMAGEN DE LA PLANIFICACION EN PROYECT PLANNING POR EPICAS 
![image](https://github.com/user-attachments/assets/0d44ce95-9aec-462b-8058-d5f8e265c5ba)
![image](https://github.com/user-attachments/assets/74557d65-5b53-4724-8726-b7af7c760533)

## gráficos de aprovechamiento de recursos

Product Owner

![image](https://github.com/user-attachments/assets/b0b008c6-a5c3-4cd7-a815-92d293cfc037)

***
Scrum master

![image](https://github.com/user-attachments/assets/bbe7ca1a-743b-423c-a610-ba03413f2a6c)

***
Programador Senior
![image](https://github.com/user-attachments/assets/3d339b03-8f9c-4bee-8f05-a5362d60adb6)
***
Programador Junior
![image](https://github.com/user-attachments/assets/7b9ae930-ca97-46e3-b95b-153259af637a)
***
"Como se puede observar en las gráficas, las tareas están distribuidas de manera adecuada, evitando la sobrecarga de recursos, en este caso, los trabajadores."

## Calculo del coste del Proyecto 

El costo del proyecto se ha definido únicamente en términos de la mano de obra debido a la limitación de tiempo disponible. Dado que debemos desarrollar todos los aspectos del proyecto desde cero, no fue posible incluir otros costos adicionales en esta fase. Para simplificar el cálculo, hemos centrado la estimación únicamente en el esfuerzo requerido para la ejecución y desarrollo del proyecto.

![image](https://github.com/user-attachments/assets/352ea41d-d025-43e5-92c2-34151a87ef4d)

![image](https://github.com/user-attachments/assets/6849f37b-576c-45e2-bcaa-2f411c015a4c)

al momento de realizar el proyecto tendria un costo estimado de $4,184.00 euros como se ven las siguientes imágenes de proyect libre de los archivos  : 

![image](https://github.com/user-attachments/assets/75c0fd48-7269-47c9-868e-88e9c9c52f7e)


<img width="1023" alt="image" src="https://github.com/user-attachments/assets/e10a1095-2c95-42c2-8fa2-f58c839a1d8a" />

>La definición del costo del proyecto se basó en un análisis exhaustivo de los salarios promedio para roles como Product Owner, Scrum Master, Desarrollador Senior y Desarrollador Junior en Estados Unidos por esta pagina [ link ](https://www.talent.com/es/salary?job=project+manager#:~:text=¿Cuánto%20gana%20un%20Project%20Manager%20en%20Estados%20Unidos%3F&text=El%20salario%20project%20manager%20promedio,perciben%20hasta%20%24136%2C020%20al%20año)., cuyos valores se convirtieron a euros para reflejar un nivel competitivo en el mercado español. Se asignaron tareas específicas a cada rol, considerando su capacidad y especialización, lo que permitió calcular el costo total del proyecto de manera precisa. Esta metodología, respaldada por datos obtenidos de una fuente confiable, asegura un presupuesto claro y realista, garantizando que el proyecto se mantenga dentro de los límites financieros establecidos y cumpla con los objetivos propuestos. Los detalles sobre la asignación de tareas y los costos se pueden verificar en los archivos de ProjectLibre proporcionados.

***