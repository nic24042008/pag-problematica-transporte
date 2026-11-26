# Problema de Transporte

Aplicación web desarrollada como herramienta educativa para resolver problemas de transporte, permitiendo organizar los datos de un problema y obtener soluciones iniciales mediante diferentes métodos de investigación operativa.

El proyecto busca facilitar la comprensión y resolución de este tipo de problemas, automatizando los cálculos y mostrando de manera clara las asignaciones realizadas, los costos correspondientes y los resultados obtenidos.

## Métodos de resolución

La aplicación cuenta con tres métodos para obtener una solución inicial factible:

- **Esquina Noroeste:** realiza las asignaciones comenzando desde la primera celda de la matriz y avanzando según la oferta y la demanda disponible.
- **Costo Mínimo:** selecciona en cada paso la celda con el menor costo unitario disponible.
- **Aproximación de Vogel:** utiliza penalizaciones calculadas a partir de las diferencias entre los costos para determinar dónde realizar las asignaciones.

## Funcionalidades

- Carga y edición de nombres de orígenes y destinos.
- Ingreso de ofertas, demandas y costos unitarios.
- Posibilidad de agregar o eliminar orígenes y destinos.
- Validación de los datos ingresados.
- Detección automática de problemas balanceados y no balanceados.
- Incorporación automática de un origen o destino ficticio con costo cero cuando es necesario equilibrar el problema.
- Resolución mediante los tres métodos disponibles.
- Visualización de las asignaciones realizadas en la matriz.
- Detalle de los cálculos y costos de cada asignación.
- Cálculo del costo total de cada solución inicial.
- Comparación de los resultados obtenidos por los tres métodos.

## Tecnologías utilizadas

- **HTML5:** estructura y organización de la página.
- **CSS3:** diseño visual y estilos de la interfaz.
- **JavaScript:** lógica de funcionamiento, validaciones y algoritmos de resolución.

## Organización del proyecto

- `index.html`: estructura principal de la aplicación.
- `transporte-styles.css`: estilos y diseño de la interfaz.
- `app.js`: inicialización y coordinación de las funcionalidades.
- `js/`: contiene los módulos de JavaScript encargados del funcionamiento del sistema.
  - `transporte-modelo.js`: administración y validación de los datos.
  - `transporte-tabla.js`: generación y actualización de la matriz.
  - `transporte-resultados.js`: presentación de los resultados.
  - `transporte-resolver.js`: coordinación de los métodos y resolución del problema.
  - `metodos/`: contiene los algoritmos de Esquina Noroeste, Costo Mínimo y Vogel.
- `assets/`: recursos gráficos utilizados en la página.

## Ejecución del proyecto

La aplicación funciona directamente desde el navegador, por lo que no requiere instalaciones adicionales ni dependencias externas.

Para utilizarla localmente, basta con descargar o clonar el repositorio y abrir el archivo `index.html` en un navegador web.

## Proyecto académico

Desarrollado en el marco de la materia **Investigación Operativa**, como herramienta de apoyo para el estudio y la resolución de problemas de transporte.

**E.E.S.T. N.º 2 – Valentín Alsina**.
