
# Modelo de Comportamientos

Pilas Bloques construye todas las acciones que puede hacer cada autómata a partir de la idea de _Comportamiento_ existente en [Pilas Web](http://pilas-engine.com.ar/). Ésta es una idea muy poderosa, ya que permite tratar a las _acciones como objetos_, y gracias a esto se logran dos características importantes:

* Primero, los comportamientos son independientes de los actores, por lo que son -casi- completamente _intercambiables_ con actores diferentes.
* Segundo, al ser objetos, se pueden modelar abstracciones y maximizar la _reutilización de lógica_, implementando, por ejemplo, una jerarquía de comportamientos.

El presente documento describe la jerarquía de comportamientos existente en Pilas Bloques, y justifica un poco cada decisión tomada.

## Ejemplo en Pilas Web

En Pilas Web, Si se tiene a un actor "Mono" y se desea que el mono salte, se debe hacer:

```javascript
  var mono = pilas.actores.Mono(0,0);
  mono.hacer_luego(pilas.comportamientos.Saltar, {velocidad_inicial:50})
```

En otras palabras, los actores entienden el mensaje "hacer_luego", que recibe **una subclase de Comportamiento** (sin instanciar), y un objeto con las **configuraciones** que el comportamiento necesita (en Pilas Engine estas configuraciones se denominan _argumentos_).

Para funcionar, el comportamiento debe implementar dos métodos muy importantes: el método `iniciar()` y el método `actualizar()`.

![Comportamiento](http://yuml.me/diagram/plain;dir:LR/class/[Comportamiento|receptor|iniciar(receptor);actualizar()(abstract)]^-[Saltar||iniciar(receptor);actualizar()])

El método `iniciar(receptor)` debe, además de guardar el receptor del comportamiento (que es el actor que estará _haciendo la acción_), realizar todas las configuraciones iniciales. Se ejecuta _apenas se llama el método actor.hacer_luego_.

Ejemplo rudimentario:

```javascript
  class Saltar extends Comportamiento {
    iniciar(receptor) {
      super.iniciar(receptor);
      this.velocidad = this.argumentos.velocidad_inicial
    }
  }
```

El método `actualizar()` es el que realiza la modificación al actor. Debe pensarse como un método que "loopea", es decir, Se ejecuta _en cada ciclo de la escena_. Y se sigue ejecutando **hasta retornar true**. Entonces, en todo método `actualizar()` siempre habrá un momento en el que el método retorne true para avisar que **el comportamiento ha finalizado**.

Ejemplo rudimentario:

```javascript
  class Saltar extends Comportamiento {
    actualizar() {
      this.receptor.y += this.velocidad;
      this.velocidad -= 0.3;
      if (this.receptor.y <= 0) return true;
    }
  }
```

Sin embargo, si bien es necesario entender este modelo, en Pilas Bloques es _muy raro_ que se implemente de esta manera, porque hay una clase `ComportamientoAnimado` que resuelve algunos problemas comunes a todos los comportamientos en Pilas Bloques.

## Clase ComportamientoAnimado (Pilas Bloques)

Como en Pilas Bloques hay varios comportamientos que realizan acciones sólo _al final_ ó _al principio_, y además casi todas las acciones tienen algún tipo de _animación_, se creó la clase `ComportamientoAnimado`, de la que heredan casi todos los comportamientos de Pilas Bloques.

![Comportamiento](http://yuml.me/diagram/plain;dir:LR/class/[Comportamiento|receptor|iniciar(receptor);actualizar()(abstract)]%5E-[ComportamientoAnimado%7Bbg:wheat%7D],[ComportamientoAnimado]%5E%E2%81%BB[MovimientoAnimado],[ComportamientoAnimado]%5E%E2%81%BB[Decir],[ComportamientoAnimado]%5E%E2%81%BB[...%20etc%20...])

## TODO
