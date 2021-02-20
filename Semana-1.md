# Introducción al Curso 17/02/21
## Paradigma Funcional 
El objetivo de los lenguajes es la búsqueda de diseñar lenguaje qu combinen poder expresivo con simplicidad y eficiencia 
* Ada y PL/1 ya no se usa y fue diseñado por un grupo grande de personas
### ¿Por qué se debería estudiar lenguajes de programación?
* Mejora la habilidad de diseño de algoritmos
* Mejora el uso del lenguaje de programación disponible
* Hacer posible una mejor elección de lenguaje de programación 
* Facilita el diseño de un nuevo lenguaje

### Requisitos de un lenguaje
* **Universal**: todo problema que pueda ser resuelto en una computadora debe ser posible de programar con el lenguaje.
* **Natural**: debe facilitar la resolución de problemas al menos para el area de aplicación 
* **Implementable:** Debe ser posible ejecutar todo programa bien formado en dicho lenguaje. 

// agregar

### Sintaxis y Semántica
La sintaxis se refiere a la estructura del lenguajes, como es leído por los programadores y la semántica es el significado, es decir como se comporta cuando son ejecutados y como son interpretados por el programador 
* Si un programa compila es que sintácticamente está bien formado pero no necesariamente es que tenga lógica.

### Procesadores de lenguajes
* Es cualquier sistema para procesamiento de programa 

### Programas de alto nivel 
* Es la forma de expresar un algoritmo de forma simple para el entendimiento humano
* Es capacidad cognitiva humana 
* Son independientes a lo que ejecutan 
* Son compilados en lenguaje maquina o son interpretados
* Fue diseñado en los 50 
* Se siguen desarrollando nuevos lenguajes y paradigmas. 

# Continuación introducción 19/02/21
* Ejemplo de lenguaje de alto nivel es que se crea un archivo javacode cuando se compila el programa.
## Paradigmas de programación 
* **Imperativo** usa comandos para actualizar variables .
* ** funcional** ave uso de funciones como objeto de primera clase. Se basa en funciones sobre lista y abriles
**Lógico** uso de principios lógicos para hacer dediciones que resuelven problemas. se caracteriza por el uso de relaciones. están mas basados en un subconjuntos de la lógica matemática

## Lenguajes de programación
### FORTRAN 
* Desarrollado por IBM
* Introduce expresiones simbólicas 
* Introduce los arreglos 
* Era considerado de muy bajo nivel 
* Sus flujos de control eran bastante afectados por saltos condicionales y no condicionales (if, else)
* Tenia instrucciones jump disfrazadas
* Ultima versión en 1997

### COBOL
* Creado en el 59
* Concepto innovador, se puede definir tipos de datos
* Idea de un lenguaje con un área de aplicación no numérica 
### ALGOL 60
* Creado en el 60 y suceso de ALGO 58
* Fuel primer lenguaje diseñado para comunicarse con algoritmos y no solo para programar una computadora.
* Usa estructuras de bloque, es decir que permite declarar los elementos cuando el programa los necesita y no solo al inicio.
* Influyó en muchos lenguajes CPL, BCPL, SIMULA, Pascal

### PL1
* IBM en el 70
* Combina combina la capacidad numérica de FORTRAN y ALGOL y habilidades de procesamiento de COBOL 
*es considerado muy difícil 

### PASCAL 
* Es el más popular de los programas debido a su simpleza y sistematización eficiente
* De los primeros en ser ricos en estructura de control, tipos de daros y definiciones de datos
* Estaba enfocado a la enseñanza de los principios de la enseñanza de programación

### C
* creado en el 72
* Originalmente diseñado para ser el lenguaje de programación para UNIX
* Diseñado en para programar en alto y bajo nivel.
* Su capacidad para el bajo nivel es mal usado en sistemas no portables y son difíciles de mantener 
### c++
* Creado en los 80 , extiende el lenguaje c
* Permite la manipulación de objetos
* Esto lo hizo muy popular
### Java
* Fue diseñado para simplificar C++ de manera drástica
* Es usado para POO, pero también puede usarse para programación distribuida y programación concurrente.
* Posee una implementación altamente portable gracias a su maquina virtual

## LISP

### PROLOG
* creado en los 70 en la universidad de Marsella
* Lenguaje clásico para la programación lógica 

# Programación Funcional
* Combina funciones para crear funciones más poderosas.
* Toma un elemento de un conjunto (dominio) y le asigna otro elemento de otro dominio (rango)
* Enfatiza la evaluación de expresiones antes de la ejecución de comandos
* está constituido enteramente por funciones, el programa principal es una función que toma el argumento principal y da la salida del programa
* La  función principal se define en términos de otra funciones, y estas en otras, esta cadena finaliza en funciones predefinidas o primitivas 
* C no es funcional porque este tiene asignaciones, ciclos iterativos y variables, y esto no lo tiene los funcionales.
* Funciones se pueden manipular como datos, es decir que reciben como argumentos o retornan funciones , a esto se le llama funciones de alto orden 
* Declaración de tipos algebraicos 
### Inferencia de tipos
Los sistemas de tipos de lenguajes de programación se han dividido en dos:
* **Estrictos:** El programador define el tipo de las variables y funciones, deben ceñirse a estos
* ** No estrictos:** Se pueden obviar las declaraciones

Los sistemas de inferencia de tipos es un punto intermedio entre los dos esquemas, es decir no se declara pero conservan el carácter estricto del sistema de tipos

** El paradigma funcional tiene tipado de inferencia de tipos.**
### Emparejamiento de patrones 
Permite definir funciones por casos, permite una mayor expresividad al lenguaje, permitiendo un código claro, sencillo y conciso  
### Lenguajes funcionales 
* Hace uso de las propiedades matemáticas de las funiciones. 
* Tienen operaciones que permiten comobinar funciones para crea funciones más complejas
### Componentes de los lenguajes funcionales
* Conjunto de operaciones primitivas
* Conjuntos de formas funcionales que combinan funciones
* La operación de aplicar una funcion a susu argumentos y producir un calor
* Conjunto de objetos primitivos
* Mecanismo para ligar nombre con una nueva función 

### Lenguaje FP
* Lenguaje simple funcional y puro 
* Creado en los 70
* No hay variables
* Principales bases de datos son valores de base y secuencias
* Valores atómicos (boolean, enteros, caracteres)
### LISP (Liste processing)
* Muy cercano a lenguaje funcional 
* Creado en el 58
* Para mejorar la eficiencia contiene características no funcionales 
* Tiene un conjunto pequeño de primitivas
* Provee poderosas facilidades de estructuramiento de datos 




