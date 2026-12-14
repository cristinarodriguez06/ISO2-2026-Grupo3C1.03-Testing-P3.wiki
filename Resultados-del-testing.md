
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

    mvn clean test

Para ejecutar las pruebas, generar el informe de
cobertura y verificar los umbrales establecidos:

    mvn clean verify

Para generar el informe de ejecución de Surefire:

    mvn surefire-report:report-only

La ejecución definitiva deberá finalizar con
BUILD SUCCESS y cumplir los requisitos de cobertura.

## 4. Resultados de Maven Surefire

Maven Surefire permite comprobar el resultado de
la ejecución de las pruebas unitarias.

### 4.1. Resultados generales

| Indicador | Resultado definitivo |
|---|---|
| Pruebas ejecutadas | Pendiente |
| Pruebas superadas | Pendiente |
| Fallos | Pendiente |
| Errores | Pendiente |
| Pruebas omitidas | Pendiente |
| Porcentaje de éxito | Pendiente |
| Tiempo de ejecución | Pendiente |
| Resultado de Maven | Pendiente |

### 4.2. Resultados por clase

| Clase de prueba | Pruebas | Fallos | Errores |
|---|---|---|---|
| CondicionesAmbientalesTest | Pendiente | Pendiente | Pendiente |
| ControladorRiegoTest | Pendiente | Pendiente | Pendiente |
| MainTest | Pendiente | Pendiente | Pendiente |
| Total | Pendiente | Pendiente | Pendiente |

La estructura de esta tabla se adaptará a las clases
de prueba incluidas en la implementación definitiva.

## 5. Resultados de cobertura JaCoCo

JaCoCo permite evaluar qué partes del código fuente
han sido ejecutadas durante las pruebas unitarias.

### 5.1. Cobertura global

| Métrica | Cobertura obtenida | Mínimo exigido | Cumplimiento |
|---|---|---|---|
| Instrucciones | Pendiente | No establecido | Pendiente |
| Líneas | Pendiente | 80 % | Pendiente |
| Ramas | Pendiente | 80 % | Pendiente |
| Métodos | Pendiente | No establecido | Pendiente |
| Clases | Pendiente | No establecido | Pendiente |

### 5.2. Cobertura por clase

| Clase | Cobertura de líneas | Cobertura de ramas |
|---|---|---|
| CondicionesAmbientales | Pendiente | Pendiente |
| ControladorRiego | Pendiente | Pendiente |
| PrevisionLluvia | Pendiente | Pendiente |
| TipoRecomendacion | Pendiente | Pendiente |
| Main | Pendiente | Pendiente |

Se prestará especial atención a la cobertura de
ControladorRiego, dado que contiene las reglas de
negocio principales del sistema.

En las clases sin decisiones, la cobertura de ramas
se indicará como no aplicable cuando corresponda.

### 5.3. Verificación automática de la cobertura

La configuración definitiva de JaCoCo deberá establecer
un mínimo del 80 % de cobertura de líneas y ramas.

La opción haltOnFailure deberá establecerse a true,
provocando un fallo en la construcción del proyecto
cuando no se alcancen los umbrales configurados.

## 6. Resultados de las técnicas de diseño de pruebas

Además de la cobertura estructural obtenida mediante
JaCoCo, se analizará el cumplimiento de las técnicas
de diseño de pruebas estudiadas en la asignatura.

| Técnica | Resultado definitivo |
|---|---|
| Clases de equivalencia | Pendiente |
| Valores límite | Pendiente |
| Conjetura de errores | Pendiente |
| Each Use | Pendiente |
| Pairwise | Pendiente |
| Cobertura de decisiones | Pendiente |
| Cobertura MC/DC | Pendiente |

Los resultados deberán justificarse mediante los
casos de prueba diseñados en la memoria teórica
y su implementación correspondiente en JUnit.

La cobertura Each Use, Pairwise y MC/DC se analizará
de forma independiente, dado que JaCoCo no proporciona
directamente estas métricas.

## 7. Análisis de los resultados

Una vez ejecutadas las pruebas definitivas, se
analizarán los siguientes aspectos:

- Cumplimiento de las reglas de negocio.
- Validación de las condiciones ambientales.
- Comportamiento ante entradas incorrectas.
- Tratamiento de excepciones.
- Comportamiento en los valores límite.
- Resolución de conflictos entre reglas.
- Cobertura de la lógica de negocio.
- Identificación de código no cubierto.
- Justificación de las condiciones no alcanzables.
- Correspondencia entre los casos diseñados y ejecutados.

La ausencia de fallos durante la ejecución de las
pruebas no garantiza por sí sola la ausencia de
defectos en el programa.

Por este motivo, los resultados deberán analizarse
junto con las técnicas de diseño utilizadas y los
requisitos originales del problema.

## 8. Evidencias de ejecución

En este apartado se incorporarán las evidencias
correspondientes a la versión definitiva:

- Resultado de mvn clean verify.
- Informe HTML de Maven Surefire.
- Informes de ejecución de las pruebas.
- Informe HTML de JaCoCo.
- Cobertura global del proyecto.
- Cobertura individual de las clases.
- Pull Requests de integración.
- Release v1.0.1.

## 9. Gestión de la configuración

Los resultados definitivos deberán corresponder
a la versión del código integrada mediante la rama
hotfix/pruebas-junit.

El proceso de publicación comprende:

1. Ejecución y validación de las pruebas en hotfix.
2. Revisión del Pull Request.
3. Integración de las pruebas en main.
4. Publicación de la release v1.0.1.
5. Integración de las pruebas en develop.
6. Publicación de los informes y resultados en la Wiki.

## 10. Enlaces

- [Repositorio del problema 3](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3)
- [Pull Requests](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/pulls)
- [Releases](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/releases)
- [Implementación de pruebas JUnit](Implementación-de-pruebas-JUnit)
- [Diseño de casos de prueba](Diseño-de-casos-de-prueba)

Los enlaces directos a los informes de Surefire y
JaCoCo se incorporarán tras la publicación definitiva.

## 11. Conclusiones

La evaluación final del testing se realizará teniendo
en cuenta los resultados de ejecución, los porcentajes
de cobertura alcanzados y el cumplimiento de las
técnicas de diseño de pruebas.

La conclusión definitiva se incorporará cuando se
hayan ejecutado, revisado e integrado las pruebas
correspondientes a la release v1.0.1.

---

[Volver a la página principal](Home)
