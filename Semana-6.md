Clase 1 24/03/21

Quiz de paradigma lógico Viernes 26 de marzo

Lunes 5 de abril a las 5:00pm revisión tarea Corta 1
# Paradigma de programación imperativo
* Viene del significado comandar
* Describe la programación como un conjunto de comandos o instrucciones
* Fue el primer paradigma 50s
* Fue hasta los 90s como predominante

## C
* Desarrollado en el 69 y el 72
* Diseñado para Unix.
* Se usa para bajo (mal usado) y alto nivel

### Expresiones y operadores
* Variables: con letras mayúsculas (constantes) o minúsculas  (variables)
* Las constantes deben estar en un archivo aparte.
* Enteros: el tipo entero más eficiente en cálculos y ciclos en el bus de memoria.
* Tiene modificadores de tamaños (short 2 bytes, int 4 bytes y long int 31 bytes).
* Algunos tienen long long (64 bits)
* Debe alamcenar al menos +/- 32767.

### Enteros
* el unsigned: se aplica a todos los entero, solo almacena valores positivos, pero es del mismo tamaño que el de los signed, usa modulo en caso de rabalse y no genera errores
* char: pequeños enteros de 8 nits, +*127, dependiendo puede tener signo o no.
* Wchart: caracteres amplias para almacenar caracteres extendidos

Ejemplo :
* unsigned int: unsigned 
* short int : short
* unsigned long int: unsigned long

* No existen strings, se representa por arreglos.
* Las constantes consecutivas de caracteres son concatenadas en momento de compilación

### Flotantes
* Tienen un rango de +-10^37
* Float: 6 decimales
* double: 10 decimales  
### Void
* Es usado para no retornar nada
* Se utiliza para especificar un puntero genérico
* Las constantes son int por defecto o si son largos se usan long o unsigned

* char: un solo byte

# Contantes
* Una constante Long se escribe con L
* constantes sin signo U o u.
* UL es unsigned Long
* Las constantes de signo flotante con tienen un punto 
* Los enteros se puede especificar en octal o hexadecimal 
* Un 0x (hexadecimal).
* Un 0 es para octal

### Alcance y duración de las variables
* Alcance de una variables: es desde donde puede ser accesada
* Variables declaradas dentro de una función son variables de bloque, o locales
* Las otras son de alcance global.
* La duración de una variables: los automatic duran mientras se ejecute la función o bloque
* Para globales es static lo que dura el programa 
 
### Ligado de variables
* Las globales se pueden usar en múltiples archivos fuente
* Para relacionarlos se usa una declaración externa.
* Ejemplo: ver

// ver tablas de porcentajes para los prints

** Retorno de carro:** es como lo que hacían las máquinas de escribir

### if/else
* Usado para decisiones
* El else es opcional
* EL switch es parecido pero para multiples vias, pero usa un break para parar.

### Loops
* Recorridos sobre ciertas estructuras.
* (while y for).
