24/02/21
## Lista
Conjunto de símbolos relacionados entre si
* Cualquier símbolo es una expresión validad
* Inician con paréntesis y cierra con paréntesis () -> lista nula
* (num1, num2, num3)
* Pueden haber listas de lista 
### Funciones CAR Y CDR
* CAR: saca el primer elemento de la lista, si se le aplica a una lista vacía da error
* **SINTAX**
* ( car '()) 
* CDR: devuelve una lista que contiene todos los elementos menos el primero, si se aplica a una lista vacía da error
* **SINTAX** 
* (cdr '())


Se pueden combinar los car y Cdr para obtener los valores deseados.
* Tienen formas abreviadas

## Funciones list?, equal?, null?, cons
* Estas funciones devuelven true o false.
* sirve para saber si es lista, igual, nulo.
* Cons inserta un valor a una lista, recibe dos argumento el elemento y la lista.
 
26/02/2021

## Conjuntos Vectores y matrices
### Conjuntos 
* Son sets de elementos que no se repiten
* son colecciones de elementos
* A los objetos se le llaman elementos del conjunto
* Las listas se utilizan para representar conjuntos
* Se representan con {} pero en sintaxis se usa ()
* No deben tener elementos repetidos -----> condición 1
* No hay orden en sus elementos ----------> condición 2
* Dos conjuntos son iguales si tienen los mismos elementos sin importar el orden

### Vectores
* Arreglo de números de la forma V= [v[1] v[2]..]
* Se representan en listas de la forma V= (v[1] v[2]..)
* Los elementos v[i] se denominan componentes
* Si el vector está vacío es vector nulo 
* Dos vectores son iguales si poseen los mismo objetos en el mismo orden

### Matrices
* Arreglos rectangular
* Si se representa por filas, se puede representar como una lista de listas

## Árboles
* Es una estructura jerárquica sobre un conjuntos de objetos llamados nodos
* La jerarquía de los nodos se establece entre conectores (ramas)

 Se puede definir recursivamente de la siguientes forma
* El árbol no es nulo 
* Existe un nodo especial llamado raíz 
* Los nodos se parten en subconjuntos T1, T2,... Tn con n<0, donde cada uno de estos elementos es a su vez un árbol. Cada uno de los elementos Ti, i=1,...n, se llaman subárboles y poseen un raíz 

### Arboles binarios
* Cada nodo se asocia solo con dos nodos
* El nodo raíz es nodo padre y los sub nodos son hijo derecho e izquierdo.
* Si no tiene hijos se dice que es un nodo hoja y sus hijos son nulos (estos se pueden omitir en la representación) 
* Operaciones básicas: crear nodo, hijo izquierdo, hijo derecho, hoja, nodo, localizar, insertar, eliminar

