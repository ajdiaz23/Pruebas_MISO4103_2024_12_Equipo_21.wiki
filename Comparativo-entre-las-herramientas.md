## Kraken

|Pros|
|-|
| Compatible con varios navegadores, lo que permite realizar pruebas en una amplia gama de entornos. 
La integración con Cucumber, realmente facilita la escritura de las pruebas y las hace entendibles no solo para los testers, sino para todos los stakeholders.|
| Esta herramienta ofrece flexibilidad en la escritura y organizacion de las pruebas utilizando el elenguaje Ghirken.|
| Lo bueno tambien, esta herramientas se puede conectar o integrar con tecnologias modernas como lo es con Selenium WebDriver que facilida realizar las pruebas en un amplia variedad de plataformas y navegadores.|
| Kraken genera reportes detallados y legibles que facilitan la comprension de los resultados de las pruebas y la identificación de problemas.|

|Contras|
|-|
| Se requiere de un tiempo considerable para entender y manejar la herramienta con destreza.
No permite correr las pruebas una tras otra, los que hace que al correrse todas al tiempo terminen fallando. 
Los resultados que arroja en la terminal no son amigables y es un poco complicado hacer trazabilidad a las fallas durante la construcción de las pruebas. No cuenta con documentación tan extensa. 
Complicada para instalar y correr a la primera.
No es fácil saber cuál prueba se está ejecutando cuando se corre más de una prueba a la vez. |
|Configurar kraken y su integracion con otras herramientas se vuelve un poco complejo  a comparación con cypress|
| Revisando claramente la herramienta para darle mantenimiento continuo requiere tiempo y recursos significativos para asegurar confiabilidad y eficacia para las pruebas de los escenarios|

## Cypress

|Pros|
|-|
|Fácil de usar. Permite escribir de forma rápida.
Cuenta con una documentación completa que facilita el aprendizaje.
Su interfaz de usuario es amigable e intuitiva, lo que facilita la creación, ejecución y depuración de pruebas.
Es una herramienta muy rápida en la ejecución de pruebas.
La plataforma en la que muestra el paso a paso es muy amigable para quien observa. Se puede saber muy fácilmente en que prueba se está y qué paso de la prueba se está ejecutando. 
Los resultados que arroja en la terminal son resumidos, organizados y fácil de leer. |
|Cypress ejecuta pruebas de manera rápida y eficiente, lo cual permite realizar ciclos de retroalimentacion rapida durante el desarrollo, es decir comprende un sistema de debbuging que le permite al desarrollador  realizar cambios y ver los cambios al instante del despliegue de pruebas.|
|cypress cuenta con una documentacion detallada|


|Contras|
|-|
| Se requiere de bastante tiempo para manejar la herramienta con destreza. 
Solo es compatible con Chrome y Chromium. |
|Cypress puede estar limitado especificamente para pruebas de API o pruebas moviles|
|Cypress no ofrece soporte nativo para pruebas en navegadores moviles, eso puede limitar para algunas aplicaciones.|


## Resemble JS

|Pros|
|-|
| Esta herramienta ofrece comparación precisa de imagenes. Permite identificar y detectar hasta diferencias mas sutiles y cambios por pixel enter dos imagenes.|
| Con buen conocimiento es fácil de integrar con otras herramientas como lo fue con cypress, eso permite facilitar su uso en proyectos existentes.|
| Contiene opciones de configuración flexible para ajustar la sensibilidad de la comparación y muchos mas parametros según la necesidad.|
| Proporciona una retroalimentación visual de generación de reporte por HTML que se vuelve clara al resaltar diferencias encontradas entre las imagenes, lo que facilita la identificación y resolución de problemas.|

|Contras|
|-|
| El enfoque que lleva que es basado en imagenes puede no ser adecuada para todas las aplicaciones, especialmente si contienen contenido dinamico o generativo, eso podría producir una probabilidad alta de diferencia a la hora de comparar. |
|El rendimiento de Resemble JS cuando conlleva grandes conjuntos de imagenes puede descender.|
| Existen limitaciones en compatibilidad con algunos navegadores. Esto podría afectar la efectividad de probabilidad de comparación en diferentes aplicaciones.|
| El manejo de imágenes  de referencia cuando conlleva un gran numero de pruebas de RV  se vuelve complejo y asi mismo el consumo de recursos adicionales. |




## Backstop JS

|Pros|
|-|
| Ofrece una características avanzadas, como pruebas de regresión visual, pruebas de referencia y generación de informes detallados.|
| Su configuración inicial es relativamente simple y fácil de entender.|
| Puede integrarse con herramientas de pruebas, lo que facilita su uso.|
| Proporciona una retroalimetnación visual muy intuitiva que permite visualizar fácilmente las diferencias entre las imágenes arrojando datos específicos de los resultados de las pruebas.|
| Esta herramienta ofrece una configuración sencilla y tambien una interfaz facil de usar. Esto hace que exista una curva de aprendizaje agil para un equipo de desarrollo.|
| Proporciona informes detalladaso sobre las diferencias encontradas entre las imagenes de referencias y las imagenes de prueba, esto hace que se facilite la identificacipon de problemas con un tipo de metrica numerica y la resolución de problemas.|
| Esta herramienta permite ejecutar pruebas de RV en diferentes entornos como navegadores y dispositivos, esto hace que su cobertura sea amplia y con mayor confianza en la estabilidad de la palicación.|
|Navegando un poco mas sobre la herramienta, existen experiencias con Backstop JS en el que mencionan la facilidad de integración con herramientas de integración continua (IC) y de igual manera con github o sistemas de control de versiones, esto hace que se facilite la incorporación de pruebas de RV en pipelines y lograr así una validación constante del aspecto visual de la aplicación.|


|Contras|
|-|
| De acuerdo a los PROS, que esta herramienta ofrece una configuración sencilla, pues en la parte de configuración de escenarios, reglas de comparación y otros parametros, conlleva su complejidad ya que puede requerir un tiempo prolongado y esfuerzo con una curva de aprendizaje fuerte para lograr resultados precisos.|
|Al momento de utilizar la herramienta con altos recursos de imágenes y variedad de escenarios de prueba, puede llegar a consumir recursos significativos de hardware y tiempo de ejecución.|
|La actualización constante de imágenes de de referencia puede necesitarse para mantener la precisión de las pruebas. Esto suele darse en entornos donde la interfaz de usuario está en constante cambio.|
|Existe uan complejidad de mantenimiento cuando existan proectos de gran numero de pruebas de R. Este mantenimiento sobre todo en imagenes de referencia, la configuración y la resolución de problemas puede volverse complejos y consumir recursos adicionales. Por lo tanto, es necesario en proyectos grandes, tener en cuenta el conocimiento en esta herramienta para este tipo de manejo.|



