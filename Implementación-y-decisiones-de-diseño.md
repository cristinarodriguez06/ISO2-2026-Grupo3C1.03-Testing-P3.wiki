
# Implementación y decisiones de diseño

## 1. Arquitectura del proyecto

El sistema se ha implementado utilizando Java 21 y Maven,
separando la lógica de negocio de la capa de presentación.

Esta organización facilita el mantenimiento del código,
la comprensión de las reglas de negocio y la realización
de pruebas unitarias independientes.

## 2. Estructura del código fuente

    src/main/java/es/uclm/esi/iso2/
    ├── dominio/
    │   ├── CondicionesAmbientales.java
    │   ├── ControladorRiego.java
    │   ├── PrevisionLluvia.java
    │   └── TipoRecomendacion.java
    └── presentacion/
        └── Main.java

## 3. Descripción de las clases

### 3.1. CondicionesAmbientales

Esta clase representa las condiciones ambientales necesarias
para determinar una recomendación de riego.

Contiene cuatro atributos privados e inmutables:

| Atributo | Tipo | Descripción |
|---|---|---|
| humedad | double | Porcentaje de humedad del suelo. |
| temperatura | double | Temperatura ambiente en grados Celsius. |
| previsionLluvia | PrevisionLluvia | Previsión meteorológica. |
| hora | LocalTime | Hora de consulta. |

El constructor realiza las siguientes validaciones:

- La humedad debe ser un número finito.
- La humedad debe estar comprendida entre 0 y 100.
- La temperatura debe ser un número finito.
- La temperatura no puede ser inferior a -273.15 °C.
- La previsión meteorológica no puede ser nula.
- La hora no puede ser nula.

Cuando alguno de estos requisitos no se cumple, se lanza
una excepción IllegalArgumentException.

La clase proporciona los siguientes métodos de consulta:

- getHumedad().
- getTemperatura().
- getPrevisionLluvia().
- getHora().

No se proporcionan métodos modificadores, evitando que
las condiciones ambientales puedan alterarse después
de su creación.

### 3.2. ControladorRiego

Esta clase contiene la lógica de negocio del sistema.

Su responsabilidad consiste en analizar las condiciones
ambientales recibidas y determinar la recomendación
correspondiente.

#### Método recomendarRiego

    public TipoRecomendacion recomendarRiego(
        CondicionesAmbientales datos)

Recibe un objeto CondicionesAmbientales y devuelve un
valor del enumerado TipoRecomendacion.

En primer lugar, comprueba que el objeto recibido no
sea nulo. Posteriormente, obtiene los datos ambientales
y evalúa las reglas de negocio siguiendo un orden de
prioridad determinado.

#### Método esMaximaInsolacion

    public boolean esMaximaInsolacion(LocalTime hora)

Determina si la hora recibida pertenece a la franja
de máxima insolación.

El intervalo utilizado es [12:00, 16:00).

Por tanto, las 12:00 están incluidas y las 16:00
están excluidas.

La separación de esta comprobación en un método
independiente facilita su reutilización y testing.

Este método presupone que recibe una hora no nula.
La validación de la hora se realiza en el constructor
de CondicionesAmbientales durante el flujo habitual
del programa.

### 3.3. PrevisionLluvia

Enumerado que representa los posibles estados de
la previsión meteorológica:

- SIN_LLUVIA.
- LLUVIA_PROXIMAS_24H.
- LLUVIA_INMINENTE.

La utilización de un enumerado evita introducir
estados meteorológicos arbitrarios y facilita
la identificación de clases de equivalencia.

### 3.4. TipoRecomendacion

Enumerado que representa las posibles respuestas
del sistema:

- RIEGO_INTENSO.
- RIEGO_LIGERO.
- NO_REGAR.
- DRENAJE_EMERGENCIA.
- POSPONER_RIEGO.
- RIEGO_CRITICO.

Su utilización permite representar los resultados
mediante valores definidos y facilita las
comparaciones en las pruebas unitarias.

### 3.5. Main

La clase Main pertenece a la capa de presentación.

Su función consiste en crear diferentes condiciones
ambientales, invocar al controlador y mostrar por
consola las recomendaciones obtenidas.

Se incluyen seis comprobaciones manuales, una por
cada recomendación posible.

La lógica de negocio no se implementa en esta clase,
sino que se delega en ControladorRiego.

## 4. Orden de evaluación de las reglas de negocio

Las reglas de negocio se evalúan siguiendo el
siguiente orden:

| Prioridad | Regla | Resultado |
|---|---|---|
| 1 | Humedad > 60 y temperatura < 5 | DRENAJE_EMERGENCIA |
| 2 | Humedad < 40 y lluvia inminente | NO_REGAR |
| 3 | Máxima insolación y humedad < 10 | RIEGO_CRITICO |
| 4 | Humedad < 20, temperatura > 25 y sin lluvia | RIEGO_INTENSO o POSPONER_RIEGO |
| 5 | Humedad entre 20 y 40, temperatura > 25 y sin lluvia | RIEGO_LIGERO o POSPONER_RIEGO |
| 6 | Ninguna condición anterior satisfecha | NO_REGAR |

El controlador devuelve el resultado correspondiente
a la primera regla que se cumple.

En las reglas de riego intenso y ligero se comprueba
adicionalmente si existe máxima insolación. En ese
caso se devuelve POSPONER_RIEGO.

Esta organización garantiza que, para cada conjunto
válido de condiciones ambientales, el sistema
devuelva una única recomendación.

## 5. Decisiones de diseño

Durante la implementación se han identificado
situaciones que requieren concretar el comportamiento
del sistema.

### DD01. Validación de la humedad

Se establece que la humedad debe estar comprendida
entre el 0 % y el 100 %, incluyendo ambos extremos.

### DD02. Validación de la temperatura

Se establece como límite inferior el cero absoluto,
correspondiente a -273.15 °C.

No se establece un límite superior específico,
aunque únicamente se permiten valores finitos.

### DD03. Tratamiento de valores especiales

Se rechazan los valores NaN, infinito positivo
e infinito negativo en las variables numéricas.

También se rechazan los valores nulos en los
objetos de entrada correspondientes.

### DD04. Límites del riego ligero

Se considera que el intervalo de humedad para
el riego ligero incluye tanto el 20 % como el 40 %.

### DD05. Franja de máxima insolación

Se incluye la hora 12:00 y se excluye la hora 16:00.

Esta decisión permite determinar de forma inequívoca
el comportamiento del sistema en los límites horarios.

### DD06. Prioridad del drenaje de emergencia

El drenaje de emergencia se evalúa antes que
el resto de las recomendaciones.

### DD07. Prioridad de la lluvia inminente

Si la humedad es inferior al 40 % y existe lluvia
inminente, se devuelve NO_REGAR, incluso cuando
podría activarse el protocolo de riego crítico.

### DD08. Activación del riego crítico

Durante la máxima insolación, una humedad inferior
al 10 % permite activar el riego crítico sin exigir
una temperatura superior a 25 °C.

También puede activarse cuando existe previsión
de lluvia no inminente.

La lluvia inminente mantiene prioridad sobre
esta recomendación.

### DD09. Aplazamiento del riego

La recomendación POSPONER_RIEGO se devuelve únicamente
cuando las condiciones ambientales justifican un
riego ordinario y existe máxima insolación.

### DD10. Comportamiento por defecto

Si ninguna de las reglas anteriores se cumple,
el sistema devuelve NO_REGAR.

Estas decisiones constituyen hipótesis de diseño
adoptadas para concretar las situaciones ambiguas
del enunciado y deberán mantenerse coherentes con
el diseño de los casos de prueba.

## 6. Principios de diseño aplicados

### Principio de responsabilidad única (SRP)

Cada clase tiene una responsabilidad diferenciada:

- CondicionesAmbientales: representación y validación
  de los datos ambientales.
- ControladorRiego: evaluación de las reglas de negocio.
- PrevisionLluvia: representación de los estados meteorológicos.
- TipoRecomendacion: representación de los resultados.
- Main: presentación y comprobación manual.

### Encapsulamiento e inmutabilidad

Los atributos de CondicionesAmbientales son privados
y finales.

El acceso a los datos se realiza mediante métodos
de consulta, evitando modificaciones posteriores.

### Bajo acoplamiento

La lógica de negocio se encuentra separada de la
presentación, por lo que puede comprobarse sin
necesidad de ejecutar la aplicación completa.

### Alta cohesión

Las operaciones de cada clase se encuentran
relacionadas con su responsabilidad principal.

### Testabilidad

La implementación facilita la realización de pruebas
unitarias debido a que:

- Los métodos reciben entradas explícitas.
- Los resultados son deterministas.
- No se utilizan bases de datos.
- No se requieren conexiones externas.
- No se depende de la hora real del sistema.
- No se requiere una interfaz gráfica.
- Las excepciones pueden comprobarse de forma independiente.

## 7. Compilación y ejecución

El proyecto se gestiona mediante Maven.

Para compilar:

    mvn compile

Para ejecutar la aplicación:

    java -cp target/classes es.uclm.esi.iso2.presentacion.Main

## 8. Comprobaciones manuales

| Humedad | Temperatura | Previsión | Hora | Resultado esperado |
|---|---|---|---|---|
| 15 | 30 | SIN_LLUVIA | 10:00 | RIEGO_INTENSO |
| 30 | 30 | SIN_LLUVIA | 10:00 | RIEGO_LIGERO |
| 25 | 30 | LLUVIA_INMINENTE | 10:00 | NO_REGAR |
| 75 | 2 | SIN_LLUVIA | 10:00 | DRENAJE_EMERGENCIA |
| 15 | 30 | SIN_LLUVIA | 14:00 | POSPONER_RIEGO |
| 5 | 30 | SIN_LLUVIA | 14:00 | RIEGO_CRITICO |

Estas comprobaciones permiten verificar inicialmente
las seis recomendaciones del sistema, aunque no
sustituyen al conjunto de pruebas unitarias
diseñado para el trabajo teórico y de laboratorio.

## 9. Código fuente

- [Paquete dominio](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/develop/src/main/java/es/uclm/esi/iso2/dominio)
- [Paquete presentacion](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/tree/develop/src/main/java/es/uclm/esi/iso2/presentacion)
- [Configuración Maven](https://github.com/cristinarodriguez06/ISO2-2026-Grupo3C1.03-Testing-P3/blob/develop/pom.xml)

---

[Volver a la página principal](Home)
