Welcome to the puzzle_game wiki! Oh yeah!
## Test
### Tema 0: Repaso
<!-- .element: class="head-left" -->
### Contenidos 
<!-- .element: class="head-right" -->
<p><br></p>

----

### Tema 0: Repaso
<!-- .element: class="head-left" -->
### 0.0.- Mecánicas de juego. 
<!-- .element: class="head-right" -->
<p><br></p>

## Un paseo por las mecánicas del juego
  * Movimiento del player.
  * Caida (no hay salto).
  * Switches (interruptores) y sus acciones.
  * Inventario (De momento sólo coge piedras).
  * Cámara (seguimiento y rotación).
  * Fin de nivel.
  

----

### Tema 0: Repaso
<!-- .element: class="head-left" -->
### 0.1.-Preparar el proyecto
<!-- .element: class="head-right" -->
<p><br></p>

## Organización del proyecto
 
Podéis descargar el proyecto [aquí](https://github.com/glantucan/puzzle_game/archive/00_BareProject.zip).

* Colocación ventanas de Unity (y guardado). 

* Nombres de carpetas y archivos en `Assets`.  

* GameObjects anidados para organizar la jerarquía de escena

* Configuración para trabajar con MonoDevelop.

  * Descarga [este archivo](https://drive.google.com/open?id=0B97mmF9E10p3SUVCQm9yXy03YXM).

  * Descomprímelo en una carpeta temporal.

  * Copia las carpetas que hay dentro a `c:\\Users\your_user_name\AppData\Roaming\MonoDevelop-Unity-5.0`.  
Borra lo que haya dentro de esa carpeta previamente.


----

### Tema 0: Repaso
<!-- .element: class="head-left" -->
### 0.2.- GameObjects y Componentes
<!-- .element: class="head-right" -->
<p><br></p>

## GameObjects y Componentes
* **GameObject**: pieza básica para construir objetos de juego
* **Componente**: Configura el comportamiento y aspecto del GameObject.
  * Componente `Transfrom` (posición, rotación y escala)
  * Otros componentes típicos
    * `MeshFilter` -> Definición de la malla (Vértices y aristas)
    * `MeshRenderer` -> material: texturas, color, shaders...
    * `Collider` -> *Solidez* del game object.
    * `Rigidbody` -> Propiedades *físicas* del gameobject
    * ...
  * Scripts (que heredan las propiedades de `MonoBehaviour`)
    Cuando no haya un componente prefabricado que haga lo que queremos, lo creamos nosotros en C#.


----

### Tema 0: Repaso
<!-- .element: class="head-left" -->
### 0.3.- Scripts y MonoBehaviour
<!-- .element: class="head-right" -->
<p><br></p>

### Primero vamos a hacer las cosas mal.
#### => Para que entendáis por qué hay que hacerlas bien.
* Vamos a meter todas las mecánicas del juego en un sólo componente.  
* Acabaremos con un script de más de 300 líneas
  * Veremos que nos falta mucho por hacer para acabar el juego
  * Nos daremos cuenta de que es prácticamente imposible orientarse entre tanto código.
  * Hacer cambios en una mecánica afecta al código de las otras. Modificar un pequeño detalle desencadena cascadas de cambios que no acaban nunca.

<p></p>

### Después haremos las cosas bien
#### => divide y vencerás:

* Cada pieza del juego va en un componente diferente.
* Cada pieza es lo más independiente de las otras que se pueda.
  * Veremos que todo es mucho más claro y manejable
  * Podremos cambiar y añadir cosas sin cambiar código de otras piezas.

---

### Tema 0: Repaso
<!-- .element: class="head-left" -->
### 0.3.- Scripts y MonoBehaviour
<!-- .element: class="head-right" -->
<p><br></p>

### Creando el componente `Player`
1. Crear un nuevo Script
  => En la carpeta `Scripts` de nuestros *Assets* -> Click con el botón derecho -> *Create* -> *C# Script*  
2. Poned `Player` como nombre
3. El nombre de la clase coincide con el nombre del archivo. 
**Esto debe cumplirse siempre**. Si no el script no funcionará.
4. <!-- .element: class="fragment" --> Arrastrad el script de su carpeta en Assets/Scripts al gameobject *Player* 


Hi man! 
<!-- .element: class="fragment" -->