# Uso de inteligencia artificial

## 1. Introducción

Durante el desarrollo del problema 3 se han utilizado
herramientas de inteligencia artificial generativa como
apoyo a las actividades de análisis, diseño, implementación,
testing y documentación del proyecto.

Estas herramientas han permitido agilizar determinadas
tareas, identificar posibles errores y facilitar la
comprensión de las técnicas estudiadas en la asignatura.

## 2. Herramientas utilizadas

| Característica | ChatGPT | OpenAI Codex |
|---|---|---|
| Proveedor | OpenAI | OpenAI |
| Modelo | GPT-6.2 (fase de testing) | Pendiente de confirmar |
| Cuantización | No disponible | No disponible |
| Entorno | Aplicación web de ChatGPT | Visual Studio Code |
| Modalidad de uso | Asistente conversacional | Agente de programación |
| Finalidad | Análisis, diseño, programación, testing y documentación | Generación de código, pruebas y configuración |

La información relativa a la cuantización de los modelos
no está disponible para los integrantes, dado que se
utilizan servicios gestionados por OpenAI.

## 3. Uso de ChatGPT

### 3.1. Análisis del enunciado

Se ha utilizado ChatGPT para analizar los requisitos
del problema, identificar las variables de entrada,
las posibles recomendaciones y las situaciones ambiguas
presentes en las reglas de negocio.

### 3.2. Diseño de la solución

La herramienta ha servido como apoyo para:

- Proponer la estructura del proyecto Java.
- Identificar las clases necesarias.
- Separar la lógica de negocio de la presentación.
- Definir los atributos y métodos de las clases.
- Identificar las validaciones necesarias.
- Analizar el orden de prioridad de las reglas.
- Justificar las decisiones de diseño.
- Facilitar la aplicación del principio de responsabilidad única.

### 3.3. Implementación

ChatGPT ha asistido en la generación y revisión
del código correspondiente a las siguientes clases:

- CondicionesAmbientales.
- ControladorRiego.
- PrevisionLluvia.
- TipoRecomendacion.
- Main.

También se ha utilizado para configurar inicialmente
el proyecto Maven y resolver dudas relacionadas con
la compilación y ejecución del programa.

### 3.4. Diseño de pruebas

Se ha utilizado como apoyo para analizar:

- Las unidades de prueba.
- Las clases de equivalencia.
- Los valores límite.
- La conjetura de errores.
- Las técnicas Each Use y Pairwise.
- La cobertura de decisiones.
- La cobertura MC/DC.

El diseño debe contrastarse con la memoria teórica
elaborada por los responsables de esta fase.

### 3.5. Documentación

ChatGPT ha servido como herramienta de apoyo para
la redacción y organización de:

- README del repositorio.
- Wiki del proyecto.
- Descripción de las reglas de negocio.
- Justificación de las decisiones de diseño.
- Documentación de las clases y métodos.
- Gestión de ramas y versiones.
- Descripciones de las releases.

### 3.6. Implementación y ejecución de las pruebas de laboratorio

Durante la fase de testing, ChatGPT se ha utilizado
como herramienta de apoyo para:

- Incorporar las pruebas JUnit al proyecto existente.
- Configurar las dependencias y plugins del fichero `pom.xml`.
- Configurar el entorno de ejecución con Java 21.
- Ejecutar las pruebas mediante Maven.
- Interpretar los resultados de Surefire y JaCoCo.
- Comprobar el cumplimiento de los requisitos de cobertura.
- Generar y organizar los informes y evidencias.
- Gestionar la rama hotfix, los commits y la Pull Request.
- Actualizar la documentación de la Wiki con los resultados obtenidos.

Las indicaciones proporcionadas se han comprobado mediante
la ejecución de los comandos y la revisión de los informes
generados por las herramientas de testing.

## 4. Uso de OpenAI Codex

OpenAI Codex se ha utilizado como agente de programación
integrado en Visual Studio Code durante la preparación
inicial de las pruebas de laboratorio.

### 4.1. Generación de pruebas unitarias

Se ha utilizado para:

- Analizar el código fuente del proyecto.
- Identificar las unidades susceptibles de prueba.
- Generar pruebas unitarias mediante JUnit 5.
- Implementar pruebas parametrizadas.
- Generar conjuntos de casos de prueba.
- Comprobar resultados esperados.
- Comprobar el tratamiento de excepciones.
- Analizar casos límite.

### 4.2. Configuración de Maven

Codex ha asistido en la configuración de:

- Dependencias de JUnit 5.
- Maven Surefire.
- Maven Surefire Report.
- JaCoCo.
- Generación de informes de ejecución.
- Generación de informes de cobertura.

### 4.3. Ejecución y análisis de resultados

La herramienta se ha utilizado para ejecutar comandos
Maven, identificar errores, analizar los resultados
de las pruebas y estudiar la cobertura alcanzada
durante la preparación inicial.

Posteriormente, las pruebas se han incorporado al proyecto
y se han ejecutado mediante Maven, obteniendo un total de
376 pruebas superadas, sin fallos ni errores.

La correspondencia completa con los casos de prueba
del diseño teórico debe verificarse de forma independiente.

## 5. Ejemplos representativos de instrucciones

Las instrucciones proporcionadas a las herramientas
de inteligencia artificial se han orientado a tareas
como las siguientes:

### Análisis e implementación

> Analizar el enunciado del problema 3, identificar sus
> reglas de negocio y proponer una implementación en Java
> utilizando Maven y separando la lógica de negocio
> de la presentación.

### Testing

> Analizar el código existente y generar pruebas unitarias
> mediante JUnit 5, aplicando las técnicas de diseño de
> pruebas estudiadas en la asignatura.

### Cobertura

> Configurar Surefire y JaCoCo, ejecutar las pruebas
> mediante Maven y analizar los resultados de ejecución
> y cobertura.

### Documentación

> Generar documentación técnica en Markdown que describa
> las clases, los métodos, las reglas de negocio y las
> decisiones de diseño adoptadas.

### Configuración del entorno de testing

> Analiza la configuración actual del fichero pom.xml
> e indica qué dependencias y plugins deben incorporarse
> para ejecutar las pruebas con JUnit 5, generar informes
> mediante Surefire y JaCoCo y verificar una cobertura
> mínima del 80 %.

### Análisis de los resultados

> Analiza los informes de ejecución de Surefire y
> cobertura de JaCoCo. Identifica el número de pruebas
> superadas, los porcentajes de cobertura obtenidos y
> comprueba si se cumplen los requisitos establecidos
> en el enunciado.

### Gestión de la configuración

> Indica los pasos necesarios para incorporar las pruebas
> de laboratorio mediante una rama hotfix, organizar los
> cambios en commits diferenciados y crear una Pull Request
> para su revisión e integración.

### Revisión de la documentación

> Revisa el contenido existente de la Wiki del problema 3
> e identifica qué apartados deben actualizarse tras la
> ejecución de las pruebas. Conserva la estructura y la
> documentación previa e incorpora únicamente los
> resultados reales, las evidencias y los cambios realizados.

Estos ejemplos resumen las instrucciones utilizadas;
no constituyen una transcripción literal de todos
los prompts empleados.

## 6. Validación humana

Los resultados proporcionados por las herramientas
de inteligencia artificial requieren supervisión
por parte de los integrantes del grupo.

Durante la implementación se han realizado:

- Revisión del código generado.
- Comprobación de las reglas de negocio.
- Revisión de las decisiones de diseño.
- Compilación del proyecto mediante Maven.
- Ejecución manual del programa.
- Comprobación de las seis recomendaciones posibles.
- Ejecución de las 376 pruebas unitarias mediante Maven.
- Revisión de los informes de Surefire y JaCoCo.
- Comprobación del cumplimiento de la cobertura mínima.
- Verificación de la cobertura de la lógica de negocio.
- Revisión de los cambios incorporados al repositorio.
- Comprobación de los resultados documentados en la Wiki.

La validación de la ejecución se ha realizado mediante
JUnit, Surefire y JaCoCo, obteniendo los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| Pruebas ejecutadas | 376 |
| Pruebas superadas | 376 |
| Fallos | 0 |
| Errores | 0 |
| Tasa de éxito | 100 % |
| Cobertura de instrucciones | 99 % |
| Cobertura de líneas | 98,73 % |
| Cobertura de ramas | 100 % |
| Cobertura de ControladorRiego | 100 % |

Los resultados se han contrastado con los informes
generados durante la ejecución de las pruebas.

La cobertura estructural obtenida no sustituye la
comprobación de la correspondencia entre los casos
implementados y las técnicas del diseño teórico.

## 7. Limitaciones identificadas

El uso de inteligencia artificial presenta determinadas
limitaciones:

- Puede interpretar incorrectamente requisitos ambiguos.
- Puede generar casos de prueba redundantes.
- Puede proponer soluciones que no coincidan con el
  contenido estudiado en clase.
- Puede generar código correcto sintácticamente,
  pero incorrecto desde el punto de vista funcional.
- No garantiza por sí sola el cumplimiento de los
  criterios de cobertura.
- No sustituye la revisión ni la justificación
  de las decisiones técnicas.

Por este motivo, los resultados deben contrastarse
con el enunciado, los materiales docentes y las
evidencias obtenidas durante la ejecución.

## 8. Conclusiones

La inteligencia artificial ha servido como herramienta
de apoyo durante el desarrollo del problema 3,
facilitando la implementación, la identificación de
casos de prueba y la elaboración de documentación.

Su utilización también ha facilitado la configuración
del entorno de testing, la interpretación de los
informes de ejecución y cobertura y la gestión de
los cambios en el repositorio.

Su utilización debe complementarse con la revisión
humana, la comprensión del código y la comprobación
de los resultados obtenidos.

La responsabilidad final sobre el trabajo entregado
corresponde a los integrantes del grupo.

---

[Volver a la página principal](Home)