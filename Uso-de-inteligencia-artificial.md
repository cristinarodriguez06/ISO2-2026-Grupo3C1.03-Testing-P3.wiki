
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
| Modelo | Pendiente de confirmar | Pendiente de confirmar |
| Cuantización | No disponible | No disponible |
| Entorno | Aplicación web de ChatGPT | Visual Studio Code |
| Modalidad de uso | Asistente conversacional | Agente de programación |
| Finalidad | Análisis, diseño, programación y documentación | Generación de código, pruebas y configuración |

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

El diseño definitivo deberá contrastarse con la memoria
teórica elaborada por los responsables de esta fase.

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
de las pruebas y estudiar la cobertura alcanzada.

La implementación inicial deberá revisarse y adaptarse
a los casos de prueba definitivos antes de su integración
en las ramas principales del repositorio.

## 5. Ejemplos representativos de instrucciones

Las instrucciones proporcionadas a las herramientas
de inteligencia artificial se han orientado a tareas
como las siguientes:

### Análisis e implementación

Analizar el enunciado del problema 3, identificar sus
reglas de negocio y proponer una implementación en Java
utilizando Maven y separando la lógica de negocio
de la presentación.

### Testing

Analizar el código existente y generar pruebas unitarias
mediante JUnit 5, aplicando las técnicas de diseño de
pruebas estudiadas en la asignatura.

### Cobertura

Configurar Surefire y JaCoCo, ejecutar las pruebas
mediante Maven y analizar los resultados de ejecución
y cobertura.

### Documentación

Generar documentación técnica en Markdown que describa
las clases, los métodos, las reglas de negocio y las
decisiones de diseño adoptadas.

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
- Ejecución inicial de pruebas unitarias.
- Revisión de los informes iniciales de cobertura.

La validación definitiva de las pruebas incluirá
su correspondencia con la memoria teórica y la
comprobación de los resultados mediante JUnit,
Surefire y JaCoCo.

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

Su utilización debe complementarse con la revisión
humana, la comprensión del código y la comprobación
de los resultados obtenidos.

La responsabilidad final sobre el trabajo entregado
corresponde a los integrantes del grupo.

---

[Volver a la página principal](Home)
