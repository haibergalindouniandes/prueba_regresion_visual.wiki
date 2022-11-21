## Prerrequisitos para ejecutar las pruebas 
Dado que el objetivo del proyecto es realizar las pruebas de regresión visuales de las versiones anteriormente mencionadas, se hace necesario contar en primera instancia con la instalación de aplicación, para esto se recomiendo realizar las instalaciones a través de Docker (https://www.docker.com/). Se comparten los siguientes enlaces para este fin:
-	Instalación de Docker en Windows:  https://docs.docker.com/desktop/install/windows-install/
-	Instalación de Docker en Linux:  	https://docs.docker.com/engine/install/ubuntu/
-	Instalación de Docker en Mac:  	https://docs.docker.com/desktop/install/mac-install/


## Instalación de las diferentes versiones de Ghost con Docker
Para realizar la instalación de las versiones de Ghost con Docker, se comparte el siguiente enlace https://ghost.org/docs/install/docker/ que contiene información de cómo se realiza este proceso.
Ejecutar los siguientes comandos en la terminal de Docker: 
  -	Instalación de Ghost 3.42:  docker run -d -e url=http://localhost:3002 -p 3002:2368 --name ghost_3.42 ghost:3.42
  -	Instalación de Ghost 5.22:  docker run -d -e url=http://localhost:3001 -p 3001:2369 --name ghost_5.22 ghost:5.22