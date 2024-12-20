
## 🎯 Objetivo 

Resolver las incidencias identificadas por SonarCloud en las API, abordando los problemas de calidad del código para garantizar un funcionamiento óptimo. Este sprint también incluirá actividades de refactorización para mejorar la legibilidad, eficiencia y mantenimiento del código.

>[Acta de reunión del sprint 5  ](https://github.com/UExGPSASEE/proyecto24-ga02/wiki/Actas-de-las-reuniones#--semana-10--16-de-diciembre-2024---20-de-diciembre-2024-)

## 🧾 Informe de Sprint Grooming 

Se identificaron las incidencias reportadas por SonarCloud. En primer lugar, determinamos que no se deben tratar como historias de usuario, ya que la refactorización no está orientada a cumplir un requisito del usuario ni a mejorar su experiencia directamente. Tampoco corresponden a errores, ya que aunque la refactorización sea necesaria para solucionar un problema específico en el código, no se considera un error que afecte al funcionamiento del software en el momento. En lugar de eso, se trata de correcciones preventivas. Aunque estos fallos no generen problemas inmediatos, podrían dar lugar a errores en el futuro. Por lo tanto, la forma más adecuada de registrarlos en Jira es como tareas de mejora técnica, con el fin de prevenir problemas futuros. Esto es especialmente útil cuando no existe un error evidente que afecte a los usuarios finales.

ademas creamos una epica llama Refactorizacion por el motivo que no coincidía con las épicas ya existentes 
<img width="301" alt="image" src="https://github.com/user-attachments/assets/1ffc758b-7603-48cd-ba36-17cc13413a3e" />

###  Tareas  Revisadas


*  `Refactorizacion_de_ApiContenidos`

*  `Refactorizacion_de_ApiUsuarios`

*  `Refactorizacion_de_ApiVistas`

*  `Refactorizacion_de_ApiApp`


2. Desglose de Tareas en Subtareas:

Cada Tarea fue desglosada en tareas más pequeñas y manejables, lo que permitirá una mejor organización y seguimiento del progreso.
Revisión de la Integración de Herramientas (Visual Studio Code, Jira y GitHub):
Se verificó que las integraciones entre Jira, GitHub y Visual Studio Code estén funcionando correctamente. Esto facilita la gestión de tareas, control de versiones y edición del código dentro del mismo entorno de trabajo.


3. Modificación de Fechas en Jira:

Se ajustaron las fechas de las tareas en Jira según la capacidad estimada para el sprint, asegurando que los plazos sean realistas y alineados con el esfuerzo disponible.


***

## 📆 Sprint Planning 

En la Sprint Planning, el equipo reviso el Product Backlog y selecciona las historias de usuario a abordar según su capacidad. Se define el Sprint Goal, como ya se  desglosaron las historias en Sub_tareas, se estima el esfuerzo requerido y se identifican riesgos. Se establecen los criterios de "Hecho", el equipo se compromete a cumplir las tareas y se aseguran que las herramientas y procesos estén listos para el sprint. Esto garantiza una planificación eficiente y alineada para el sprint

#### Realización de la Planificación en Proyect Libre

Haga click para descargar el archivo de proyecto libre del sprint sonar cloud 
[Descargar Proyecto Sprint sonar cloud link de drive](https://drive.google.com/file/d/1AgFQNsvsPTPnQEFt8X3-tt1-pjEqqiMk/view?usp=share_link)

img:
![image](https://github.com/user-attachments/assets/ba502c97-c72e-4f5a-9c96-189a6e7f606a)





#### Imagen de sprint en Jira


`Esta imagen fue tomada de las incidencias en Jira debido a que, cuando se completa un sprint`
<img width="959" alt="image" src="https://github.com/user-attachments/assets/6c11cf78-ab01-442e-822d-77b85ea3d9d9" />

#### Imagen de Tareas con sus sub_tareas en jira

<img width="1433" alt="image" src="https://github.com/user-attachments/assets/7fc8106b-baae-493c-9e20-ed38d325f895" />
<img width="1463" alt="image" src="https://github.com/user-attachments/assets/a0fcb73d-17e3-42ee-a00f-04c18601bdf7" />
<img width="1461" alt="image" src="https://github.com/user-attachments/assets/4cb80b31-8ef3-4c5d-9c9b-9bb84898c99a" />
<img width="1455" alt="image" src="https://github.com/user-attachments/assets/eed9662d-5d93-400d-a2bf-6548f4e31f00" />


## ⚙️Desarrollo en GitHub : Gestión de Ramas, Complicaciones y Soluciones (GIT) 

El desarrollaron  de estas Tareas   se realizaron en el repositorio:

1. [UExGPSASEE-proyecto24-ga02-Contenidos](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-Contenidos)
2. [UExGPSASEE-proyecto24-ga02-Usuarios](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-Usuarios)
3. [UExGPSASEE-proyecto24-ga02-Vistas](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-Vistas)
4. [UExGPSASEE-proyecto24-ga02-App](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-App)


Una de las principales dificultades fue la gestión de los commits, ya que olvidé asignarles el nombre correspondiente según lo indicado en Jira, así como en las referencias. Sin embargo, puedo decir que, una vez identificado el problema, solucionarlo fue bastante fácil.

<img width="1391" alt="image" src="https://github.com/user-attachments/assets/c7e78316-9288-42fb-8522-8cfedea96ca5" />
<img width="1374" alt="image" src="https://github.com/user-attachments/assets/72ea7f7f-0e5d-48ea-93e1-d0179cd6df69" />
<img width="1389" alt="image" src="https://github.com/user-attachments/assets/1927f66e-7878-4f14-94fc-47792873ea94" />
<img width="1389" alt="image" src="https://github.com/user-attachments/assets/fe25a678-4115-4b99-863e-3e702a96aff9" />

## 🔃 Sprint  Review y Sprint Retrospective 

se revisaron los avances del Sprint 5, destacando la verificación de las subtareas en Jira, las estimaciones de tiempo y las pruebas realizadas en Postman para validar los endpoints. También se discutió la integración entre Jira y GitHub, así como el control de versiones en GitHub para evitar errores en producción. Durante la revisión, se decidió implementar una revisión de código obligatoria en GitHub antes de realizar merges a la rama principal, configurar GitHub para verificar automáticamente el código y continuar utilizando Postman para validar los endpoints. Además, se acordó crear documentación adicional para las tareas completadas y mantener reuniones de revisión de estado semanales para asegurar la alineación continua del equipo.



## 📁 Informes de jira


### Como Primer informe en todas los Trabajos en Jira del Sprint 1 se añadieron registros de trabajo al momento de finalizar el trabajo
algunos mas detallados que otros pero todos los trabajos de jira tiene sus registro 
<img width="1111" alt="image" src="https://github.com/user-attachments/assets/3a927c76-35de-491a-8ad9-ad7028ddb121">
<img width="1154" alt="image" src="https://github.com/user-attachments/assets/06e5548d-6b40-4546-a7c2-e8b3359059ca">


### 📊 Graficas

A continuación, se presenta una serie de diagramas generados a partir de JIRA, que ilustran el progreso del equipo a través del primer sprint. Estos informes permiten analizar aspectos clave como la velocidad del equipo, el trabajo completado y el trabajo pendiente, proporcionando una visión clara del desempeño y la gestión del proyect


#### Informe de Velocidad:

El Informe de Velocidad muestra la capacidad del equipo para completar trabajo durante el sprint 5 , representando el promedio de las estimaciones totales completadas en cada iteración.

<img width="294" alt="image" src="https://github.com/user-attachments/assets/19afb604-c6d5-4d27-b04e-9c0ecd0b0463" />

Leyenda:
* 🔘 Confirmado (Barra gris): Representa la estimación total de trabajo planeado al inicio del Sprint.
* 🟢 Completado (Barra verde): Refleja el trabajo efectivamente realizado al final del Sprint.

Análisis del Diagrama:

Este informe muestra el tiempo de trabajo dedicado al sprint y como se sale fuera de la estimación inicial 

***

#### Informe de Trabajo Completado:

El Informe de Trabajo Completado refleja cómo el equipo ha gestionado las tareas durante el sprint 5 , permitiendo evaluar el alcance del trabajo realizado en comparación con la planificación inicial.

Informe de Trabajo Completado - Sprint 5

<img width="1405" alt="image" src="https://github.com/user-attachments/assets/725c3828-cb9c-46fc-9123-a546ac52e64e" />

Leyenda:
* 🟢 Línea verde (Trabajo completado): Representa las horas de trabajo realizadas.
* 🔘 Línea gris (Directriz): Indica el ritmo ideal de evolución del Sprint.
* 🔴 Línea roja (Alcance del trabajo): Muestra las horas de trabajo planificadas inicialmente.


***

#### Informe de Trabajo Pendiente:

El Informe de Trabajo Pendiente permite analizar cuánto trabajo queda por completar durante el sprint 5 . Este informe es útil para identificar cuellos de botella y evaluar la probabilidad de finalizar las tareas a tiempo.

Informe de Trabajo Pendiente - Sprint 5

<img width="1456" alt="image" src="https://github.com/user-attachments/assets/3a471ded-f116-47cb-a375-c14cf95aa73d" />

***
Leyenda:
* 🔴 Línea roja (Trabajo restante): Representa la cantidad de trabajo que queda por realizar.
* 🔘 Línea gris (Línea de guía): Indica el ritmo ideal hacia la finalización del Sprin

Análisis del Diagrama:

El progreso del equipo en el Sprint refleja una reducción constante del trabajo pendiente. En la mayoría de los casos este diagrama es un espejo al diagrama de Trabajo Completado, debido a que a medida que se completa una tarea, el tiempo de esta es imputada y se marca como completada, reduciendo la cantidad de trabajo pendiente.




