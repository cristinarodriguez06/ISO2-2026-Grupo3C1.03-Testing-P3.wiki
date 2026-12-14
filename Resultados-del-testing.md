
# Resultados del testing

## 1. Introducción

En este apartado se recogen los resultados obtenidos
durante la ejecución de las pruebas unitarias del
problema 3 de Ingeniería del Software II.

El objetivo es evaluar la calidad de la implementación,
verificar el cumplimiento de las reglas de negocio y
comprobar los requisitos de cobertura establecidos.

Para ello se utilizan Maven Surefire y JaCoCo.

## 2. Entorno de ejecución

| Elemento | Tecnología |
|---|---|
| Lenguaje de programación | Java 21 |
| Gestión del proyecto | Maven |
| Framework de pruebas | JUnit 5 |
| Ejecución de pruebas | Maven Surefire |
| Generación de informes | Maven Surefire Report |
| Análisis de cobertura | JaCoCo |
| Control de versiones | Git y GitHub |

## 3. Procedimiento de ejecución

Para ejecutar las pruebas unitarias se utiliza:

```bash
mvn clean test
```

Para ejecutar las pruebas, generar el informe de
cobertura y verificar los umbrales establecidos:

```bash
mvn clean verify
```

Para generar el informe de ejecución de Surefire:

```bash
mvn org.apache.maven.plugins:maven-surefire-report-plugin:3.3.0:report-only "-DoutputDirectory=target/site"
```

La ejecución ha finalizado correctamente con el resultado
`BUILD SUCCESS`, superando los requisitos de cobertura
establecidos.

## 4. Resultados de Maven Surefire

Maven Surefire permite comprobar el resultado de
la ejecución de las pruebas unitarias.

### 4.1. Resultados generales

| Indicador | Resultado definitivo |
|---|---|
| Pruebas ejecutadas | 376 |
| Pruebas superadas | 376 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Porcentaje de éxito | 100 % |
| Tiempo de ejecución | 2,766 segundos |
| Resultado de Maven | BUILD SUCCESS |

### 4.2. Resultados por clase

| Clase de prueba | Pruebas | Fallos | Errores |
|---|---:|---:|---:|
| CondicionesAmbientalesTest | 16 | 0 | 0 |
| ControladorRiegoTest | 359 | 0 | 0 |
| MainTest | 1 | 0 | 0 |
| **Total** | **376** | **0** | **0** |

Todas las pruebas se han ejecutado satisfactoriamente,
sin producirse fallos, errores ni pruebas omitidas.

## 5. Resultados de cobertura JaCoCo

JaCoCo permite evaluar qué partes del código fuente
han sido ejecutadas durante las pruebas unitarias.

### 5.1. Cobertura global

| Métrica | Cobertura obtenida | Mínimo exigido | Cumplimiento |
|---|---|---|---|
| Instrucciones | 99 % | No establecido | No aplica |
| Líneas | 98,73 % | 80 % | Sí |
| Ramas | 100 % | 80 % | Sí |
| Métodos | 91,67 % | No establecido | No aplica |
| Clases | 100 % | No establecido | No aplica |

### 5.2. Cobertura por clase

| Clase | Cobertura de líneas | Cobertura de ramas |
|---|---|---|
| CondicionesAmbientales | 100 % | 100 % |
| ControladorRiego | 100 % | 100 % |
| PrevisionLluvia | 100 % | No aplica |
| TipoRecomendacion | 100 % | No aplica |
| Main | 95,24 % | Consultar informe individual |

La clase `ControladorRiego`, que contiene las reglas
de negocio principales del sistema, ha alcanzado una
cobertura del 100 % de instrucciones, líneas, ramas
y métodos.

En particular, los métodos `recomendarRiego` y
`esMaximaInsolacion` presentan una cobertura completa
de instrucciones y ramas.

### 5.3. Verificación automática de la cobertura

Se ha configurado JaCoCo para comprobar automáticamente
un mínimo del 80 % de cobertura de líneas durante
la fase `verify` de Maven.

La ejecución ha finalizado satisfactoriamente,
superando el umbral configurado y obteniendo además
una cobertura de ramas del 100 %.

## 6. Resultados de las técnicas de diseño de pruebas

Además de la cobertura estructural obtenida mediante
JaCoCo, se consideran las técnicas de diseño de pruebas
estudiadas en la asignatura.

| Técnica | Comprobación |
|---|---|
| Clases de equivalencia | Comprobación de entradas válidas e inválidas. |
| Valores límite | Comprobación de los límites de las condiciones. |
| Conjetura de errores | Comprobación de entradas nulas, valores no finitos y situaciones excepcionales. |
| Each Use | Evaluación mediante los casos definidos en el diseño teórico. |
| Pairwise | Evaluación mediante las combinaciones definidas en el diseño teórico. |
| Cobertura de decisiones | Cobertura global de ramas del 100 %. |
| Cobertura MC/DC | Evaluación mediante los casos específicos del diseño teórico. |

Las 376 pruebas implementadas mediante JUnit se han
ejecutado correctamente.

La cobertura Each Use, Pairwise y MC/DC debe justificarse
mediante la correspondencia entre los casos diseñados
en la memoria teórica y su implementación en JUnit,
dado que JaCoCo no proporciona directamente estas métricas.

## 7. Análisis de los resultados

Los resultados obtenidos muestran que las 376 pruebas
unitarias se han ejecutado correctamente, sin fallos
ni errores.

La cobertura global de líneas alcanza el 98,73 %,
mientras que la cobertura de ramas alcanza el 100 %,
superando los mínimos exigidos.

La clase `ControladorRiego`, responsable de la lógica
de negocio, presenta una cobertura completa de
instrucciones, líneas, ramas y métodos.

El código no cubierto se encuentra en la capa de
presentación, concretamente en la clase `Main`.

La ausencia de fallos durante la ejecución de las
pruebas no garantiza por sí sola la ausencia de
defectos en el programa.

Por este motivo, los resultados deben analizarse
junto con las técnicas de diseño utilizadas y los
requisitos originales del problema.

## 8. Evidencias de ejecución

Los informes y las capturas correspondientes a la
ejecución de las pruebas se encuentran almacenados
en el directorio `docs/pruebas` del repositorio.

### 8.1. Resultados de Maven Surefire

La siguiente captura muestra las 376 pruebas ejecutadas
correctamente, con una tasa de éxito del 100 %.

![Resultados de Surefire](https://raw.githubusercontent.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/7e6cd7c/docs/pruebas/evidencias/02-resultados-surefire.png)

### 8.2. Cobertura global de JaCoCo

La siguiente captura muestra los resultados globales
de cobertura obtenidos mediante JaCoCo.

![Cobertura global de JaCoCo](https://raw.githubusercontent.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/7e6cd7c/docs/pruebas/evidencias/01-cobertura-jacoco.png)

### 8.3. Cobertura de la lógica de negocio

La siguiente captura muestra la cobertura del 100 %
alcanzada en la clase `ControladorRiego`.

![Cobertura de ControladorRiego](https://raw.githubusercontent.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/7e6cd7c/docs/pruebas/evidencias/03-cobertura-controlador-riego.png)

### 8.4. Informes completos

- [Informe HTML de Maven Surefire](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/7e6cd7c/docs/pruebas/surefire-report.html)
- [Informes de cobertura JaCoCo](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/jacoco)
- [Capturas de las evidencias](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/evidencias)

## 9. Gestión de la configuración

Los resultados obtenidos corresponden a la implementación
de las pruebas realizada en la rama
`hotfix/testing-problema3`.

El proceso seguido ha sido:

1. Incorporación y configuración de las pruebas JUnit.
2. Ejecución y validación de las pruebas.
3. Generación de los informes de Surefire y JaCoCo.
4. Incorporación de los informes y evidencias al repositorio.
5. Registro de los cambios mediante commits.
6. Publicación de la rama hotfix en GitHub.
7. Revisión e integración de la rama hotfix en `main`.
8. Publicación de la release `v1.0.1`.
9. Revisión e integración de `main` en `develop`.
10. Documentación de los resultados en la Wiki.

El proceso de integración ha finalizado correctamente.

## 10. Enlaces

- [Repositorio del problema 3](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3)
- [Pull Requests](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/pulls)
- [Releases](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/releases)
- [Implementación de pruebas JUnit](Implementación-de-pruebas-JUnit)
- [Diseño de casos de prueba](Diseño-de-casos-de-prueba)
- [Rama de testing](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/hotfix/testing-problema3)
- [Código de las pruebas JUnit](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/src/test)
- [Informe de Surefire](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/7e6cd7c/docs/pruebas/surefire-report.html)
- [Informe de JaCoCo](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/jacoco)
- [Evidencias del testing](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/evidencias)

## 11. Conclusiones

La ejecución de las pruebas unitarias ha finalizado
satisfactoriamente, superándose las 376 pruebas
implementadas mediante JUnit.

Se ha obtenido una cobertura de instrucciones del 99 %,
una cobertura de líneas del 98,73 % y una cobertura
de ramas del 100 %, superando los requisitos mínimos
establecidos.

Además, la clase `ControladorRiego`, responsable de
la lógica de negocio, ha alcanzado una cobertura completa.

Los informes y evidencias generados permiten documentar
los resultados obtenidos y facilitar futuras tareas
de mantenimiento y pruebas de regresión.

La fase de implementación, ejecución, revisión e
integración de las pruebas se encuentra completada.

Los cambios están disponibles en las ramas `main`
y `develop`, así como en la release `v1.0.1`.

---

[Volver a la página principal](Home)