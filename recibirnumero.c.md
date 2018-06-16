Este es el modulo que se encarga de recibir el numero que tecleé el usuario y guardarlo, contar cuantas cifras tiene y dividirlo en pares (guardando cada par en un arreglo par[] con 5 pocisiones).

Utiliza las bibliotecas de las funciones hacerpares.c y encontrarnumero.c

Header:

`void recibirnumero (int r, int N, int par[5])`

La funcion tiene como arcumentos

* `r`: una variable de tipo entero que representa el numero que tecleó el usuario.
* `N`: una variable donde se almacenará el numero de dígitos del valor de r.
* `par[5]`: un arreglo de enteros donde se almacenara cada uno de los pares que obtenemos al dividir el valor de `r`.

Como su tipo es void, solo modifica las variables ingresadas como argumentos
* `r`: no es modificada
* `N`: ahora posee el numero de digitos del valor de r (ver funcion encontrarn.c).
* `par[]`: ahora almacena en cada una de sus posiciones los pares obtenidos de haber dividido el numero r (ver funcion hacerpares.c).