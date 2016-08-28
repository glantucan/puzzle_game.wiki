## ¿Qué significa API?
API son las siglas de *Application Public Interface*, o Interfaz Pública de Programación. Una interfaz en programación (no confundir con la interfaz gráfica de un programa) son las funciones y variables que podemos utilizar de una librería o entorno de programación. En este caso la API de Unity son las variables y funciones que se pueden utilizar de este motor de juego desde nuestros programas.

Todas estas funciones y variables están organizadas en lo que se denominan *clases*. Un clase es una especie de *molde* a partir del que se pueden crear *instancias* (copias) de un objeto. Las *instancias* de una *clase* serán objetos (de programación, no físicos) que tendrán las variables y funciones que están definidas en su clase.

## Creando scripts en Unity
Cuando creamos un script en Unity, por defecto vemos en el editor lo siguiente:
```cs
using UnityEngine;
using System.Collections;

public class Player : MonoBehaviour {
	// Use this for initialization
	void Start () {
	
	}

	// Update is called once per frame
	void Update () {
	
	}
}
```
Las dos primeras líneas:
```cs
using UnityEngine;
using System.Collections;
```
Indican que *espacios de nombres* va a utilizar nuestro script. Las clases de Unity están organizadas en *espacios de nombres* o paquetes, porque son un montón, y no tiene sentido incluir todo ese código en nuestro juego si no lo estamos usando. Por eso, cada vez que creamos un script de Unity, debemos usar sólo los paquetes que contienen las clases que necesitamos.
Si usamos una clase que no hemos incluido el compilador dará un error, diciendo que no encuentra esa clase. 

La siguiente línea de código dice:
```cs
public class Player : MonoBehaviour {
```
Esto es la declaración de la clase de nuestro script. Un script define una clase de objeto. Cuando arrastramos el script a un gameobject y se crea un componente con él, ese componente es una *instancia* de la clase que contiene el script. Podemos crear muchas "copias" o instancias de un script. Cada una de ellas contendrá todas las propiedades y métodos que definamos en la clase. Cada una de ellas puede tener valores diferentes almacenados en esas propiedades.

Así, la clase que estamos creando se llama `Player`. Y esta clase `hereda` de `MonoBehaviour`, o lo que es lo mismo: `Player` *extiende* la clase `MonoBehaviour`. Esto es lo que significa `: MonoBehaviour`.

Cuando una clase `hereda` de otra, contendrá todos las propiedades y métodos definidos en la original. Por tanto, nuestra clase `Player` contendrá todas las propiedades y métodos definidos en `MonoBehaviour` aunque no se vean en nuestro código, más las propiedades y métodos que definamos nosotros, por eso se dice que *extiende* a `MonoBehaviour`.

Esto significa que podemos leer y modificar los valores de las propiedades y llamar a las funciones que están definidas en `MonoBehaviour`. Nuestra clase contiene una copia de ellas.

Todas estas propiedades y métodos de `MonoBehaviour` están descritas en la página correspondiente de la [Scripting API](https://docs.unity3d.com/ScriptReference/index.html) de Unity.

## La referencia de programación de Unity (Scriptin API)
En la parte derecha de la [página](https://docs.unity3d.com/ScriptReference/index.html) tienes un menú expansible con todos los espacios de nombres. Puedes expandir y colapsar secciones clickando en los espacios de nombres:


![](https://www.filepicker.io/api/file/NHilOXjwQ7ev9xhhSjh2)

Si sabes en que *espacio de nombres* o *paquete* está la clase que necesitas consultar puedes utilizar este menú para buscar primero el *espacio de nombres* y luego hacer click en la entrada *Classes* que contiene todas las clases de ese espacio y que está debajo de todos los *sub-espacios de nombres* que contiene. Por ejemplo la clase `MonoBehaviour` está en el espacio `UnityEngine` así que expando ese espacio de nombres y hago scroll hacia abajo hasta encontrar la entrada *Classes*. La expando y busco `MonoBehaviour` (las clases están ordenadas alfabéticamente). 

![](https://www.filepicker.io/api/file/8yS6NiR6QgiXxx7gNWya)

Haciendo click sobre ella, aparecerá en la parte de la derecha la referencia de todas las propiedades y métodos de dicha clase.

> Como ves esta no es una forma muy cómoda de usar la ayuda, pero está muy bien que lo hagas de vez en cuando para que veas la enorme cantidad de clases que hay en el motor de Unity y por qué es necesario que estén organizadas en varios paquetes o espacios de nombres.

También puedes utilizar el panel de búsqueda en la parte superior derecha de la página.

Las dos formas anteriores son las únicas cuando estás consultando la ayuda off-line . Puedes consultar esta página aunque no tengas conexión a internet desde el panel de ayuda de Unity: *Help* -> *Scripting Reference*.

Pero cuando tengas conexión a internet la forma más rápida de encontrar cualquier clase o propiedad es usando google. Escribe el nombre de la clase, propiedad o método que quieres consultar, seguido de Unity, y google te mostrará la página de referencia correspondiente entre los primeros resultados de la búsqueda (normalmente el primero).


### Unity llama a las propiedades y métodos de una clase de otra forma
Es desafortunado, pero los ingenieros de Unity decidieron llamar a propiedades y métodos de otra forma al escribir la documentación.

A continuación os explico a que equivalen los nombres que ellos les ponen a los miembros de una clase, en la jerga estándar que se utiliza para todos los lenguajes de programación.    

Cuando *consultes* la referencia de Unity, verás que las propiedades y métodos de cada clase están divididas en varias categorías.


* **Variables**:
 	Son propiedades públicas de la clase. 

* **Public Functions**:
	Son los métodos públicos de la clase


* **Static Variables**:
	Son propiedades estáticas públicas de la clase.

* **Messages**:
	Son lo que nosotros llamamos funciones evento. Cada una está asociada con un evento concreto que detecta el motor de Unity. Cuando el evento ocurra, se ejecutará la función del mismo nombre si esta existe en una clase que herede de la que se describe.
	En realidad son métodos privados de la clase, que el motor busca y ejecuta si existen y cuando se produce el evento.
	Ejemplos:
		`Start()`, `Update()`, `OnCollisionEnter()`, etc. en la clase `MonoBehaviour`.

* **Inherited Members**:
Son miembros de la clase (variables o funciones) que han sido heredados de otra clase. Dentro de esta sección vuelven utilizar las categorías anteriores (*Variables*, *Public Functions* y *Static Variables*). A efectos prácticos se pueden usar exactamente igual que los anteriores y de hecho en esta sección suelen estar algunos de los que más se utilizan, así que no te la saltes cuando estés buscando la propiedad o método apropiado para la tarea que estés intentando realizar.

* **Operators**
Aquí se encuentran descritos los operadores para los que se pueden utilizar instancias de esta clase como operandos, y como usan. 

Fíjate en que dentro de cada una de estas categorías se encuentran los miembros de la clase correspondiente, y una descripción breve de los mismos. Pero el nombre es un enlace a una página con una descripción más detallada y normalmente algún ejemplo de uso. No dejes de hacer click en ellos.


