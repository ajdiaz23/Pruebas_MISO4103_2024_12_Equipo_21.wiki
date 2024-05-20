# Descripción de estrategias usadas siendo: a-priori - pseudo-random - random

Desarrollando y comprendiendo este tipo de estrategias se evidencia como la diferencia de data abarca todo tipo de falla que se puede presentar en una aplicación.

- A-priori (Data pool):
  Este tipo de estrategia se basa en un conjunto de datos previamente definidos que se utilizan consistentemente a lo largo de las pruebas. Estos datos estan diseñados para cubrir casos específicos y conocidos, asegurando que los datos se puedan probar de manera uniforme con la aplicación de GHOST.

  - Para utilizar estos datos se utilizo "mockaroo" para poder obtener una pool de data que se pueda cargar y realizar las respectivas pruebas para cada escenario. Como se encuentran en este link: https://github.com/ajdiaz23/Pruebas_MISO4103_2024_12_Equipo_21/blob/main/cypress/cypress/fixtures/a_priori.csv

  - Y de la manera como se presenta en el siguiente link fue posible realizar e implementar la estrategia a-priori: https://github.com/ajdiaz23/Pruebas_MISO4103_2024_12_Equipo_21/blob/main/cypress/cypress/e2e/data-generation/Andres_Renteria/a-priori/scenarios11-20.cy.js

- Pseudo-random (Data pool):
  Esta estrategia genera datos de manera dinamica y aleatoria durante la ejecución de las pruebas. 