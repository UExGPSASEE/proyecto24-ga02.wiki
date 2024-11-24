# 👤 Gestión del Equipo GA02 en los Sprints

***

## 👨🏼‍💻 Gestión de Configuración, Integración Continua y Flujo de Trabajo Ágil con GIT, Jira, GitHub y Visual Studio Code

Este informe describe cómo se gestiono la configuración, integración de las  herramientas de control de versiones distribuidas como GIT y emplear una herramienta de integración continua en el desarrollo de un proyecto utilizando la metodología Scrum. También se detalla cómo estas herramientas se integran con el entorno de desarrollo integrado (IDE) Visual Studio Code, optimizando el flujo de trabajo.

El proyecto descrito fue desarrollado por un único integrante, Jesús Santiago Velasco, y sigue un proceso ágil estructurado, basado en la metodología Scrum.

### 🔁Informe sobre la Implementación de la Metodología Scrum en la Gestión de Sprints
 
1. Sesiones de Planning Grooming
Durante estas sesiones:

* Identificación de mejoras: Se analizan las revisiones del sprint (Sprint Reviews) anterior para detectar áreas de mejora.
* Definición de Historias de Usuario (HU): Se detalla completamente cada Historia de Usuario, dividiéndola en subtareas específicas.
* Evaluación de viabilidad: Se identifican los elementos posibles de realizar durante el sprint, considerando los recursos disponibles.

2. Sprint Planning

* Se valida si las Historias de Usuario y sus subtareas son viables en tiempo y esfuerzo.
* En caso de no ser posible completarlas adecuadamente, se reajusta el alcance del sprint eliminando o priorizando tareas.
* Las decisiones y planificación del sprint se documentan en ProjectLibre para que luego se pase en jira.

3. Revisión y Confirmación

* Las tareas planificadas son revisadas por el equipo (en este caso, un único integrante).
* Se realizan las correcciones necesarias antes de trasladarlas al sistema de seguimiento de tareas en Jira.
* Cada Historia de Usuario se asigna con subtareas específicas y responsables.

4.Sprints Retrospective Y Review 

* Revisión al finalizar cada Sprint
Al finalizar cada Sprint, el equipo evaluó si se cumplieron los objetivos planteados. Se identificaron las metas alcanzadas completamente, parcialmente o no alcanzadas, y se analizaron las razones detrás de los resultados obtenidos.
Sprint Review

* Durante los Sprint Reviews
se detallaron los aspectos que no funcionaron correctamente en el Sprint. El equipo discutió posibles soluciones y estrategias para evitar problemas similares en los siguientes Sprints. Además, se presentaron los entregables a los interesados para recibir su retroalimentación y ajustar el rumbo del proyecto si fuera necesario.

* Sprint Retrospective
En las Sprint Retrospectives, se revisó si el tiempo estimado para las tareas fue adecuado. Esto permitió ajustar las estimaciones para futuros Sprints, mejorando la precisión y optimizando la planificación. También se reflexionó sobre las dinámicas del equipo y las herramientas utilizadas, buscando formas de mejorar la colaboración y la eficiencia.

***

### 📁Gestión del Desarrollo con GIT

1. Organización del Repositorio

  Creación del Repositorio:
 * Se inicia con un repositorio en GitHub dedicado a la API que corresponde a las Historias de Usuario de este sprint.
 * La rama principal (main) es creada inicialmente, pero permanece inactiva hasta el final del desarrollo.

  Rama Develop:
 * Se crea una rama secundaria (develop) que centraliza los merges de todas las Historias de Usuario.

  Ramas de Historias de Usuario:
 * Cada Historia de Usuario tiene su propia rama que parte de la rama develop.
 * A su vez, estas ramas pueden tener sub-ramas para el desarrollo de sus subtare

2. Flujo de Trabajo

 * Desarrollo de subtareas en ramas específicas.
 * Cada rama realiza un commit squash para consolidar los cambios antes del merge a su rama de Historia de Usuario.
 * Una vez completadas todas las subtareas, la rama de la Historia de Usuario se fusiona con la rama develop.
 * Cuando todas las Historias de Usuario están completas, se realiza un merge de develop hacia main, indicando que el desarrollo de la API     ha finalizado.

***

### ⚙️Uso de Herramientas de Integración Continua

1. Jira Seguimiento de Tareas:

* Se integra Jira con el IDE Visual Studio Code mediante su extensión oficial.
* Esta integración permite:
* Acceder a las tareas del sprint directamente desde el entorno de desarrollo.
* Iniciar y finalizar tareas sin necesidad de abrir Jira por separado.
* Registrar el tiempo invertido en cada tarea.
* Relación con GIT:
* Cada commit realizado en el código se vincula automáticamente con su respectiva tarea en Jira, asegurando trazabilidad.

2. GitHub Control de Versiones:


* El repositorio de GitHub está enlazado con Jira, permitiendo que:
* Los cambios en el código se registren en la plataforma de gestión de tareas.
* Cada tarea en Jira refleje el estado del código correspondiente.
* Integración con Visual Studio Code:
* Visual Studio Code, mediante la extensión de GitHub, permite gestionar los repositorios y ramas directamente desde el IDE.

3. GitHub Actions:

* Cada repositorio incluye configuraciones de GitHub Actions para integrar pruebas automatizadas como parte del flujo de trabajo.
* Por cada push realizado al repositorio:
* Se ejecutan automáticamente pruebas predefinidas para validar la funcionalidad y estabilidad del código.
* Los resultados de las pruebas se registran en el historial del repositorio, brindando retroalimentación inmediata sobre el estado del desarrollo.

`Imagenes que en todos los repositorio se realiza Un test cada vez que se hacia push `

<img width="1703" alt="image" src="https://github.com/user-attachments/assets/fd821905-aa8a-44cf-b9c8-b97109c4d4bb">

<img width="1667" alt="image" src="https://github.com/user-attachments/assets/734f2ece-37f6-4a52-a1ef-d9275ed19384">

<img width="1704" alt="image" src="https://github.com/user-attachments/assets/d322d569-2679-4eb0-a571-93288195b8f4">

<img width="1710" alt="image" src="https://github.com/user-attachments/assets/5a6ed064-d78f-4660-8833-bb64e4069962">

***

### 🔃Flujo de Trabajo en Visual Studio Code


1.Integración de Extensiones:
Se utilizan las extensiones de:
* Jira: Para sincronizar tareas y registrar tiempo.
* GitHub: Para gestionar repositorios y realizar pull requests desde el IDE.

2.Desarrollo de Tareas:
* Se selecciona una tarea en Jira directamente desde Visual Studio Code.
* Se crea una rama para dicha tarea o subtarea.
* Se realiza el desarrollo necesario, seguido de pruebas locales.

3.Confirmación de Cambios:
* Se realiza un commit de los cambios, asegurando incluir un mensaje descriptivo vinculado a la tarea correspondiente en Jira.
* El merge de ramas sigue el flujo previamente establecido.

4.Seguimiento de Progreso:
* Jira registra automáticamente los cambios realizados en el repositorio de GitHub, indicando qué tareas se completaron y en qué rama se desarrollaron. 


***

## 🗂️ Documentación de Los Sprints 

>Presione para que Lo lleve ala documentación de cada sprint 

### [1️⃣ Primer Sprint ](https://github.com/UExGPSASEE/proyecto24-ga02/wiki/📂-Primer-Sprint-Creación-de-Usuario)

### [2️⃣ Segundo Sprint ](https://github.com/UExGPSASEE/proyecto24-ga02/wiki/📂-Segundo-Sprint-Funcionalidad-de-Gestion)

### [3️⃣ Tercer Sprint ](https://github.com/UExGPSASEE/proyecto24-ga02/wiki/📂-Tercer-Sprint-Pagos-e-Contenido)

### [4️⃣ Cuarto Sprint ](https://github.com/UExGPSASEE/proyecto24-ga02/wiki/📂-Cuarto-Sprint-Experiencia-de-Usuario)


***


## 📊 Informes generales de los sprints en jira 

### Diagrama de flujo acumulado

Qué es
Muestra los estados de las incidencias con el tiempo. Esto te ayuda a identificar cuellos de botella potenciales que tienen que investigarse.

<img width="1451" alt="image" src="https://github.com/user-attachments/assets/2f6ab9ff-d4b5-4ef7-81e6-dec9fed2806d">


## 🤝 Conclusión

La realización de esta práctica de desarrollo me permitió comprender profundamente el flujo de trabajo del modelo Scrum y su enfoque en la gestión de sprints. Aunque considero que es un modelo ágil y eficiente para el desarrollo de software, también me ayudó a reflexionar sobre algunas de sus limitaciones cuando no se aplica correctamente. Por ejemplo, puedo entender por qué ciertos problemas actuales en software, como videojuegos lanzados con errores graves en el código (por ejemplo, Cyberpunk 2077 en su estreno), o aplicaciones móviles con fallos recurrentes, pueden estar relacionados con el ritmo acelerado de desarrollo en modelos ágiles. Aunque estos modelos permiten entregar productos rápidamente, a veces lo hacen a costa de la calidad y refinamiento necesarios. Esto no significa que el modelo sea defectuoso, sino que la falta de tiempo para corregir errores o pulir detalles puede ser un desafío cuando se prioriza la velocidad de entrega sobre la perfección.

Además, esta práctica reforzó una lección clave: la mejor manera de aprender es "aprender en el camino". Al combinar teoría y práctica simultáneamente, logré interiorizar conceptos de manera más efectiva que en métodos tradicionales de enseñanza, donde primero se imparte la teoría y luego se aplica, lo cual considero un enfoque más anticuado. Me permitió experimentar los problemas reales que surgen durante el desarrollo, algo que las lecciones teóricas no siempre pueden transmitir. Esta experiencia no solo mejoró mi entendimiento técnico, sino también mi habilidad para adaptarme y resolver problemas de manera proactiva. Estoy agradecido por esta oportunidad y creo firmemente que este tipo de aprendizaje práctico tiene un impacto mucho mayor en el desarrollo profesional. ¡