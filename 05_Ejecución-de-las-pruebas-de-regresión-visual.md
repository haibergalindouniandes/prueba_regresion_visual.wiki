## Ejecución de las pruebas de regresión visual
Ya que el objetivo es poder realizar la comparación de screenshots tomandos en la ejecución de las diferentes pruebas automatizadas de extremo a extremo asociadas a los 10 escenarios de prueba mencionados anteriormente, se debe seguir los siguientes pasos:
-	En primera instancia se debe crear una carpeta en donde se centralizarán los diferentes proyectos (test_e2e_cypress_ghost, test_e2e_kraken_ghost y prueba_regresion_visual). Por ejemplo, pruebas `PruebasAutomatizadas`. <br>* **Url test_e2e_cypress_ghost:** https://github.com/haibergalindouniandes/test_e2e_cypress_ghost.git <br>* **Url de test_e2e_kraken_ghost:** https://github.com/haibergalindouniandes/test_e2e_kraken_ghost.git <br>* **Url de prueba_regresion_visual:** https://github.com/haibergalindouniandes/prueba_regresion_visual.git

-	 Ejecutar la suite de pruebas automatizadas de extremo a extremo implementadas con la herramienta Cypress. Se debe seguir el paso a paso descrito en el archivo `REDME.md` del proyecto `./test_e2e_cypress_ghost/README.md`.
	 
-	Ejecutar la suite de pruebas automatizadas de extremo a extremo implementadas con la herramienta Kraken. Para esto seguir el paso a paso descrito en el archivo `REDME.md` del proyecto `./test_e2e_kraken_ghost/README.md`.
	
-	Ejecutar la suite de pruebas automatizadas de extremo a extremo de los 5 escenarios nuevos implementados con Kraken de la versión 3.42 de Ghost. Se debe seguir el paso a paso descrito en el archivo `REDME.md` del proyecto `./prueba_regresion_visual/Kraken/README.md`.

-	Ejecutar la suite de pruebas automatizadas de extremo a extremo de los 5 escenarios nuevos implementados con Cypress de la versión 3.42 de Ghost. Se debe seguir el paso a paso descrito en el archivo `REDME.md` del proyecto `./prueba_regresion_visual/Cypress/README.md`.

-	Una vez obtenidos los screenshots de las diferentes versiones de la aplicación Ghost (versiones 3.42 y 5.22), se debe ejecutar las pruebas de regresión visual implementando el proyecto ResembleJSCompare, en donde se relacionarán las rutas de las carpetas según la estructura requerida por el proyecto. Seguir el paso a paso descrito en el archivo `REDME.md` del proyecto `./prueba_regresion_visual/ResembleJSCompare/README.md`.


![image](https://drive.google.com/uc?export=view&id=1DT3rACYvLdTYAszqJEI6TAHEh0ZrVYRi)