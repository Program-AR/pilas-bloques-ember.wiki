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

# Toolbox

# Lenguaje