03/03/21
# Documentación 
* Nombre
* Descripción
* Entradas
* Salidas
* camelCase
# Grafos
* Consiste en un conjunto de nodos n y un conjuntos de arcos a.
* Un arco es un par odedenado de nodos
* En raquet:

N= (n1, n2 ,..)

A= ((n1,n2)(n2n3)...)

* Puede tener arcos bidireccionales.
* Se pueden representar como un árbol.
* Varias formas de representar un grafo, ver ejemplos.

## Recorrer un grafo
### Profundidad 
* Se recorre hasta el último nodo y se va subiendo
* pila
### Anchura
* Se recorre por pisos 
* cola 

Cuando usar cual, esto depende de lo que se está buscando, de las estructuras y de las pruebas de rendimiento.

### Operaciones necesarias
* (solución? fin ruta) ---> verifica si es una solución.
* (Vecinos ele grafo) 
* (extender ruta grafo) ----> meterlos en la cola


// Quiz paradigma funcional

05/03/21

Se realiza la entrega de la tarea programable 1 --> fecha de entrega 19 de marzo

Entregar el taller el viernes de semana 4.

# Paradigma Lógico 

### PROLOG
* Fue diseñado en los 70
* Lenguaje clásico para lo lógico 
* Se ha ampliado con características no lógicas
* Experimento para inteligencia artificial
* Es no tipado
* Se puede comparar usando =
* No tipado es diferente a dinámicamente tipado.
### Cláusulas de Horn
* Tablas de verdad
* Clausula: Disyunción finita de cero o mas literales (o)
* Clausula de Horn: contiene como máximo una literal positiva
* Usa premisas para llegar a dar un valor de verdad.
* Las clausulas se clasifican en: 
* ** negativas:** si todos sus literales son negativos
* **Definitivas:** si tienen una positiva

* Hechos: son unitarias, especificas, incondicionadas, representan un hecho acerca de los objetos, relaciones elementales entre objetos. 
* Reglas: si n>0, relaciones condicionadas entre los objetos y dependencias.

### Hechos y deducciones
* El uso de hechos y reglas para representar información
* El usos de deducciones para responder consultas 
* Prolog es el mecanismo de deducción.

### Elementos básicos
* Átomos: numero, átomos y estructuras
* Listas []: se representa con comas y corchetes
* Tiras: es una lista de entero donde cada uno representa un caracter. Hola = [58, 12, 45, 68]
* Expresiones: variables literal, numérica, los términos aparecen como argumentos de las relaciones R(T1, ..., Tn).
* Variable: es como incógnita: indica a un valor fijo pero desconocido, se representan con la inicial mayúscula. Es decir como una ecuación. 


### Esquema condicional
* La "Y" se define como ","
* La "O" se puede define con varas clausulas para el mismo predicado o con ";"




