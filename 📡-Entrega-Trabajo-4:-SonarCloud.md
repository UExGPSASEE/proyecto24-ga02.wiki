# 💻 Análisis de Calidad del Código con SonarCloud

Este documento describe el proceso para realizar el análisis de calidad del código utilizando SonarCloud en los repositorios de microservicios forkeados. Sigue estos pasos para garantizar un flujo de trabajo eficiente y cumplir con los requisitos de la actividad.


## ⚙️ Repositorios Forkeados

Para trabajar de manera individualizada, realizamos un fork de los siguientes repositorios originales del proyecto

1. [UExGPSASEE-proyecto24-ga02-Contenidos](https://github.com/UExGPSASEE/UExGPSASEE-proyecto24-ga02-Contenidos)
2. [UExGPSASEE-proyecto24-ga02-Usuarios](https://github.com/UExGPSASEE/UExGPSASEE-proyecto24-ga02-Usuarios)
3. [UExGPSASEE-proyecto24-ga02-Vistas](https://github.com/UExGPSASEE/UExGPSASEE-proyecto24-ga02-Vistas)
4. [UExGPSASEE-proyecto24-ga02-App](https://github.com/UExGPSASEE/UExGPSASEE-proyecto24-ga02-App)

realize un fork a mi  repositorio personal para trabajar en el análisis y la mejora de calidad del código de forma individual.

### 🏃 Pasos que realizamos para  Crear el Fork de cada repositorio original 

* Accede a cada uno de los repositorios originales mencionados.

* Haz clic en el botón Fork ubicado en la parte superior derecha de la página.

* Selecciona tu cuenta personal como destino del fork.

* Repite este proceso para cada repositorio mencionado.

Una vez realizados los forks, verificamos  que los repositorios se hayan creado correctamente en tu cuenta personal antes de proceder a la configuración con SonarCloud.
links de los forkeos 

### 🗂️ Links de los Forkeos

A continuación, se presentan las URLs de los forks realizados en repositorios personales:

1. [UExGPSASEE-proyecto24-ga02-Contenidos](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-Contenidos)
2. [UExGPSASEE-proyecto24-ga02-Usuarios](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-Usuarios)
3. [UExGPSASEE-proyecto24-ga02-Vistas](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-Vistas)
4. [UExGPSASEE-proyecto24-ga02-App](https://github.com/SantVJes/UExGPSASEE-proyecto24-ga02-App)


## 🔗 Configuración de SonarCloud


### 📑 Creación de Proyectos en SonarCloud  

* Accedi a [SonarCloud](https://sonarcloud.io/).

* iniciamos sesión con mi cuenta de GitHub.

* Fuimos  a "My Account" > "Organizations" > "Create Organization" " y asignamos de nombre GA02 

* Seleccionamos  Analyze projects y vinculamos con los  repositorio forkeado.


### 📁 Archivo sonar-project.properties

Agregamos  este archivo en la raíz de cada repositorio con el siguiente contenido:

```bash
sonar.projectKey=your_project_key
sonar.organization=your_organization_key 

```

### ⚙️ Configuración de GitHub Actions en Cada repositorio Forkeados

Creamos  un archivo de workflow .github/workflows/sonarcloud.yml con el siguiente contenido : 

```bash
name: Build o sonar
on:
  push:
    branches:
      - main
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  sonarqube:
    name: SonarQube
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Shallow clones should be disabled for a better relevancy of analysis
      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@v4
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Needed to get PR information, if any
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}.  

```

El SONAR_TOKEN se creó en "Settings" de los repositorios forkeados como un repositorio secret.

### Imágenes de la configuración finalizada

<img width="1344" alt="image" src="https://github.com/user-attachments/assets/aa72dd4b-a5a0-4d5b-a7d1-e3c7933d3f4f" />


### 📈 Link de la organización "Proyecto". de SonarCloud : 

[SonarCloud organización GA02](https://sonarcloud.io/organizations/ga02/projects?view=leak) 


## 🎯 Identificación  de Incidencias 


### 👨🏼‍💻 Identificación de Problemas

Revisión el reporte inicial de SonarCloud para identificar incidencias en las siguientes categorías:

* Security: Evalúa vulnerabilidades que podrían ser explotadas por atacantes para comprometer la seguridad del sistema.

* Reliability: Identifica errores potenciales que podrían causar fallos en tiempo de ejecución.

* Maintainability: Analiza la complejidad del código y detecta áreas que podrían dificultar su mantenimiento.

* Duplications: Señala secciones del código que están repetidas, lo que afecta la eficiencia y claridad del proyecto.

* Coverage: Mide el porcentaje de código que está cubierto por pruebas unitarias para asegurar la funcionalidad correcta.



### 🔍 Selección de Incidencias A resolver 

En esta sección se presenta el proceso seguido para la selección de las incidencias a resolver en el proyecto. Primero, incluimos una imagen del análisis inicial del repositorio, que nos permitió identificar el número total de incidencias detectadas en el sistema.

Luego, para determinar cuáles de esas incidencias resolver, seleccionamos las 4 más relevantes en función de su prioridad, que fue determinada utilizando las métricas proporcionadas por SonarCloud.

1. 1️⃣Análisis del repositorio  UExGPSASEE-proyecto24-ga02-Contenidos

<img width="442" alt="image" src="https://github.com/user-attachments/assets/2984dcf4-b838-452b-a8b8-c8437ddcbd7e" />

Este paso inicial nos permitió visualizar el estado general de las incidencias y tomar decisiones basadas en la información priorizada de SonarCloud

Incidencias a Corregir

<img width="442" alt="image" src="https://github.com/user-attachments/assets/1d4c0bb7-cfbb-44f6-bc45-6a1c1e590a81" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/0b30220b-2b0a-44d2-bda7-089f6ea828af" />

Para resolver estas incidencias, creamos una nueva rama llamada refactor/sonarcloud. En esta rama realizaremos las correcciones necesarias y verificaremos los cambios realizados. Una vez confirmados los ajustes, procederemos a hacer un merge con la rama main, asegurándonos de mantener un control adecuado de versiones y de que los cambios se integren correctamente en la versión principal del proyecto.


2. 2️⃣Análisis del repositorio  UExGPSASEE-proyecto24-ga02-Usuarios

<img width="442" alt="image" src="https://github.com/user-attachments/assets/7b06ee8a-e1d9-42fa-91cf-d5848c735ff4" />

Este paso inicial nos permitió visualizar el estado general de las incidencias y tomar decisiones basadas en la información priorizada de SonarCloud

Incidencias a Corregir

<img width="442" alt="image" src="https://github.com/user-attachments/assets/03109f89-684b-4967-8ef2-01bf9e7b4bf5" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/579285ff-2357-4427-ab0e-34642dc48c56" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/10e8ba37-d589-4b82-9b5b-d3e935d7760f" />

Para resolver estas incidencias, creamos una nueva rama llamada refactor/sonarcloud. En esta rama realizaremos las correcciones necesarias y verificaremos los cambios realizados. Una vez confirmados los ajustes, procederemos a hacer un merge con la rama main, asegurándonos de mantener un control adecuado de versiones y de que los cambios se integren correctamente en la versión principal del proyecto.

3. 3️⃣Análisis del repositorio  UExGPSASEE-proyecto24-ga02-Vistas

<img width="442" alt="image" src="https://github.com/user-attachments/assets/10931170-d739-4efc-ac6d-ae396981db71" />

Este paso inicial nos permitió visualizar el estado general de las incidencias y tomar decisiones basadas en la información priorizada de SonarCloud

Incidencias a Corregir

<img width="442" alt="image" src="https://github.com/user-attachments/assets/bec330d6-d220-4f6a-b49e-8b4c2f7004e8" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/0f48157b-aae2-4a5d-ad33-d9c4ca637350" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/3f7f2820-6365-4dcf-bd77-2db1189feba6" />


Para resolver estas incidencias, creamos una nueva rama llamada refactor/sonarcloud. En esta rama realizaremos las correcciones necesarias y verificaremos los cambios realizados. Una vez confirmados los ajustes, procederemos a hacer un merge con la rama main, asegurándonos de mantener un control adecuado de versiones y de que los cambios se integren correctamente en la versión principal del proyecto.

4. 4️⃣Análisis del repositorio  UExGPSASEE-proyecto24-ga02-App

<img width="442" alt="image" src="https://github.com/user-attachments/assets/799e0e94-6bfb-4e28-9eb3-bf5e1bae89bb" />

Este paso inicial nos permitió visualizar el estado general de las incidencias y tomar decisiones basadas en la información priorizada de SonarCloud

Incidencias a Corregir

<img width="442" alt="image" src="https://github.com/user-attachments/assets/13cb6b25-5067-4656-a40e-b33f4cc0921d" />
<img width="442" alt="image" src="https://github.com/user-attachments/assets/c6cab5e6-6277-4186-85c1-e2eecf9c169a" />

Para resolver estas incidencias, creamos una nueva rama llamada refactor/sonarcloud. En esta rama realizaremos las correcciones necesarias y verificaremos los cambios realizados. Una vez confirmados los ajustes, procederemos a hacer un merge con la rama main, asegurándonos de mantener un control adecuado de versiones y de que los cambios se integren correctamente en la versión principal del proyecto.


## 🔁 Configuración del Sprint 

