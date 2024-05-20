# Descripción de estrategias usadas siendo: a-priori - pseudo-random - random

Desarrollando y comprendiendo este tipo de estrategias se evidencia como la diferencia de data abarca todo tipo de falla que se puede presentar en una aplicación.

- A-priori (Data pool):
  Este tipo de estrategia se basa en un conjunto de datos previamente definidos que se utilizan consistentemente a lo largo de las pruebas. Estos datos estan diseñados para cubrir casos específicos y conocidos, asegurando que los datos se puedan probar de manera uniforme con la aplicación de GHOST.

  - Para utilizar estos datos se utilizo "mockaroo" para poder obtener una pool de data que se pueda cargar y realizar las respectivas pruebas para cada escenario. Como se encuentran en este link: https://github.com/ajdiaz23/Pruebas_MISO4103_2024_12_Equipo_21/blob/main/cypress/cypress/fixtures/a_priori.csv

  - Y de la manera como se presenta en el siguiente link fue posible realizar e implementar la estrategia a-priori: https://github.com/ajdiaz23/Pruebas_MISO4103_2024_12_Equipo_21/blob/main/cypress/cypress/e2e/data-generation/Andres_Renteria/a-priori/scenarios11-20.cy.js

- Pseudo-random (Data pool):
  Esta estrategia genera datos de manera dinamica y aleatoria durante la ejecución de las pruebas. Utilizando bibliotecas como faker.js y el data pool generado por "mockaroo" a través de un API. Da a conocer la unión de los datos de una manera que logra potenciar y abarcar aún más el nivel de pruebas para cada escenario.
  - Podemos verificar esto en escenarios como del siguiente link: https://github.com/ajdiaz23/Pruebas_MISO4103_2024_12_Equipo_21/blob/main/cypress/cypress/e2e/data-generation/Andres_Renteria/pseudo-random/scenarios21-30.cy.js

- Random (Data Pool):
  Esta estrategia implica la creacion de escenarios de prueba completos que se generan totalmente de manera aleatoria sin tener control que información o data se genera. No solo los datos son aleatorios sino tambien las acciones y secuencias. 

  - Podemos verificarlo como se muestra en el siguiente link: https://github.com/ajdiaz23/Pruebas_MISO4103_2024_12_Equipo_21/blob/main/cypress/cypress/e2e/data-generation/Andres_Renteria/random/scenarios1-10.cy.js

# Conclusión:
  Las estrategias de data pool se integran en lso escenarios de pruebas para asegurar una cobertura completa del sistema en este caso GHOST. El uso de datos a-priori perimte validar condiciones predecibles y repetibles, mientras que la generacion de datos aleatorios dinamicos proporciona variedad y descubre problemas inesperados. Los escenarios aleatorios aseguran una amplia gama de pruebas bajo diferentes condiciones ya que cotribuyen  a su manera hacia verificar la integración de la robustez y fiabilidad del software.
  