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

[SonarCloud organización GA02] (https://sonarcloud.io/organizations/ga02/projects?view=leak) 


## Identificación  de Incidencias  y creación de Sprint 


 







