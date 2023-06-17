El lenguaje tiene una sintaxis similar a **Rust**, pero sus paradigmas y la forma en que se manejan las instrucciones son más cercanas a **Python** de ahí su nombre **PySharp** por estar desarrollado en **F#**.

### Tipos

El lenguaje es de tipado dinámico y soporta los siguientes tipos: **int**, **double**, **string**, **char**, **array** y **tuple**. Los tipos personalizados se pueden definir usando **clases**.

```
a = 2 + 3;
b = "hola mundo";
c = [1, 2, 3];
d = ['a'; 2];
e = [d, 2 + 1, [2, 3]];
f = (1, 2, (1, 2));
```

La expresión de tipo **array** `['a'; 2]` representa un **array** dinámico que contiene 2 elementos con valor `'a'` cada uno.

### Bucles

El lenguaje cuenta con los tradicionales bucles **while** y **for**.

```
for i in 0, 10
{
    printLn(i);
}

for i in 2, 20, 2
{
    printLn(i);
}

i = 10;
while (i > -1)
{
    printLn(i);
    i -= 1;
}
```

Los ejemplos anteriores imprimen los números del 0 al 10 (sin incluir el 10), los números pares desde 2 hasta 20 (sin incluir el 20) y los números del 0 al 10 en orden inverso.

Instrucciones break y continue, pueden accionar sobre un bucle más externo si se especifica la profundidad.

```
for i in 5
{
    if(i == 2)
    {
        break;
    }
}

for i in 5
{
    for j in 5
    {
        if(i == 2)
        {
            continue 1;
        }
    }
}
```

### Condicionales

El lenguaje cuenta con las tradicionales instrucciones **if**, **else** y **elif**.

```
if (2 > 3)
{
    printLn("2 es mayor que 3");
}
elif (4 > 3)
{
    printLn("2 no es mayor que 3, pero 4 es mayor que 3");
}
else
{
    printLn("2 no es mayor que 3, ni 4 es mayor que 3");
}
```

### Funciones

Las funciones se declaran con la palabra reservada **func** y luego se especifican el nombre y los parámetros de la función. Además, las funciones pueden ser tratadas al mismo nivel que las variables lo que permite que se puedan asignar o pasar como parámetros a otra función.

```
func gcd(x, y)
{
    while (y != 0)
    {
        r = x % y;
        x = y;
        y = r;
    }

    return x;
}

a = gcd;
b = [a , gcd];
``` 

### Bloque de Instrucciones

Las instrucciones anteriores (bucles, funciones y condicionales) se componen de un encabezado que determina el tipo de operación y un bloque de instrucciones que 
representa la acción a ejecutar, este bloque de instrucciones usualmente se declara entre corchetes, pero si se compone de una instrucción también se puede representar de la siguiente manera.

```
func sum(x, y)
    return x + y;

for i in 0, 10
    printLn(sum(2, 2));
```

### Azúcar Sintáctica

El lenguaje además cuenta con **slice** para los tipos **array** y **string**, expresiones **ternarias** y expresiones **lambda**.

```
func mult(x, y) => x * y

a = 2 > 3 ? "dos es más grande que 3" : "dos no es más grande que 3";
q = [1, 2, 3, 4];  
q = q[0: 2];
l = (x, y) => x + y;
```

### Clases 

El lenguaje soporta la programación orientada a objetos ya que cuenta con **clases** y **herencia**. Las clases se pueden definir de la siguiente manera.

```
class point{x, y}

impl point{
    func sum(p1, p2) => point{p1.x + p2.x, p1.y + p2.y}

    func setX(self, v)
    {
        self.x = v;
    }
}

p1 = point{1 + 2, 2};
p2 = point{0, 1};
sum = point.sum(p1, p2);

printLn(sum.x);

p2.setX(1);

printLn(p2.x);
```

La **herencia** se puede definir de la siguiente manera.

```
class rectangle{x, y}

impl rectangle {
    func perimeter(self) => 2 * (self.x + self.y)
} 

class square{}

impl square of rectangle {
    func new(l) => square{l, l}
}

s = square.new(2);

printLn(s.perimeter());
```

### Módulos

Puede crear modulos de la siguiente manera:

```
module figure
{
    class rectangle{x, y}

    impl rectangle {
        func perimeter(self) => 2 * (self.x + self.y)
    } 

    class square{}

    impl square of rectangle {
        func new(l) => square{l, l}
    }

    func circleArea(r) => r*r*3.14
}
```

Para importar el código definido en otro archivo puede hacerlo de la siguiente manera:

```
import figure

s = figure.square{2};
printLn(figure.circleArea(2));
```

y el archivo `figure.ps` quedaría de la siguiente manera:

```
class rectangle{x, y}

impl rectangle {
    func perimeter(self) => 2 * (self.x + self.y)
} 

class square{}

impl square of rectangle {
    func new(l) => square{l, l}
}

func circleArea(r) => r*r*3.14
```

### Funciones Predefinidas

- `printLn` y `printL`: Imprime en la terminal.
- `input`: Retorna un **string**, que es introducido por el usuario en la terminal.
- `int`: Convierte un tipo a **int**.
- `double`: Convierte un tipo a **double**.
- `str`: Convierte un tipo a **string**.
- `char`: Convierte un tipo a **char**.
- `array`: Convierte un tipo a **array**.
- `tuple`: Convierte un tipo a **tuple**.
- `size`: En el caso de un **array**, una **tuple** o un **string** devuelve la cantidad de elementos del valor.
- `type`: Devuelve un **string** que indica el tipo del valor.

