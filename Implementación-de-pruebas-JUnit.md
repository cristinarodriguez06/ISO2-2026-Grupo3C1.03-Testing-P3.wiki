
# Implementación de pruebas JUnit

## 1. Introducción

La fase de testing del problema 3 tiene como objetivo
implementar y ejecutar los casos de prueba diseñados
durante el trabajo teórico de Ingeniería del Software II.

Para ello se utiliza JUnit 5, que permite automatizar
la comprobación del comportamiento del sistema y
detectar posibles errores en la implementación.

## 2. Objetivos del testing

- Verificar el cumplimiento de las reglas de negocio.
- Comprobar la validación de los datos de entrada.
- Verificar el tratamiento de excepciones.
- Comprobar los valores límite.
- Implementar los casos de prueba diseñados.
- Comprobar las seis recomendaciones posibles.
- Alcanzar una cobertura mínima del 80 % de líneas y ramas.
- Garantizar la trazabilidad entre el diseño y la ejecución.
- Facilitar la detección de errores de regresión.

## 3. Tecnologías utilizadas

| Tecnología | Finalidad |
|---|---|
| JUnit 5 | Implementación y automatización de pruebas unitarias. |
| Maven | Gestión de dependencias y construcción del proyecto. |
| Maven Surefire | Ejecución de las pruebas unitarias. |
| Maven Surefire Report | Generación de informes de ejecución. |
| JaCoCo | Medición de la cobertura del código. |
| Git | Control de versiones. |
| GitHub | Gestión de ramas, revisiones y publicación de resultados. |

## 4. Estructura prevista de las pruebas

La implementación inicial de las pruebas se organiza
mediante la siguiente estructura:

    src/test/
    ├── java/
    │   └── es/uclm/esi/iso2/
    │       ├── dominio/
    │       │   ├── CondicionesAmbientalesTest.java
    │       │   └── ControladorRiegoTest.java
    │       └── presentacion/
    │           └── MainTest.java
    └── resources/
        └── casos.csv

Esta estructura permite separar el código de producción
del código correspondiente a las pruebas.

La estructura definitiva se comprobará tras la
integración de la rama hotfix.

## 5. Descripción de las clases de prueba

### 5.1. CondicionesAmbientalesTest

Esta clase tiene como finalidad comprobar la correcta
creación y validación de las condiciones ambientales.

Se contemplan pruebas relacionadas con:

- Humedades válidas.
- Humedades fuera de rango.
- Temperaturas válidas.
- Temperaturas inferiores al cero absoluto.
- Valores NaN.
- Infinito positivo y negativo.
- Previsión meteorológica nula.
- Hora nula.
- Funcionamiento de los métodos de consulta.

En los casos inválidos se comprueba que el constructor
lanza la excepción IllegalArgumentException.

### 5.2. ControladorRiegoTest

Esta clase comprueba la lógica de negocio del sistema.

Las pruebas contemplan las seis recomendaciones
posibles:

- RIEGO_INTENSO.
- RIEGO_LIGERO.
- NO_REGAR.
- DRENAJE_EMERGENCIA.
- POSPONER_RIEGO.
- RIEGO_CRITICO.

También se comprueba el comportamiento del sistema
en los valores límite, los conflictos entre reglas
y la franja de máxima insolación.

Se incluyen comprobaciones relacionadas con las técnicas
de diseño de pruebas estudiadas en la asignatura.

### 5.3. MainTest

Esta clase tiene como finalidad comprobar el funcionamiento
de la clase Main y verificar que las recomendaciones
mostradas por consola coinciden con los resultados esperados.

## 6. Pruebas parametrizadas

Las pruebas parametrizadas permiten ejecutar una misma
comprobación utilizando diferentes valores de entrada.

Esta técnica facilita la implementación de conjuntos
de casos de prueba sin duplicar innecesariamente código.

Entre las anotaciones y operaciones de JUnit 5
contempladas se encuentran:

| Elemento | Finalidad |
|---|---|
| @Test | Definir una prueba individual. |
| @ParameterizedTest | Ejecutar una prueba con diferentes entradas. |
| @CsvSource | Proporcionar valores de prueba directamente. |
| @MethodSource | Obtener los casos desde un método proveedor. |
| assertEquals | Comparar el resultado esperado con el obtenido. |
| assertThrows | Comprobar que se produce una excepción. |

## 7. Datos de prueba

La implementación inicial utiliza un fichero casos.csv
para almacenar conjuntos de casos de prueba.

Cada registro identifica:

- Identificador del caso.
- Humedad.
- Temperatura.
- Previsión meteorológica.
- Hora.
- Resultado esperado.
- Justificación del caso.

La utilización de un fichero independiente facilita
el mantenimiento de los datos de prueba y su
correspondencia con la memoria teórica.

## 8. Técnicas de prueba implementadas

La implementación deberá cubrir los casos diseñados
mediante las siguientes técnicas:

### Clases de equivalencia

Comprobación de valores representativos de las clases
válidas e inválidas de las variables.

### Valores límite

Comprobación del comportamiento del sistema en los
límites de las condiciones y en valores próximos.

### Conjetura de errores

Comprobación de situaciones especiales susceptibles
de provocar fallos, como valores nulos o no finitos.

### Each Use

Comprobación de que todos los valores representativos
seleccionados aparecen al menos una vez.

### Pairwise

Comprobación de las interacciones entre parejas de
valores pertenecientes a diferentes variables.

### Cobertura de decisiones

Comprobación de los resultados verdadero y falso
de las decisiones alcanzables del programa.

### MC/DC

Comprobación de la influencia independiente de las
condiciones simples sobre las decisiones compuestas,
justificando los casos cuya cobertura no sea alcanzable.

## 9. Configuración de Maven

El fichero pom.xml de la versión con pruebas deberá
incluir:

- Dependencias de JUnit 5.
- Maven Surefire Plugin.
- Maven Surefire Report Plugin.
- JaCoCo Maven Plugin.
- Umbral mínimo del 80 % de cobertura de líneas.
- Umbral mínimo del 80 % de cobertura de ramas.
- Configuración haltOnFailure con valor true.

Esta configuración permitirá automatizar la ejecución
de las pruebas y comprobar el cumplimiento de los
requisitos de cobertura durante la construcción.

## 10. Ejecución de las pruebas

Una vez incorporada la configuración definitiva,
las pruebas podrán ejecutarse mediante los comandos:

    mvn clean test

Para ejecutar las pruebas y verificar el cumplimiento
de los criterios de cobertura:

    mvn clean verify

Para generar el informe de Surefire:

    mvn surefire-report:report-only

## 11. Informes generados

Los informes de ejecución y cobertura se obtendrán
mediante Surefire y JaCoCo.

Surefire proporciona información sobre:

- Número de pruebas ejecutadas.
- Pruebas superadas.
- Fallos.
- Errores.
- Pruebas omitidas.
- Tiempo de ejecución.

JaCoCo proporciona información sobre:

- Cobertura de instrucciones.
- Cobertura de líneas.
- Cobertura de ramas.
- Cobertura de métodos.
- Cobertura de clases.
- Complejidad ciclomática.

Los resultados definitivos se documentarán en la página
Resultados del testing.

## 12. Gestión de la configuración

Las pruebas se incorporarán siguiendo el flujo de
gestión de la configuración establecido para el proyecto:

1. Publicación de la implementación inicial mediante
   la release v1.0.0.
2. Creación de la rama hotfix/pruebas-junit desde main.
3. Implementación, adaptación y ejecución de las pruebas.
4. Revisión mediante Pull Request.
5. Integración en main.
6. Publicación de la release v1.0.1.
7. Integración de los cambios en develop.
8. Publicación de los resultados en la Wiki.

## 13. Estado de la implementación

La implementación inicial de las pruebas se encuentra
pendiente de adaptación al diseño teórico definitivo,
validación e integración mediante el flujo de ramas
establecido.

La documentación se actualizará con las evidencias
de ejecución y los enlaces correspondientes una vez
finalizada esta fase.

---

[Volver a la página principal](Home)
