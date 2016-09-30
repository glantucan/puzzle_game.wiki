Un programa describe un mundo formado por información y comportamientos basados en esa información. Las variables son las encargadas de almacenar esa información y de proveer mecanismos para leerla y modificarla cuando nos haga falta.

## Definición de variables
Para utilizar las variables primero es necesario definirlas. 

Ejemplos de definición:
```cs
int lives;
float strength;
string name;
```

Para definir una variable hay que especificar su **tipo** y un identificador o nombre de variable, que es el que nos va a permitirnos referirnos a su valor más adelante en el programa.

Cuando asignemos un valor a una variable (ver más adelante) el tipo de valor y el tipo definido para la variable deben coincidir.

En muchos lenguajes, C# entre ellos, es necesario especificar el tipo de la variable al definirla. En estos lenguajes, que se dice que son de *tipado fuerte*, el compilador realiza una serie de chequeos previos que permiten localizar bugs relacionados con el tipo de las variables antes de ejecutar el programa. 

## Dar valor a una variable

Para dar valor a una variable debemos utilizar el operador asignación: `=`.

Ejemplos:
```cs
lives = 3;
strength = 8.75F;
name = "Gordon Freeman";
```
Algunos tipos de valor, requieren del uso de un modificador para expresar claramente que son de ese tipo. 
El tipo numérico `float`es uno de ellos (práctimente el único que vamos a usar con esta peculiaridad). Para expresar que un número es de tipo `float` debemos incluir una F mayúscula o una f minúscula al final del número.

El valor de una variable puede ser modificado en cualquier lugar del programa (siempre que dicho lugar esté dentro del *ámbito de la variable*. Ver más adelante), simplemente asignándoles otro valor:
```cs
lives = 2;
```
Si en lugar de asignarle otro valor concreto queremos asignar uno que dependa del valor de otras variables, podemos utilizar el identificador o nombre de esas variables en la sentencia de asignación. Por ejemplo, si queremos que el valor de la fuerza del personaje dependa de los puntos de vida que tenga podemos escribir:
```cs
strength = lives * 2.5F;
```  
En la expresión que utilizamos después del igual para crear el valor a asignar, podemos incluso utilizar el identificador de la variable que queremos modificar. Por ejemplo, si queremos reducir en 1 los puntos de vida de un personaje tenga éste los puntos de vida que tenga en ese momento, podemos escribir:
```cs
lives = lives - 1;
```

### Definición y asignación de valor en la misma línea de código.
Muchas veces conviene dar un valor inicial a la variable que acabamos de definir inmediatamente después de definirla. A esto se le llama inicializar la variable:

```cs 
int weaponSkill;
weaponSkill = 6;
```

En estos casos puede ser más cómodo y está permitido hacer las dos cosas en una sola línea:
```cs
int weaponSkill = 6;
```


### Errores al asignar un valor a una variable.
Si al dar valor a una variable no coinciden los tipos del valor asignado y del definido previamente para la variable, el compilador lanzará un error que podremos leer en la consola y que habremos de resolver antes de continuar con nuestro programa.
A continuación podéis ver como intento asignar valores incompatibles a las variables definidas previamente y el error que da el compilador de Unity:
```cs
lives = 3F;
```
```
Assets/NewBehaviourScript.cs(12,17): error CS0031: Constant value `3' cannot be converted to a `int'
``` 
Estamos intentando dar un valor de tipo `float` a una variable de tipo `int`. Aunque el mensaje no es tremendamente claro, nos está diciendo que no puede convertir el valor aun entero.
```cs
strength = 8.75;
```
```
Assets/NewBehaviourScript.cs(13,17): error CS0664: Literal of type double cannot be implicitly converted to type `float'. Add suffix `f' to create a literal of this type
```
Estamos intentando asignar un valor de tipo `double` (por defecto, los números con decimales escritos sin sufijo son de ese tipo) a una variable `float`  y aunque los dos tipos sean numéricos y con decimales no tienen la misma precisión y no pueden ser convertidos automáticamente.

```cs
name = true;
```
```
Assets/NewBehaviourScript.cs(14,17): error CS0029: Cannot implicitly convert type `bool' to `string'
```
La variable `name` ha sido definida como una cadena de texto (`string`) y estamos intentando asignarle un valor de booleano.

Aunque los mensajes del compilador no sean muy claros para ti, debes leerlos siempre porque contienen pistas muy importantes para entender lo que está pasando. Esas pistas junto con el número de línea en la que ha detectado el error, son fundamentales para resolver los bugs.


## Ámbito de una variable (*scope*)
Para evitar que todas las variables sean accesibles desde todas las partes de nuestros programas, los lenguajes de programación definen lo que se denominan *reglas de ámbito*.

En C#, de una forma muy simplificada, se puede decir que el ámbito de las variables alcanza sólo al bloque en el que han sido definidas. Recuerda que un bloque, son las líneas de código que hay entre dos llaves (`{`, `}`), es decir las variables definidas dentro de una función, sólo están accesibles (tanto para leer su calor como para modificarlo) dentro de las llaves que delimitan la función.

Lo mismo ocurre con las variables definidas dentro de un condicional o un bucle.

Sin embargo, si una variable ha sido definida al principio del bloque de una función y más adelante (dentro de la misma función) hay un bucle, la variable es accesible desde dentro del bucle, porque es un bloque anidado dentro del que ha definido la variable.

[ ] **Poner ejemplos** 

### No se puede definir la misma variable dos veces en el mísmo ámbito