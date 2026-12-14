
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

Para ello se utilizan las siguientes tecnologías:

- JUnit 5.
- Maven.
- Maven Surefire.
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

Los resultados definitivos se documentarán en las
páginas correspondientes de esta Wiki.

## 5. Gestión de la configuración

Siguiendo el flujo de trabajo indicado por la profesora,
el desarrollo se organiza mediante ramas, Pull Requests,
etiquetas y releases.

### Ramas

| Rama | Finalidad |
|---|---|
| develop | Desarrollo e integración del proyecto. |
| main | Almacenamiento de las versiones estables. |
| hotfix/pruebas-junit | Implementación y validación de las pruebas unitarias. |

### Flujo de integración

1. Implementación inicial del programa en develop.
2. Creación de main a partir de la implementación inicial.
3. Publicación de la release v1.0.0.
4. Creación de una rama hotfix desde main.
5. Implementación y ejecución de las pruebas JUnit.
6. Revisión e integración del hotfix en main mediante Pull Request.
7. Publicación de la release v1.0.1.
8. Integración del hotfix en develop mediante Pull Request.
9. Publicación de los resultados en la Wiki.

Los Pull Requests deberán revisarse por otro integrante
del equipo antes de su integración.

## 6. Gestión de versiones

| Versión | Contenido |
|---|---|
| v1.0.0 | Implementación inicial del sistema de recomendaciones de riego. |
| v1.0.1 | Incorporación de las pruebas unitarias, configuración de cobertura e informes de ejecución. |

Las versiones se publican mediante GitHub Releases
a partir de la rama main.

## 7. Acceso al repositorio

El repositorio del problema 3 es público para facilitar
la consulta y evaluación del trabajo realizado.

El profesor de prácticas debe disponer de acceso como
colaborador, según las instrucciones de entrega.

## 8. Enlaces de documentación

- [Repositorio del problema 3](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3)
- [README del proyecto](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/develop/README.md)
- [Enunciado oficial](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/develop/Enunciado.pdf)
- [Código fuente](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/develop/src/main/java)
- [Ramas del repositorio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/branches)
- [Pull Requests](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/pulls)
- [Releases del proyecto](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/releases)
- [Wiki del proyecto](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/wiki)

El enlace a la memoria teórica definitiva y los informes
de testing se incorporarán una vez completados y revisados.

## 9. Conclusiones

La documentación del proyecto permite mantener la
trazabilidad entre los requisitos, la implementación,
el diseño de los casos de prueba y su ejecución.

La utilización de GitHub, junto con las técnicas de
testing estudiadas en la asignatura, facilita la
organización del trabajo, el control de versiones
y la evaluación de la calidad del software.

---

[Volver a la página principal](Home)
