En este modulo se encuentran definidos los analizadores y las funciones que se mencionaron en la descripción del proyecto.

## Analizadores para detectar Expresiones Básicas:

- Palabras Reservadas: Lo primero que se define en este modulo son las palabras reservadas del lenguaje que no podrán ser usadas para nombrar variables, funciones o clases.

- Nombrar variables, funciones y clases: necesitamos definir un analizador que nos permita identificar si un nombre es valido para una variables, función o clases, en este caso sera `mpIdentifier` y las restricciones son las siguientes: el caracter con el que empiece el nombre debe ser un caracter del alfabeto ingles y que el nombre no coincida con ninguna palabra reservada del lenguaje.

- Tipos Básicos: definimos los analizadores que nos permitan detectar los tipos básico, `mpNum` para **int** y **double**, `mpString` para **string**, `mpNull` para **null**, `mpVar` para las variables, `mpBool` para **true** y **false**, `mpChar` para **char**, `mpArray` para **array** y `mpTuple` para **tuple**. Devuelve un valor del tipo **value**.

- Operadores: definimos los operadores aritméticos, de comparación y lógicos con los analizadores `mpArithmetic`,`mpComparison` y `mpLogical` respectivamente. Devuelve un valor del tipo **arithmetic**, **comparison** o **logical**.

- Otros Analizadores: ahora definimos otros analizadores que pueden ser combinados con los descritos anteriormente mpLambda, `mpClassConst` para los constructores de las **clases**, `mpTernary` para las **expresiones ternarias**, `mpSlice` para los **slice** (los cuales permiten definir un **substring** o un **subarray**, en dependencia de donde se apliquen), `mpSelfExpr` para detectar la palabra reservada **self** que hace referencia al objeto que invoco un método de una clase, `mpInvoke` y `mpReservedFunc` para obtener la variable retornada por una función o llamar a dicha función, `mpIdentProp` para acceder a una propiedad de una variable o indexar en un array y `mpLambda` para funciones **lambda**.

- Detectar Expresiones: los analizadores anteriormente descritos combinados definen un analizador mas general, `mpExpr` que permite detectar una expresión del lenguaje. Devuelve un valor del tipo **expr**.

## Analizadores para detectar asignación de Expresiones:

- GetSet: permite detectar la expresión a la cual se le va asignar el valor mediante el analizador `mpGetSet` que se compone de los analizadores `mpIdentProp` y `mpVar`.

- Operador de Asignación: puede ser del tipo `=`, `+=`, `-=`, ..., que permiten la asignación simple o la asignación después de ejecutar la operación especificada.

- Expresión a Asignar: se detecta mediante el analizador `mpExpr` descrito anteriormente.

## Analizadores para detectar Bloque de Instrucciones:

- Bloque de expresiones: en analizador `mpBlock` se usa para detectar un bloque de instrucciones, dichos bloque se componen de varias instrucciones delimitadas por llaves **{ }** o de una sola instrucción la cual no tiene porque estar encerrada entre llaves.

- Bucle **for**: se detecta mediante el analizador `mpFor`, el cual se compone de la palabra reservada **for** seguido del nombre de la variables, la palabra reservada **in**, el analizador `mpRange` (el cual permite detectar un rango que cual marca los parámetros para la ejecución del bucle) y del bloque de instrucciones que deben ser ejecutadas dentro del bucle.

- Bucle **while**: se detecta mediante el analizador `mpFor`, el cual se compone de la palabra reservada **while**, seguido de la expresión entre paréntesis (que marca los parámetros del bucle) y del bloque de instrucciones que deben ser ejecutadas dentro del bucle.

- Condicional **if**: se detecta mediante el analizador `mpIf` que consta de la palabra reservada **if**, seguido de una expresión lógica entre paréntesis y de un un bloque de instrucciones.

- Condicional **else**: se detecta mediante el analizador `mpElse` que consta de la palabra reservada **else**, seguido de un un bloque de instrucciones.

- Condicional **elif**: se detecta mediante el analizador `mpIf` que consta de la palabra reservada **elif**, seguido de una expresión lógica entre paréntesis y de un un bloque de instrucciones.

- Funciones: se reconocen mediante el analizador `mpFunc`, que se compone de la palabra reservada **func**, el nombre de la función y el analizador `mpFuncVar` que permite reconocer los parámetros de la función.

- Clases: se reconocen mediante el analizador `mpClass`, el cual consta de la palabra reservada **class**, el nombre de la la clase y el analizador `mpClassProp` que reconoce las propiedades de la clase.

- Implementación de una Clases: esta instrucción se detecta mediante el analizador `mpImpl`, el cual se compone un bloque de código donde solo pueden participar funciones, antecedido por el nombre de la clase y la palabra reservada **impl**.

Los analizadores anteriormente descritos devuelven un valor del tipo **instruction**.

## Otras Instrucciones

- Return: detectado mediante el analizador `mpReturn`, compuesto por la palabra reservada **return** y la expresión a retornar.
- Break: detectado mediante el analizador `mpBreak`, compuesto por la palabra reservada **break** y un entero no negativo que indica el nivel de profundidad de la instrucción.
- Comentarios : se detecta mediante el analizador `mpComment` y se compuesto por el carácter `#` y todo el texto contenido hasta encontrar un fin de linea.

Los analizadores anteriormente descritos devuelven un valor del tipo **instruction**.

## Poniéndolo todo Junto

Para detectar cualquier tipo de instrucción se define el analizador `mpInstruction` que se compone de una instrucción simple seguida de un **;** (el cual marca el fin de una instrucción), de una instrucción que contiene un bloque de instrucciones o un comentario. Finalmente definimos el analizador `mpLines` el cual recibe un bloque de código en forma de texto y devuelve un conjunto de instrucciones.
