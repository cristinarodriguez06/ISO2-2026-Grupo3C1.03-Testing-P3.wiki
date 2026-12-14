# Documentación y entrega

## 1. Información general

- **Asignatura:** Ingeniería del Software II.
- **Curso académico:** 2026/2027.
- **Grupo:** 3C1.03.
- **Trabajo:** Segundo trabajo teórico y segunda parte de las prácticas.
- **Problema 3:** Sistema de recomendaciones de riego de invernaderos.

## 2. Documentación del proyecto

La documentación del problema 3 se organiza mediante el
repositorio GitHub, su Wiki y la memoria del trabajo teórico.

| Documento | Descripción |
|---|---|
| Enunciado oficial | Requisitos del problema e instrucciones de realización y entrega. |
| README.md | Información general, organización, implementación y decisiones de diseño. |
| Wiki | Documentación detallada de las diferentes fases del proyecto. |
| Memoria teórica | Diseño, análisis y justificación de los casos de prueba. |
| Informe Surefire | Resultados de la ejecución de las pruebas unitarias. |
| Informe JaCoCo | Resultados del análisis de cobertura del código. |
| Evidencias de testing | Capturas de los resultados de ejecución y cobertura. |
| Fichero casos.csv | Datos utilizados en la implementación de los casos de prueba. |
| Releases | Versiones publicadas del proyecto y descripción de los cambios. |

## 3. Entrega del trabajo teórico

Según las últimas instrucciones proporcionadas por los
profesores, el coordinador del grupo debe entregar un
único documento mediante la actividad de Moodle
"Subir Trabajo Teoría 2".

Este documento debe contener tres apartados principales,
uno por cada problema asignado al grupo.

La documentación correspondiente al problema 3 debe incluir:

- Identificación de los integrantes y usuarios de GitHub.
- Reparto real de las responsabilidades.
- Enlace al repositorio público.
- Descripción y justificación del programa.
- Pseudocódigo.
- Identificación de las unidades de prueba.
- Identificación de las variables de prueba.
- Clases de equivalencia, valores límite y conjetura de errores.
- Número máximo de combinaciones.
- Diseño de pruebas Each Use.
- Diseño de pruebas Pairwise.
- Cobertura de decisiones.
- Cobertura MC/DC.
- Conclusiones.
- Declaración detallada del uso de inteligencia artificial.

La memoria debe ser autosuficiente y contener las
explicaciones necesarias para comprender el trabajo.

Los enlaces al repositorio y a la Wiki constituyen
documentación complementaria y no sustituyen el
contenido de la memoria.

## 4. Entrega de la parte de laboratorio

La parte de laboratorio comprende la implementación
y ejecución de los casos de prueba diseñados durante
el trabajo teórico.

Para ello se han utilizado las siguientes tecnologías:

- Java 21.
- JUnit 5.
- Maven.
- Maven Surefire.
- Maven Surefire Report.
- JaCoCo.

La entrega debe permitir comprobar:

- La correspondencia entre los casos diseñados y los
  casos implementados.
- La correcta ejecución de las pruebas.
- Los resultados obtenidos mediante Surefire.
- La cobertura alcanzada mediante JaCoCo.
- El cumplimiento del mínimo del 80 % de cobertura
  de líneas y ramas establecido para el proyecto.
- La cobertura de la lógica de negocio.
- La gestión de la configuración mediante Git y GitHub.

### 4.1. Resultados obtenidos

La ejecución de las pruebas mediante `mvn clean verify`
ha finalizado correctamente con el resultado
`BUILD SUCCESS`.

| Indicador | Resultado |
|---|---:|
| Pruebas ejecutadas | 376 |
| Pruebas superadas | 376 |
| Fallos | 0 |
| Errores | 0 |
| Pruebas omitidas | 0 |
| Tasa de éxito | 100 % |
| Cobertura de instrucciones | 99 % |
| Cobertura de líneas | 98,73 % |
| Cobertura de ramas | 100 % |
| Cobertura de ControladorRiego | 100 % |

Se han superado los porcentajes mínimos de cobertura
exigidos y se ha alcanzado una cobertura completa
en la clase principal de la lógica de negocio.

### 4.2. Organización de los informes y evidencias

Los informes generados durante la ejecución de las
pruebas se encuentran en el directorio `docs/pruebas`,
con la siguiente estructura:

    docs/pruebas/
    ├── jacoco/
    ├── surefire-report.html
    └── evidencias/
        ├── 01-cobertura-jacoco.png
        ├── 02-resultados-surefire.png
        └── 03-cobertura-controlador-riego.png

Los resultados detallados se encuentran documentados
en las siguientes páginas de la Wiki:

- [Implementación de pruebas JUnit](Implementación-de-pruebas-JUnit)
- [Resultados del testing](Resultados-del-testing)

## 5. Gestión de la configuración

El desarrollo del proyecto se organiza mediante ramas,
commits, Pull Requests, etiquetas y releases.

### 5.1. Ramas

| Rama | Finalidad |
|---|---|
| `develop` | Desarrollo e integración del proyecto. |
| `main` | Almacenamiento de las versiones estables. |
| `hotfix/testing-problema3` | Incorporación, configuración y validación de las pruebas unitarias. |

### 5.2. Flujo de trabajo realizado

Durante la fase de testing se han realizado los
siguientes pasos:

1. Actualización de la rama `develop`.
2. Creación de la rama `hotfix/testing-problema3`.
3. Configuración de JUnit, Surefire y JaCoCo.
4. Incorporación de las pruebas JUnit y del fichero CSV.
5. Ejecución de las pruebas mediante Maven.
6. Verificación de los resultados y de la cobertura.
7. Generación de los informes y evidencias.
8. Registro de los cambios mediante commits.
9. Publicación de la rama hotfix en GitHub.
10. Revisión e integración de la rama hotfix en `main`.
11. Publicación de la release `v1.0.1`.
12. Revisión e integración de `main` en `develop`.
13. Actualización de la documentación de la Wiki.

Las Pull Requests han sido revisadas e integradas,
completando el flujo de gestión de la configuración.

### 5.3. Commits de la fase de testing

| Commit | Descripción |
|---|---|
| `8cd80e4` | Configuración de JUnit, Surefire y JaCoCo para P3. |
| `8048dd4` | Incorporación de las pruebas JUnit y los casos de prueba del P3. |
| `7e6cd7c` | Incorporación de los informes de testing y evidencias de cobertura del P3. |

La separación de los cambios en diferentes commits
facilita su revisión, identificación y trazabilidad.

## 6. Gestión de versiones

| Versión | Contenido |
|---|---|
| v1.0.0 | Implementación inicial del sistema de recomendaciones de riego. |
| v1.0.1 | Incorporación de las pruebas unitarias, configuración de cobertura e informes de ejecución. |

Las versiones estables se publican mediante GitHub
Releases a partir de la rama `main`.

La versión `v1.0.1`, correspondiente a la incorporación
de las pruebas unitarias, los informes y las evidencias
de cobertura, ha sido publicada correctamente.

- [Release v1.0.1](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/releases/tag/v1.0.1)

## 7. Acceso al repositorio

El repositorio del problema 3 es público para facilitar
la consulta y evaluación del trabajo realizado.

El profesor de prácticas debe disponer de acceso como
colaborador, según las instrucciones de entrega.

El repositorio permite consultar el código fuente,
las pruebas implementadas, el historial de cambios,
las Pull Requests y los informes de testing.

## 8. Enlaces de documentación

### 8.1. Documentación general

- [Repositorio del problema 3](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3)
- [README del proyecto](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/develop/README.md)
- [Enunciado oficial](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/develop/Enunciado.pdf)
- [Código fuente](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/develop/src/main/java)
- [Wiki del proyecto](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/wiki)

### 8.2. Gestión de la configuración

- [Ramas del repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/branches)
- [Rama de testing](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/hotfix/testing-problema3)
- [Pull Requests](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/pulls)
- [Releases del proyecto](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/releases)

### 8.3. Pruebas e informes

- [Código de las pruebas JUnit](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/src/test)
- [Fichero de casos de prueba CSV](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/7e6cd7c/src/test/resources/casos.csv)
- [Informe de Maven Surefire](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/7e6cd7c/docs/pruebas/surefire-report.html)
- [Informes de cobertura JaCoCo](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/jacoco)
- [Evidencias del testing](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/7e6cd7c/docs/pruebas/evidencias)

### 8.4. Documentación de la Wiki

- [Organización del equipo](Organización-del-equipo)
- [Descripción del problema](Descripción-del-problema)
- [Implementación y decisiones de diseño](Implementación-y-decisiones-de-diseño)
- [Diseño de casos de prueba](Diseño-de-casos-de-prueba)
- [Implementación de pruebas JUnit](Implementación-de-pruebas-JUnit)
- [Resultados del testing](Resultados-del-testing)
- [Uso de inteligencia artificial](Uso-de-inteligencia-artificial)

El enlace a la memoria teórica definitiva se incorporará
cuando se encuentre disponible para su publicación.

## 9. Estado de la entrega

| Actividad | Estado |
|---|---|
| Incorporación de las pruebas JUnit | Completada |
| Configuración de Maven | Completada |
| Ejecución de las pruebas | Completada |
| Cobertura mínima del 80 % | Alcanzada |
| Generación de informes Surefire y JaCoCo | Completada |
| Incorporación de evidencias | Completada |
| Publicación de la rama hotfix | Completada |
| Creación y revisión de Pull Requests | Completada |
| Integración en main | Completada |
| Publicación de la release v1.0.1 | Completada |
| Integración en develop | Completada |
| Documentación de la fase de testing en la Wiki | Completada |
| Verificación de la correspondencia con el diseño teórico | Pendiente de confirmar |

## 10. Conclusiones

La documentación del proyecto permite mantener la
trazabilidad entre los requisitos, la implementación,
el diseño de los casos de prueba y su ejecución.

La utilización de GitHub, junto con las técnicas de
testing estudiadas en la asignatura, facilita la
organización del trabajo, el control de versiones
y la evaluación de la calidad del software.

La ejecución de las 376 pruebas ha finalizado
satisfactoriamente, alcanzando una cobertura de
líneas del 98,73 % y una cobertura de ramas del 100 %.

Los informes y evidencias obtenidos permiten justificar
los resultados de la fase de testing y facilitan
futuras tareas de mantenimiento y pruebas de regresión.

---

[Volver a la página principal](Home)