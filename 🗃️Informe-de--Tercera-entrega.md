# 👤 Gestión del Equipo GA02 en los Sprints

***

## Gestión de Configuración, Integración Continua y Flujo de Trabajo Ágil con GIT, Jira, GitHub y Visual Studio Code

Este informe describe cómo gestionar la configuración, integrar herramientas de control de versiones distribuidas como GIT y emplear una herramienta de integración continua en el desarrollo de un proyecto utilizando la metodología Scrum. También se detalla cómo estas herramientas se integran con el entorno de desarrollo integrado (IDE) Visual Studio Code, optimizando el flujo de trabajo.

El proyecto descrito fue desarrollado por un único integrante, Jesús Santiago Velasco, y sigue un proceso ágil estructurado, basado en la metodología Scrum.

### Informe sobre la Implementación de la Metodología Scrum en la Gestión de Sprints
 
1. Sesiones de Planning Grooming
Durante estas sesiones:

* Identificación de mejoras: Se analizan las revisiones del sprint (Sprint Reviews) anterior para detectar áreas de mejora.
* Definición de Historias de Usuario (HU): Se detalla completamente cada Historia de Usuario, dividiéndola en subtareas específicas.
* Evaluación de viabilidad: Se identifican los elementos posibles de realizar durante el sprint, considerando los recursos disponibles.

2. Sprint Planning

* Se valida si las Historias de Usuario y sus subtareas son viables en tiempo y esfuerzo.
* En caso de no ser posible completarlas adecuadamente, se reajusta el alcance del sprint eliminando o priorizando tareas.
* Las decisiones se documentan en ProjectLibre para planificación previa.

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

### Gestión del Desarrollo con GIT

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

### Uso de Herramientas de Integración Continua


1. Jira
* Seguimiento de Tareas:
`* Se integra Jira con el IDE Visual Studio Code mediante su extensión oficial.`
`* Esta integración permite:`
`* Acceder a las tareas del sprint directamente desde el entorno de desarrollo.`
`* Iniciar y finalizar tareas sin necesidad de abrir Jira por separado.`
`* Registrar el tiempo invertido en cada tarea.`
`* Relación con GIT:`
`* Cada commit realizado en el código se vincula automáticamente con su respectiva tarea en Jira, asegurando trazabilidad`.
2. GitHub
Control de Versiones:
El repositorio de GitHub está enlazado con Jira, permitiendo que:
Los cambios en el código se registren en la plataforma de gestión de tareas.
Cada tarea en Jira refleje el estado del código correspondiente.
Integración con Visual Studio Code:
Visual Studio Code, mediante la extensión de GitHub, permite gestionar los repositorios y ramas directamente desde el IDE.

