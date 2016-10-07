# Introducción

El objetivo de esta página es documentar mínimamente el modelo que permite que Pilas Bloques ejecute un programa que tenga llamadas a procedimientos y estructuras de control, y que lo haga de forma asincrónica. En otras palabras, que cuando se aprieta el botón "Ejecutar", se interpreten y se ejecuten las instrucciones indicadas por los bloques, sabiendo que cada instrucción puede tener un tiempo de animación y esto no debería bloquear la ejecución del resto de la aplicación.

Esto no es nada más ni nada menos que el _Lenguaje interno_ de Pilas Bloques, y para su interpretación se resuelven algunos problemas típicos de diseño de lenguajes, como ser la implementación de pilas (stack) para mantenimiento de contexto de ejecución, entre otras cosas. Además, se resuelven los problemas relacionados a la mencionada ejecución asincrónica utilizando features de [Pilas Engine](http://pilas-engine.com.ar/).

Este trabajo fue mayormente ideado y llevado a cabo por [Federico Sawady O'Connor](https://ar.linkedin.com/in/federico-sawady-o-connor-93356578) (@sawady)

# (TODO)
