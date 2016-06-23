# Configuración del entorno de desarrollo

Esta guía indica los pasos necesarios para la configuración de un entorno de desarrollo local. Incluyendo el clonado del repositorio, instalación de dependencias, configuración, puesta en marcha y prueba del entorno.

Esta guía intenta ser agnóstica con respecto al sistema operativo, los pasos de instalación de dependencias se ejemplifican sobre Debian GNU/Linux, versión Stretch, pero deberían ser de fácil reproducción en distribuciones derivadas, como Huayra o Ubuntu.

Se supone que las herramientas git y make ya se encuentran instaladas en el sistema.

## Instalación de dependencias
Es necesario instalar los siguientes paquetes: nodejs, npm.
En Debian además es necesario el paquete nodejs-legacy.

En Debian esto puede lograrse ejecutando

    apt-get install nodejs npm nodejs-legacy

Deben instalarse de manera global los siguientes paquetes via npm: grunt-cli, bower, nw (versión 0.12.3)

    npm install -g grunt-cli
    npm install -g bower
    npm install -g nw@0.12.3

## Clonado del repositorio
Ejecutar el siguiente comando en una terminal

    git clone git@github.com:Program-AR/pilas-engine-bloques.git

Una vez finalizada la clonación del repositorio, se habrá creado un directorio `pilas-engine-bloques` con su contenido.

## Instalación de dependencias
El siguiente comando facilita la tarea de instalar otras dependencias y vincularlas, incluyendo proyectos en otros repositorios, como pilasweb, blockly y los ejercicios de Pilas:

    make full

## Construcción del proyecto
Para compilar el proyecto, se puede utilizar el siguiente comando:

    make compilar

Al finalizar, el resultado de la compilación se encontrará en el directorio `dist/`

## Ejecución
Dependiendo de la plataforma el proyecto puede ejecutarse utilizando

    make ejecutar_linux

o

    make ejecutar_mac

En desarrollo también puede ejecutarse corriendo:

    ./node_modules/ember-cli/bin/ember serve