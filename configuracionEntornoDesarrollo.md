# Configuración del entorno de desarrollo

Esta guía indica los pasos necesarios para la configuración de un entorno de desarrollo local. Incluyendo el clonado del repositorio, instalación de dependencias, configuración, puesta en marcha y prueba del entorno.

Esta guía intenta ser agnóstica con respecto al sistema operativo, los pasos de instalación de dependencias se ejemplifican sobre Debian GNU/Linux, versión Stretch, pero deberían ser de fácil reproducción en distribuciones derivadas, como Huayra o Ubuntu.

Se supone que las herramientas git y make ya se encuentran instaladas en el sistema.

## Instalación de dependencias
Es necesario instalar los siguientes paquetes: nodejs, npm

En Debian esto puede lograrse ejecutando
    apt-get install nodejs npm

## Clonado del repositorio
Ejecutar el siguiente comando en una terminal
    git clone git@github.com:Program-AR/pilas-engine-bloques.git

Una vez finalizada la clonación del repositorio, se habrá creado un directorio `pilas-engine-bloques` con su contenido.
