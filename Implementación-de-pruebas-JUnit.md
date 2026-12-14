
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

## 4. Estructura de las pruebas

La implementación de las pruebas se organiza mediante la siguiente estructura:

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

La estructura se ha comprobado durante la ejecución de las pruebas en la rama `hotfix/testing-problema3`, verificando la correcta separación entre el código de producción y el código de pruebas.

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

Se han ejecutado un total de 16 pruebas, todas ellas superadas correctamente.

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

Se han ejecutado un total de 359 pruebas, todas ellas superadas correctamente. La clase `ControladorRiego` ha alcanzado una cobertura del 100 % de instrucciones y ramas.

### 5.3. MainTest

Esta clase tiene como finalidad comprobar el funcionamiento
de la clase Main y verificar que las recomendaciones
mostradas por consola coinciden con los resultados esperados.

Se ha ejecutado una prueba, superada correctamente.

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

La implementación utiliza el fichero `casos.csv`, ubicado en `src/test/resources`, para almacenar los conjuntos de casos de prueba.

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

El diseño teórico de los casos de prueba contempla las siguientes técnicas, que sirven como base para la implementación de las pruebas JUnit:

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

El fichero `pom.xml` se ha actualizado para incorporar las dependencias y herramientas necesarias para la ejecución de las pruebas y la generación de los informes.

| Herramienta | Versión |
|---|---|
| Java | 21 |
| JUnit Jupiter | 5.11.0 |
| Maven Compiler Plugin | 3.13.0 |
| Maven Surefire Plugin | 3.3.0 |
| Maven Surefire Report Plugin | 3.3.0 |
| JaCoCo Maven Plugin | 0.8.13 |

Se ha configurado JaCoCo para generar automáticamente el informe de cobertura durante la fase `verify` de Maven y comprobar que se alcanza un mínimo del 80 % de cobertura de líneas.

La ejecución realizada ha superado este umbral y ha alcanzado una cobertura de ramas del 100 %.

La configuración permite automatizar la ejecución de las pruebas y verificar el cumplimiento de los criterios de cobertura durante la construcción del proyecto.

## 10. Ejecución de las pruebas

Para ejecutar las pruebas unitarias se utiliza el siguiente comando:

```bash
mvn clean test
```

Para ejecutar las pruebas, generar el informe de JaCoCo y verificar el cumplimiento de los criterios de cobertura:

```bash
mvn clean verify
```

Para generar el informe de Surefire:

```bash
mvn org.apache.maven.plugins:maven-surefire-report-plugin:3.3.0:report-only "-DoutputDirectory=target/site"
```

La ejecución de las pruebas ha finalizado correctamente con el resultado `BUILD SUCCESS`.

Se han ejecutado 376 pruebas, todas ellas superadas, sin errores, fallos ni pruebas omitidas. Asimismo, se ha superado la cobertura mínima exigida.

## 11. Informes generados

Los informes de ejecución y cobertura se han generado mediante Maven Surefire y JaCoCo.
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

Los informes generados y las capturas de los resultados se han incorporado al directorio `docs/pruebas` del repositorio.

- [Informe de Surefire](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/7e6cd7c/docs/pruebas/surefire-report.html)
- [Informe de JaCoCo](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/jacoco)
- [Evidencias de ejecución y cobertura](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/evidencias)

Los resultados detallados se recogen en la página [Resultados del testing](Resultados-del-testing).

## 12. Gestión de la configuración

La incorporación de las pruebas se ha realizado mediante
la rama `hotfix/testing-problema3`.

El proceso seguido ha sido:

1. Actualización de la rama `develop`.
2. Creación de la rama `hotfix/testing-problema3`.
3. Configuración de JUnit, Maven Surefire y JaCoCo.
4. Incorporación de las pruebas JUnit y del fichero CSV.
5. Ejecución de las pruebas y verificación de la cobertura.
6. Generación de los informes y evidencias.
7. Registro de los cambios mediante commits.
8. Publicación de la rama hotfix en GitHub.
9. Revisión e integración de la rama hotfix en `main` mediante Pull Request.
10. Publicación de la release `v1.0.1`.
11. Revisión e integración de `main` en `develop` mediante Pull Request.
12. Actualización de la documentación de la Wiki.

### Commits realizados

| Commit | Descripción |
|---|---|
| `8cd80e4` | Configuración de JUnit, Surefire y JaCoCo. |
| `8048dd4` | Incorporación de las pruebas JUnit y casos de prueba del P3. |
| `7e6cd7c` | Incorporación de informes y evidencias de cobertura. |

El proceso de integración ha finalizado correctamente,
incorporando los cambios tanto en `main` como en `develop`.

## 13. Estado de la implementación

La implementación de las pruebas JUnit se encuentra
completada, verificada e integrada.

Se han ejecutado satisfactoriamente las 376 pruebas,
obteniendo una tasa de éxito del 100 %, una cobertura
de instrucciones del 99 %, una cobertura de líneas
del 98,73 % y una cobertura de ramas del 100 %.

Los informes de ejecución y cobertura, junto con las
evidencias correspondientes, se encuentran disponibles
en el repositorio.

Los cambios han sido revisados e integrados en las
ramas `main` y `develop` mediante Pull Requests.

La versión estable correspondiente a la fase de testing
se ha publicado mediante la release `v1.0.1`.

**Estado: completado, verificado e integrado.**

---

[Volver a la página principal](Home)