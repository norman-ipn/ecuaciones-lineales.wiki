### **NO CONFUNDIR CON encontrarnumero.c**
Header:

`int
encontrarn (int r)`

La función tiene como argumento:
* `r`: una variable de tipo entero que representa el numero tecleado por el usuario.

La función devuelve el numero de dígitos tiene el valor de `r`

Ejemplos:

`r = 584, encontrarn(r) = 3`

`r = 988634, encontrarn(r) = 6`

`r = 5698321633, encontrarn(r) = 10`

Si el valor de `r` excede 2147483647, imprimirá el mensaje "Ingrese un numero valido."

Si el valor de `r` es negativo, imprimirá el mensaje "Ingrese un numero valido."

Si el valor de `r` es 0, imprimirá el mensaje "Su raíz cuadrada es: 0"

Si el valor de `r` es 1, imprimirá el mensaje "Su raíz cuadrada es: 1"

Dentro del código, no se usó `switch case` ya que este solo trabaja con valores enteros, no con comparadores (&&, ||, <, >).