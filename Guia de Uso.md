# Guía de uso – Problema de Transporte

## ¿Cómo funciona la aplicación?

La aplicación permite ingresar los datos de un problema de transporte y obtener una solución inicial factible utilizando uno de los tres métodos disponibles: Esquina Noroeste, Costo Mínimo y Aproximación de Vogel.

Además de resolver el problema seleccionado, el sistema calcula y compara los resultados obtenidos por los tres métodos para mostrar cuál presenta el menor costo inicial.

## 1. Pantalla principal

Al ingresar a la página, el usuario encontrará una sección denominada **Matriz de transporte**.

Inicialmente, la aplicación presenta una matriz de ejemplo con tres orígenes y tres destinos. Esta matriz puede modificarse según las necesidades del problema.

Cada fila representa un origen y cada columna representa un destino.

La tabla contiene:

- **Orígenes:** lugares desde los cuales se distribuyen los productos.
- **Destinos:** lugares que necesitan recibir los productos.
- **Costos:** valor unitario de transportar una unidad desde un origen hasta un destino determinado.
- **Ofertas:** cantidad de unidades disponibles en cada origen.
- **Demandas:** cantidad de unidades que necesita recibir cada destino.

## 2. Modificación de la matriz

La aplicación permite modificar la cantidad de orígenes y destinos mediante cuatro botones:

- **+ Origen:** agrega una nueva fila a la matriz.
- **− Origen:** elimina el último origen.
- **+ Destino:** agrega una nueva columna.
- **− Destino:** elimina el último destino.

El sistema permite trabajar con un mínimo de un origen y un destino, y un máximo de doce de cada uno.

También es posible modificar los nombres de los orígenes y destinos directamente desde la tabla.

## 3. Ingreso de los datos

Una vez definida la cantidad de orígenes y destinos, el usuario debe completar los valores correspondientes.

Para cada celda de la matriz debe ingresar el costo unitario de transporte.

Además, debe completar:

- La oferta disponible de cada origen.
- La demanda correspondiente a cada destino.

Los valores ingresados deben ser numéricos, válidos y no negativos.

A medida que se modifican los datos, la aplicación actualiza automáticamente el estado del balance entre la oferta y la demanda.

## 4. Balance del problema

Antes de realizar las asignaciones, el programa compara la suma total de las ofertas con la suma total de las demandas.

Existen dos situaciones posibles:

**Problema balanceado**

Se produce cuando la oferta total es igual a la demanda total.

En este caso, no es necesario realizar modificaciones adicionales para equilibrar el problema.

**Problema no balanceado**

Se produce cuando la oferta total es diferente de la demanda total.

Para solucionar esta diferencia, la aplicación agrega automáticamente un elemento ficticio con costo unitario cero:

- Si la oferta total es mayor que la demanda total, se agrega un destino ficticio cuya demanda equivale a la diferencia.
- Si la demanda total es mayor que la oferta total, se agrega un origen ficticio cuya oferta equivale a la diferencia.

De esta manera, el problema queda balanceado y puede resolverse mediante cualquiera de los métodos disponibles.

## 5. Selección del método

Una vez ingresados los datos, el usuario debe seleccionar el método que desea utilizar en el apartado **Método**.

La aplicación dispone de tres alternativas:

### Método de la Esquina Noroeste

Este método comienza las asignaciones desde la primera celda de la matriz, ubicada en la esquina superior izquierda.

En cada paso, el programa asigna la mayor cantidad posible, teniendo en cuenta la oferta disponible del origen y la demanda del destino.

Luego avanza hacia la siguiente fila o columna según cuál de los dos valores se haya agotado.

El procedimiento continúa hasta completar todas las ofertas y demandas.

### Método de Costo Mínimo

Este método busca reducir el costo de transporte desde el comienzo de las asignaciones.

Para ello, identifica la celda que presenta el menor costo unitario entre las filas y columnas que todavía tienen oferta y demanda disponibles.

Una vez seleccionada, asigna la mayor cantidad posible y actualiza los valores restantes.

El procedimiento se repite hasta completar todas las asignaciones.

### Método de Aproximación de Vogel

Este método utiliza un sistema de penalizaciones para determinar las asignaciones.

En cada iteración:

1. Se calculan las penalizaciones de las filas y columnas que todavía tienen valores disponibles.
2. La penalización se obtiene mediante la diferencia entre los dos costos unitarios más bajos de cada fila o columna.
3. Se selecciona la fila o columna que presenta la mayor penalización.
4. Dentro de ella, se identifica la celda de menor costo.
5. Se realiza la mayor asignación posible y se actualizan la oferta y la demanda.

El procedimiento continúa hasta completar el problema.

## 6. Resolución del problema

Después de seleccionar el método, el usuario debe presionar el botón **Resolver problema**.

Al hacerlo, el sistema realiza las siguientes operaciones:

1. Comprueba que los datos ingresados sean válidos.
2. Verifica las ofertas, demandas y costos.
3. Equilibra el problema si es necesario.
4. Ejecuta el método seleccionado.
5. Calcula las asignaciones correspondientes.
6. Calcula el costo total de la solución.
7. Ejecuta también los otros dos métodos para comparar sus resultados.

Si se detecta algún dato inválido o un problema durante la resolución, la aplicación muestra un mensaje indicando el error.

## 7. Visualización de los resultados

Una vez finalizado el procedimiento, aparece una sección denominada **Resultado del método**.

En ella se presentan diferentes elementos:

### Comparación de métodos

Se muestra una tabla que contiene los tres métodos utilizados, el costo total obtenido por cada uno y la diferencia de costo respecto del mejor resultado.

El sistema identifica cuál de las soluciones iniciales presenta el menor costo y señala si el método seleccionado coincide con ese resultado.

### Matriz de asignaciones

Se presenta nuevamente la matriz de transporte, pero esta vez con las cantidades asignadas en cada celda.

Las celdas que contienen asignaciones se destacan visualmente para facilitar la interpretación de los resultados.

### Detalle de costos

Se muestra una tabla con el detalle de cada asignación realizada:

- Origen.
- Destino.
- Cantidad asignada.
- Costo unitario.
- Subtotal correspondiente a la asignación.

El subtotal se obtiene multiplicando la cantidad transportada por el costo unitario.

### Costo total

Finalmente, se presenta el costo total de la solución inicial, obtenido mediante la suma de todos los subtotales.

### Pasos realizados

La aplicación también muestra la secuencia de asignaciones que realizó el método seleccionado.

En el caso de Vogel, se presentan además las penalizaciones utilizadas durante las iteraciones.

Esto permite comprender cómo se llegó al resultado y seguir el procedimiento de resolución.

## 8. Restablecer el problema

Si el usuario desea comenzar nuevamente, puede presionar el botón **Restablecer ejemplo**.

Esta opción elimina los resultados anteriores y recupera la matriz inicial de ejemplo, con tres orígenes y tres destinos.

De esta manera, es posible ingresar nuevos datos y resolver otro problema sin necesidad de recargar la página.

## Consideración sobre los resultados

Los tres métodos permiten obtener soluciones iniciales factibles para el problema de transporte.

La comparación que realiza la aplicación permite identificar cuál de las tres soluciones obtenidas presenta el menor costo total.

Sin embargo, esto no significa necesariamente que se haya encontrado la solución óptima global del problema, ya que para comprobar la optimalidad sería necesario aplicar un procedimiento adicional de optimización.

## Finalidad de la herramienta

El objetivo principal de esta aplicación es facilitar el aprendizaje de los métodos de resolución de problemas de transporte, automatizando los cálculos y permitiendo observar tanto el procedimiento como los resultados obtenidos.

De esta forma, el usuario puede comparar los métodos, comprender sus diferencias y analizar cómo influyen en el costo total de transporte.
