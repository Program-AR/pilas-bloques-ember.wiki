# Introducción

El objetivo de esta página es documentar mínimamente el uso de Blockly en Pilas Bloques, hasta Septiembre de 2016.

Este diseño fue mutando porque inició como forma de _tunear_ el lenguaje JavaScript que venía ya definido en Blockly.

Sin embargo éste diseño **debería cambiar bastante**, porque deberíamos agregar **un nuevo lenguaje PilasBloquesProgramBuilder** (o algo así) en lugar de estar sobreescribiendo características del lenguaje JavaScript ya implementado en Blockly.

Para poder decidir un buen diseño, hay que primero documentar el existente.

# Partes involucradas

Al utilizar Blockly, es necesario pensar en estas partes:

* El **toolbox** (que incluye la definición **gráfica** de cómo se verá tanto la lista de bloques como los propios bloques)
![toolbox](https://cloud.githubusercontent.com/assets/5421992/18689929/00a1984c-7f62-11e6-95cf-57f839ebebc5.png)
* El **lenguaje** (que especifica, para cada bloque del toolbox, cómo se armará el _texto final_ que representa lo que programamos)
![lenguaje](https://cloud.githubusercontent.com/assets/5421992/18690125/056d0d6a-7f63-11e6-8e18-fee364d2fc41.png)

# Toolbox (Parte visual)

Los bloques se definen visualmente a través de un XML.

## ¿Dónde se arma el toolbox?

En [actividad.js](https://github.com/Program-AR/pilas-bloques/blob/272a70140fc68244499968b3f3b0671b5dfe90a3/app/actividades/actividad.js#L92) puede verse desde dónde se define el toolbox (nótese que durante el artículo usaré link estático a un commit específico, para que si se actualiza el archivo la desscripción actual no cambie)

Tiene la siguiente forma:

```javascript
    Blockly.inject(contenedor, {
      // Varias opciones más....
      toolbox: Blockly.Xml.textToDom(this.obtenerLenguaje()),
});
```

Ese `this.obtenerLenguaje()` devuelve **un string XML** que representa la definición del toolbox usando [la especificación de Blockly](https://developers.google.com/blockly/guides/configure/web/toolbox)

## ¿Cómo se arma el XML?

Básicamente En **Pilas Bloques** hay tres tipos de objetos: Lenguaje, Bloque, Categoría.

![Clases en Pilas Bloques (pone /edit/ para editar)](http://yuml.me/c9252886)

Nos creamos nuestros propios objetos para poderles pedir a cada uno que **escupa el XML**

| Objeto | Método | Qué hace |
| ------ | ------ | -------- |
| Lenguaje | build() | A partir de todos los bloques previamente cargados, devuelve el xml completo para el **toolbox**, incluyendo categorías y bloques. |
| Categoria | generarXML(bloques) | A partir de muchos bloques, devuelve el xml correspondiente a la categoría, que luego irá en el toolbox (y tendrá todos esos bloques dentro) |
| Bloque | build() | Devuelve el xml correspondiente a ese bloque |

> Nota: Estaría bueno hacer un refactor que haga que todos esos métodos se llamen igual: xml(). Así se entiende que devuelven el xml, muy simple. 

La razón por la que las categorías se obtienen a través de `Lenguaje.ordenCategorias()` es para que el toolbox se cree con las categorías en ese orden. La razón por la que los bloques conocen a las categorías y no al revés, es para tener la facilidad de definir, en cada bloque, a qué categoría pertenece, y no tener que andar saltando a otra clase para hacerlo (se define en el mismo bloque).

## Resumen

* Para escupir el XML del toolbox es necesario "llenar" al lenguaje con las clases de bloques que se desea, y luego al mandarle el mensaje `build()` se obtiene el XML para el toolbox. 
* Cuando hacemos `Blockly.inject(...` Allí el mensaje `Actividad.obtenerLenguaje()` **toma los bloques de la actividad**, se los carga al lenguaje, y llama al método `Lenguaje.build()`.

# Lenguaje (Code Generation)

* **TODO: POR ESCRIBIR**
* Cada bloque registra una función en Blockly.NombreDelLenguaje[idDelBloque] que es la función que escupe el código a generar. (ver abajo, Registro de Bloques).
* Pilas Bloques toma su clase Bloque (de Bloques.js) y **lo que registra en Blockly es el método `block_javascript(block)`** .
* Entonces, _el código generado se encuentra viendo los métodos `block_javascript(block)` en bloques.js_ .
* En estos métodos hay mucha magia negra, y merecen refactor, que hay que hacer leyendo la documentación de Blockly. OJO. Acá es donde están resueltos los problemas de evaluación recursiva de expresiones, y de llamados a métodos, y definición de procedimientos... El código fuerte está en los métodos block_javascript(block) de los objetos que heredan de Bloque.
* **TODO: POR ESCRIBIR**

# Registro de bloques

Para que todo lo anterior funcione, **antes de inyectar el toolbox** hay que **registrar** ambas partes de un bloque de Blockly: la parte viscual (en `Blockly.Blocks`) y la parte del lenguaje (en `Blockly.NombreDelLenguaje`).

Es por eso que cada llamada a `Lenguaje.agregar_bloque(claseBloque)` (al construir el toolbox) lo que hace es registrar ambas cosas:

![Bloque registrar](http://yuml.me/diagram/plain;dir:LR/class/[Bloque|id|registrar_en_blockly();registrarVista();registrarGeneracionJS()])

```javascript
  registrar_en_blockly() {
    this.registrarVista();
    this.registrarGeneracionJS();
  },

  registrarVista(){
    var myThis = this;
    Blockly.Blocks[this.get('id')] = {
      init() {
        myThis.block_init(this);
      }
    };
  },

  registrarGeneracionJS(){
    var myThis = this;
    Blockly.JavaScript[this.get('id')] = function(block) {
      return myThis.block_javascript(block);
    };
  },
```

> Nota: El refactor que habría que hacer para crear nuestro propio lenguaje Blockly.PilasBloquesProgramBuilder sería cambiar este método `registrarGeneracionJS()` para que cargue las cosas en ese lenguaje en vez de en JavaScript. (Además habría que agregar varias otras cosas al lenguaje).
> Una primera aproximación podría ser: `Blockly.PilasBloquesProgramBuilder = Blockly.JavaScript.clone()` y apartir de ahí pisar cosas. Ó hacer que herede :smile: 