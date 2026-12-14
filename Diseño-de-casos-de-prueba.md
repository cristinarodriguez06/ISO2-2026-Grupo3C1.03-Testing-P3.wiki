
# Diseño de casos de prueba

## 1. Introducción

El diseño de los casos de prueba del problema 3 se realiza
aplicando las técnicas estudiadas en el Tema 4 de Gestión
de Pruebas de Ingeniería del Software II.

El objetivo es comprobar el correcto funcionamiento del
sistema de recomendaciones de riego, identificando posibles
errores y verificando el cumplimiento de las reglas de negocio.

## 2. Pseudocódigo del programa

El pseudocódigo permite representar la lógica del programa
e identificar las condiciones y decisiones que deben
comprobarse mediante las pruebas.

La lógica del sistema se encuentra principalmente en
la clase ControladorRiego.

## 3. Identificación de las unidades de prueba

Las principales unidades de prueba identificadas son:

| Clase | Unidad de prueba |
|---|---|
| CondicionesAmbientales | Constructor |
| CondicionesAmbientales | Métodos de consulta |
| ControladorRiego | recomendarRiego() |
| ControladorRiego | esMaximaInsolacion() |
| Main | main() |

Las pruebas se centran especialmente en la validación
de las entradas y en la lógica de negocio.

## 4. Identificación de variables

| Variable | Tipo | Dominio válido |
|---|---|---|
| Humedad | double | Valores finitos entre 0 y 100 |
| Temperatura | double | Valores finitos mayores o iguales a -273.15 |
| Previsión de lluvia | PrevisionLluvia | Tres estados meteorológicos |
| Hora | LocalTime | Hora válida no nula |

La variable de salida corresponde al enumerado
TipoRecomendacion, que contiene las seis posibles
recomendaciones del sistema.

## 5. Clases de equivalencia, valores límite y conjetura de errores

Se identifican las clases de equivalencia válidas
e inválidas de las variables de entrada.

El análisis de valores límite presta especial atención
a los siguientes valores:

- Humedad: 0, 10, 20, 40, 60 y 100.
- Temperatura: -273.15, 5 y 25.
- Hora: 12:00 y 16:00.

Mediante la conjetura de errores se consideran situaciones
especiales como valores nulos, números no finitos,
humedades fuera de rango y temperaturas inferiores
al cero absoluto.

## 6. Número máximo de combinaciones

Se calculará el número máximo de combinaciones posibles
a partir de los valores representativos seleccionados
para cada variable de prueba.

Este cálculo permitirá valorar la necesidad de aplicar
técnicas de reducción del número de casos.

## 7. Técnica Each Use

La técnica Each Use permite garantizar que cada valor
representativo seleccionado para las variables de prueba
aparezca al menos una vez en el conjunto de casos.

Su objetivo es reducir el número de pruebas respecto
a la combinación exhaustiva.

## 8. Técnica Pairwise

La técnica Pairwise permite comprobar todas las parejas
de valores correspondientes a dos variables diferentes.

Su aplicación permite reducir el número de casos de prueba
manteniendo la cobertura de las interacciones por pares.

El diseño se realizará siguiendo el algoritmo estudiado
en clase y se contrastará mediante PICT.

## 9. Cobertura de decisiones

Se identificarán las decisiones presentes en el código
para diseñar casos que permitan obtener tanto el resultado
verdadero como el falso de cada decisión alcanzable.

Se prestará especial atención a:

- Validaciones de entrada.
- Drenaje de emergencia.
- Lluvia inminente.
- Riego crítico.
- Riego intenso.
- Riego ligero.
- Máxima insolación.

## 10. Cobertura MC/DC

Se analizarán las condiciones simples que componen
cada decisión del programa.

El objetivo será demostrar que cada condición puede
afectar de forma independiente al resultado de la
decisión correspondiente.

Las posibles condiciones cuya cobertura independiente
no sea alcanzable deberán identificarse y justificarse.

## 11. Trazabilidad de las pruebas

Los casos de prueba diseñados en la memoria teórica
deberán mantener correspondencia con los casos
implementados mediante JUnit.

Para ello se identificarán:

- Identificador del caso de prueba.
- Técnica de diseño utilizada.
- Valores de entrada.
- Resultado esperado.
- Unidad de prueba correspondiente.

## 12. Documentación del diseño definitivo

Las tablas, cálculos, conjuntos de casos de prueba,
justificaciones y conclusiones definitivas se incorporarán
a esta página una vez finalizada y revisada la memoria
teórica del problema 3.

---

[Volver a la página principal](Home)
