## *Tokens* o símbolos. Como lee el compilador nuestros programas.
Lo primero que hace el compilador es separar el código en secuencias de caracteres específicos que él es capaz de reconocer. Este proceso es parecido al que realiza nuestro cerebro cuando escucha a alguien hablar en otro idioma. Hasta que no somos capaces de reconocer las palabras no podemos asignarles un significado, separar unas frases de otras, ni llegar a entender el mensaje.

Estas secuencias de caracteres se denominan lexemas (*tokens*, en inglés) y esta primera separación es la que permite al compilador construir lo que llamamos *símbolos* y guardarlos temporalmente en una tabla que utilizará en varias fases para desgranar el sgnificado de nuestro programa.

Sin entrar en mucho detalle podemos ver como el compilador despieza una sentencia tan sencilla como esta:
![](https://www.filepicker.io/api/file/xCAKlf1wRIKLKLOZViIA)


Los símbolos se clasifican en varias categorías:

* **Palabras clave**:  
Son palabras que ya tienen significado específico dentro del lenguaje y no pueden ser utilizadas para nada más que lo predefinido (no se pueden usar como variables o nombres de función).
Ejemplos: `class`, `public`, `private`, `return`, `int`, `string`, `bool`, ...
* **Identificadores**:
Son palabras que inventa el programador para dar nombre a las variables, funciones o clases que crea dentro de su programa.
Por ejemplo, en:

  ```cs
  int edad = 25;
  ```
La palabra `edad` es el identificador que se ha inventado para dar nombre a la variable que se utiliza para guardar la edad de un personaje. 
Para que un identificador sea válido **no** debe empezar por un número o caracter especial (con excepción del guión bajo `_`).
* **Operadores**:
Tienen, como las palabras clave, un significado específico dentro del lenguaje pero además, como su nombre indica, realizan operaciones sobre uno o más valores y producen como resultado otro valor.
Ejemplos: `+`, `-`, `.`, ...  
No tienen por qué corresponderse con una operación matemática o lógica: Por ejemplo, el `.` cuando se encuentra entre un identificador de objeto y otro de variable, sirve para obtener el valor de esa variable dentro de dicho objeto:

  ```
  Debug.Log(player.name);
  ```
* **Literales**:
Son símbolos que sirven para crear valores *al vuelo*. Los números y las cadenas de texto, cuando se escriben explícitamente en un programa, son literales:
Ejemplos: `"Hola mundo"`, `5`, `3.1415F`, ...

* **Separadores**:
Son caracteres especiales que sirven para separar y delimitar valores, sentencias, bloques de código, etc. dentro de un programa.
Ejemplos: `;`, `,`, `{`, `}`, `(`, `)`, `[`, ...

Es fundamental, para que el compilador no de errores, que sepamos escribir los símbolos de nuestras sentencias correctamente y en orden. Fallar en esto implica que el compilador no va a ser capaz de crear los símbolos y que cualquier mensaje de error que nos de sea muy impreciso. Sin la identificación de símbolos, no será capaz de separar correctamente las sentencias y los bloques de código, por lo que incluso el número de linea que nos indique como fuente del error será incorrecto en la mayoría de los casos.

### Reglas y Recomendaciones para usar los separadores correctamente  
A continuación tienes una lista de reglas y recomendaciones que aun no siendo todas necesarias para que la generación de símbolos funcione correctamente, te ayudarán a detectar errores antes de que lo haga el compilador:

1. Todas las sentencias deben acabar en punto y coma.
Llamamos sentencia a una orden completa que le damos a un programa. Normalmente ocupan una sola línea de código pero lo que realmente usa el compilador para separar sentencias es el punto y coma final. Hay excepciones a esta regla. Mira la siguiente regla. 

2. Las sentencias de definición de una clase, función, bucle o condicional no se consideran sentencias independientes y no deben acabar en punto y coma. Marcan el comienzo de un bloque de código que debe estar delimitado por llaves (`{`para el inicio del bloque y `}` para el final del mismo)

	```cs
	void Start() {
		enemy = GameObject.Find("UglyEnemy");
		targetEnemy(enemy);
	}
	```
3. Los bloques de código siempre han de estar delimitados por llaves.  
Se consideran bloques de código las *clases*, las *funciones*, los *bucles*, los *condicionales* y otros bloques que probablemente no veamos este curso, como las *estructuras* o las *enumeraciones*.
4. Algunos de estos bloques de código se pueden anidar unos dentro de otros, por lo que es muy importante abrir y cerrar las llaves correctamente para que el compilador no se vuelva loco. 
5. Al escribir anidar bloques de código es fundamental utilizar los tabuladores inteligentemente para marcar qué bloques van dentro de otros bloques.  
Las sentencias dentro de un bloque deben comenzar un tabulador a la derecha de su sentencia de comienzo de bloque (sea una clase, función, bucle o condicional).
Si hacemos esto dentro de cada bloque se distinguirá perfectamente que está dentro de qué y nos será mucho más fácil darnos cuando cuando nos falte o sobre una llave. 
Fíjate en la diferencia a la hora de visualizar esto en los dos ejemplos que siguen para el mismo programa:
	```cs
	using UnityEngine;
	using System.Collections;
	
	public class PlayerProtector : MonoBehaviour {
	
		private GameObject enemy;
		private Vector3 vVector;
		public float runningSpeed;
		public float walkingSpeed;
		public GameObject selectedWeapon;
	
		void Start() {
			enemy = GameObject.FindWithTag("UglyEnemy");
			targetEnemy(enemy);
		}
	
		void Update() {
			float speed;
			Vector3 targetPosition;
			if (enemy != null) {
				speed = this.runningSpeed;
				targetPosition = this.enemy.transfrom.position;
				launchRocket(this.enemy);
			else {
				targetPosition = Random.insideUnitSphere * 5F;
				speed = this.walkSpeed;
			}
			Vector3 direction = targetPosition - this.transform.position;
			this.transform.position =  this.direction.normalized * speed * Time.deltaTime;
			target = searchTarget();
		}
		
		GameObject searchTarget() {
			GameObject foundEnemyCandidate;
			foundEnemyCandidate = GameObject.FindWithTag("WeakEnemy");
			foundEnemyCandidate = GameObject.FindWithTag("StrongEnemy");
			foundEnemyCandidate = GameObject.FindWithTag("UglyEnemy");
			return foundEnemyCandidate;
		}
	
		void targetEnemy(target) {
			WeaponControl selectedWeaponControl = selectedWeapon.GetComponent<WeaponControl>(); 
			if(selectedWeaponControl.ammo == 0) {
				selectedWeaponControl.reload();
			}
			selectedWeaponControl.setTarget(target);
		}
		
	}
	```
<img align="left" title="Spotting the missing parenthesis right away" width="256" src="http://i.imgur.com/67khths.gif" >Posiblemente no comprendas algunas palabras clave e identificadores en el código anterior, pero se puede leer y entender como está organizado. 
Usar tabuladores, líneas en blanco y espacios de forma inteligente ayuda a organizar visualmente nuestro código de forma que sea más fácil entender su estructura y encontrar cualquier fallo que podamos cometer al momento.
<br>
Sin embargo, si no seguimos las recomendaciones de tabulación podría acabar pareciéndose a lo siguiente:
   ```cs
	using UnityEngine;
		using System.Collections;
			public class PlayerProtector : MonoBehaviour {
		private GameObject enemy;
			private Vector3 vVector;
			public float runningSpeed;
		public float walkingSpeed;
	public GameObject selectedWeapon;
	void Start() {
	enemy = GameObject.FindWithTag("UglyEnemy");
			targetEnemy(enemy);
		}
		void Update() {
			float speed;
			Vector3 targetPosition;
			if (enemy != null) {
		speed = this.runningSpeed;
			targetPosition = this.enemy.transfrom.position;
			launchRocket(this.enemy);
		else {
			targetPosition = Random.insideUnitSphere * 5F;
			speed = this.walkSpeed;
							}
			Vector3 direction = targetPosition - this.transform.position;
			this.transform.position =  this.direction.normalized * speed * Time.deltaTime;
				target = searchTarget();
	}
		GameObject searchTarget() {
			GameObject foundEnemyCandidate;
				foundEnemyCandidate = GameObject.FindWithTag("WeakEnemy");
				foundEnemyCandidate = GameObject.FindWithTag("StrongEnemy");
				foundEnemyCandidate = GameObject.FindWithTag("UglyEnemy");
			return foundEnemyCandidate;}
			void targetEnemy(target) {
			WeaponControl selectedWeaponControl = selectedWeapon.GetComponent<WeaponControl>(); 
	if(selectedWeaponControl.ammo == 0) {
	selectedWeaponControl.reload();
	}
			selectedWeaponControl.setTarget(target);}
			}
	```
<img align="right" width="256" src="http://i.imgur.com/PnrJWLD.gif" title="Looking for the missing parenthesis">Este código compila exactamente igual que el anterior, pero sería mucho más difícil detectar un error de llaves si lo hubiera. Este tipo de error nos puede hacer perder muchas horas delante de la pantalla, sobre todo si empezamos a cambiar cosas al azar en el programa esperando dar milagrosamente con la combinación correcta de caracteres.


<br>
A medida que estudiemos nuevas estructuras de programación hablaremos del uso correcto de los separadores para esa estructura. Las anteriores constituyen lo básico para evitar horas buscando un error.