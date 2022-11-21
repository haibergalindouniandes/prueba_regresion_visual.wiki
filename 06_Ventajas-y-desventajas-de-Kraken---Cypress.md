# Pruebas de regresión visual


## Kraken
### Ventajas
* Maneja un lenguaje más amigable y entendible para todos los usuarios en especial para los no tecnicos.
* Permite mezclar escenarios de pruebas tanto para aplicaciones móviles como aplicaciones web.
* Genera reportes detallados, agradables visualmente y deja un registro de los diferentes pasos ejecutados a través de screenshots, se puede complementar su fucionalidad agregando codigo personalizado a los pasos de cada escenario.
* En el proceso de crear los escenarios, gracias al lenguaje natural que maneja, permite un entendimiento mayor de lo que se quiere probar y es mejor la interaccion entre el equipo(desarrollo, pruebas y negocio)

### Desventajas
* Cuenta con poca documentación y los ejemplos de uso que se encuentran en la página oficial son muy reducidos y no se encuentra documentados sobre los pasos que realizan.
* No soporta la definición de varios features a la vez, hay que utilizar uno y dentro de este montar todos los escenarios de pruebas, lo que en proyectos grandes no permitiria generar estructuras para organización de los escenarios.
* Realizar la instalación por primera vez de la herramienta resulta ser complejo, aunque existe documentación está no está actualizada y puede tener algunas variaciones con las versiones mas receientes de nodejs y optras dependencias.
* Cuando se lanza la ejecución de las pruebas como todos los escenarios quedan en el mismo archivo feature, se abre una instancia del navegador web por cada escenario, en este caso al tener los 20 escenarios de prueba se abrieron 20 instancias del navegador Chrome saturando los equipos y generando errores por time out en la ejecución de las pruebas, o saturando la capacidad de procesamiento de la maquina lo cual limita la creación de escenarios y hace que durante la ejecucion se requiera esta limpiando el archivo .feature para dejar el o los escenarios que se requieren validar.

## Cypress
### Ventajas
* Cuenta con una amplia documentación y tutoriales disponibles en línea que facilita la búsqueda de información.
* Su ejecución es rápida.
* La interfaz gráfica es simple e intuitiva.
* Permite diseñar y probar de manera sencilla diferentes tipos de test.
* Se pueden ver de forma interactiva los pasos y acciones ejecutadas durante la prueba
* Esta basado en Javascript que es un lenguaje ampliamente conocido y por ende facilita su aprendizaje para personas nuevas en el campo de pruebas de software.
* Compatible con las versiones más actualizadas de nodejs.
* Se puede extender sus funcionalidades con plugins.
* Permite realizar la captura de pantalla y vídeos de forma automática.

### Desventajas
* Los test a veces fallan aleatoriamente sin una razón aparente.
* No soporta pruebas en la que se requieren dos browsers al mismo tiempo, como por ejemplo pruebas en una aplicación de chat.
* Solo soporta Javascript para crear escenarios y/o casos de prueba.
* No soportará test con múltiples navegadores al mismo tiempo.
* Solo permite interactuar con una pestaña del navegador.
* No soporte Multiples ejecuciones Simultaneas en diferentes hilos de ejecución.