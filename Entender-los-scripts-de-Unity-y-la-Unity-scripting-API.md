## ¿Qué significa API?
API son las siglas de *Application Public Interface*, o Interfaz Pública de Programación. Una interfaz en programación (no confundir con la interfaz gráfica de un programa) son las funciones y variables que podemos utilizar de una librería o entorno de programación. En este caso la API de unity son las variables y funciones que se pueden utilizar de este motor de juego desde nuestros programas.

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

Las dos formas anteriores son las únicas cuando estás consultando la ayuda offline . Puedes consultar esta página aunque no tengas conexión a internet desde el panel de ayuda de Unity: *Help* -> *Scripting Reference*.

Pero cuando tengas conexión a internet la forma más rápida de encontrar cualquier clase o propiedad es usando google. Escribe el nombre de la clase, propiedad o método que quieres consultar, seguido de Unity, y google te mostrará la página de referencia correspondiente entre los primeros resultados de la búsqueda (normalmente el primero).



Cuando *consultes* la referencia de Unity, verás que estas variables y funciones están divididas en varias categorías, que te describo a continuación para que entiendas a que se refieren y cuando se pueden utilizar esas variables o funciones. 



* **Variables**:
  Son propiedades normales del componente concreto. Por ejemplo, en cualquier script, podemos acceder a las propiedades/variables `transform` o `gameObject` (aparte de otras muchas).

* **Public Functions**:
Son funciones definidas para el objeto/componente particular.
Ejemplo: En un script está predefinida la función `Invoke()`, que sirve para llamar a una función con cierto retraso.


* **Static Variables**:
Son variables que están definidas es general objeto general del tipo de variable u objeto.
Por ejemplo, `Vector3` tiene varias variables de este tipo. Esto quiere decir que para utilizar esas variables no es necesario usar un valor u objeto concreto, se puede utilizar directamente el tipo, u objeto genérico, `Vector3`.

* **Messages**:
Son nombres que puedes utilizar para definir funciones que actuarán como *listeners* de eventos si existen en tu script. Ejemplos: `Start()`, `Update()`, `OnTriggerEnter()`, etc. 


* **Inherited Members**:
Son miembros del objeto (variables o funciones) que han sido heredados de otro. No vamos a ver en detalle lo que esto significa. A efectos prácticos funcionan y se pueden usar igual que las propiedades y funciones públicas que se acaban de explicar. `GetComponent()` es una función heredada en nuestros scripts y la podemos llamar de forma normal para obtener referencias a los componentes que contenga el gameObject.