En este módulo se le da soporte a las expresiones e instrucciones definidas en el módulo **Parser**

## Instrucciones 

Las instrucciones se procesan en la función `mpRunAux` que recibe una variable del tipo **ProgramScope**, el cual se compone de los tipos **VarLookup**, **FunctionsLookup**, **ClassesLookup** y **ModulesLookup**, además de un arreglo de instrucciones. Cada instrucción se analiza en la función `step` y dependiendo de su constructor específico se hace la acción correspondiente, en el caso de que una instrucción contenga un bloque de instrucciones, dicho bloque se procesa en la función `executeBlock`. 

Las dos funciones anteriores retornan un valor del tipo
**stateFunction** que tiene las variantes **Execute** (continúa la ejecución secuencial de las instrucciones), **Return** (retorna el valor correspondiente y finaliza la ejecución de las instrucciones), **Break** (en el caso de un bucle se disminuye la profundidad de la instrucción o se finaliza el bucle) y **Continue** (en el caso de un bucle se disminuye la profundidad de la instrucción o se procede a la próxima iteración del bucle).

### Asignación

Se comprueba que el valor de la expresión que identifica la variable o propiedad a la cual se va a asignar el valor se valida, en caso de que sea una propiedad se llama a la función `setProp` y se evalúa la expresión que contiene el valor para asignar.

### Bucles

Para los bucles se define la función `loop` la cual es una función recursiva, donde en cada iteración primeramente se comprueba la condición de parada del bucle, si esta se satisface se retorna un valor **Execute**, en caso contrario se llama a `executeBlock`, se ejecuta el bloque de instrucciones del bucle y se incrementa el valor de la variable en caso de ser un bucle **for**.

### Funciones

En el caso de la instrucción que declara una función se comprueban las variables hasta ahora definidas en el **scope** y se comparan con los parámetros de la función y se determinan las variables globales que pueden participar en la función, después de terminado este proceso se agrega la función al diccionario de tipo **FunctionsLookup**. 

### Clases

Con la implementación de las clases sucede algo parecido a la implementación de las funciones, pero en este caso se determina el tipo de función (estática o de instancia) y se guarda en el diccionario de tipo **FunctionsLookup** correspondiente a la clase. Por otro lado, las variables que representan valores estáticos dentro de la clase se almacenan en el diccionario de tipo **VarLookup** correspondiente a la clase.
<br>
Para la herencia simplemente agregamos las propiedades de la clase padre a la clase hijo y las funciones de la clase padre que no coincidan con las de la clase hijo para permitir el **override**.
<br>
Las clases se almacenan en un diccionario de tipo **ClassesLookeup**.

### Módulos 

Para la implementación de los módulos introducimos el concepto de **scope**, el cual contiene las variables, funciones, clases y módulos desde los q se puede acceder desde un módulo y todas las estructuras que este contenga. Entonces simplemente se le agrega a cada estructura definida anteriormente su propio **scope** y cuando se va a acceder a esta desde un módulo diferente cambia el **scope** actual al **scope** se la estructura a la que estamos accediendo. 
<br>
Con la definición de módulo es posible escribir código en múltiples archivos. Para evitar las dependencias circulares después de parsear el código de los distintos archivos se crea un grafo dirigido que modela la dependencia entre los módulos y se comprueba que en dicho grafo exista un orden topológico.
<br>
Los módulos se almacenan en un diccionario de tipo **ModulesLookeup**.

## Expresiones

Para analizar las expresiones se define la función `eval`, la cual recibe una expresión del tipo **expr**, junto a las variables, funciones y clases definidas en **scope** y devuelve un valor del tipo **value** que resulta de evaluar la expresión.

### Variables

Si la expresión coincide con una variable se comprueba que el nombre de dicha variable sea el nombre de una función o clase y en caso afirmativo se devuelve un valor que corresponda con la función o clase (esto permite que las variables y las clases sean tratados como ciudadanos de primera categoría) y en caso contrario se retorna el correspondiente valor de dicha variable.

### Propiedades

En el caso de las propiedades que pueden hacer alusión a objetos y variables de forma recursiva se emplea la función `getProp` la cual recibe un valor del tipo **value** y un array de propiedades y devuelve el valor que se obtiene de evaluar dichas propiedades.

### Invocar Funciones 

Para este caso se comprueba primeramente que la expresión realmente sea una función y el tipo de función (estática o de instancia), luego se definen las variables que actuaran en el **scope** de la función y se ejecuta el bloque de instrucciones en la función `mpRunAux` (en el caso de que la función sea de instancia se introduce la variable **self** en el **scope** con el valor del objeto que la invocó).

### Constructor de una Clase

Aquí se evalúan todas las expresiones que se le pasan como parámetro al constructor y se retorna un valor que responde a un objeto de la clase, el cual cuenta con las funciones de la clase y los valores de las expresiones que se especificaron en el constructor.


