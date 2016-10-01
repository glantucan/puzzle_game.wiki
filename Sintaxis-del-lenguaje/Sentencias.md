## Sentencias de un programa. Los tornillos poleas y engranajes de un programa



Aunque cada lenguaje tiene reglas propias, todos tienen muchas en común, especialmente en cuanto a las piezas básicas con las que se construyen. En concreto, hay una jerarquía que siguen todos los lenguajes. En el nivel más básico la estructura jerárquica de un programa es como sigue:

***Programa > Sentencias > Expresiones > Operandos y Operadores***

Los ***programas*** se construyen escribiendo ***sentencias*** que están compuestas por ***expresiones*** que, a su vez, se construyen a partir de ***operandos*** y ***operadores***.

En una primera aproximación simple, podemos decir que:

* Los **operandos** son valores sobre los que actúa un **operador**. Por ejemplo:
  ```
  4 + 5
  ```
  En esta expresión, `4` y `5` son dos operandos sobre los que actúa el operador suma: `+`.
* Los **operadores** producen nuevos valores a partir de otros previamente existentes, como en el ejemplo anterior.
* Una **expresión** es un conjunto de **operandos** y **operadores** que producen un valor como resultado. **`[RECONSIDERAR DEFINICIÓN]`** `-> An expression in a programming language is a combination of one or more explicit values, constants, variables, operators, and functions that the programming language interprets (according to its particular rules of precedence and of association) and computes to produce ("to return", in a stateful environment) another value. This process, as for mathematical expressions, is called evaluation.`
* Una **sentencia** es un conjunto de expresiones que constituyen una orden completa del programa en el que estamos trabajando. Siempre termina en punto y coma. Por ejemplo:
```
suma = 4 + 5;
```
Es una **sentencia** con la que le estamos ordenando al sistema guarde en la variable `suma` el valor resultado de la expresión `4 + 5` que consta de un **operador**, `+ `, y dos operandos, `4` y `5`.