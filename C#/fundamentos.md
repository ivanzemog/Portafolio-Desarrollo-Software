## Que es  C Sharp
Es un lenguaje de programación que solo puede ser compilado, este es un lenguaje de alto nivel.
## Que es una DLL
Es una compilación de un programa original escrito en lenguaje Csharp
## Que es un CLR
Donde se ejecuta la DLL , el CLR es donde se crea el ambiente para ejecutar la DLL , acá se traduce del lenguaje de programación a lenguaje maquina , ose binario para que la computadora logre entender el código que se escribió. 

## Comentarios en C Sharp
Los cometarios no se compilan, para realizar comentarios de una línea se utiliza "//" ,para comentarios de múltiples líneas se utiliza "/*" y se cierra "*/".

## Sintaxis de C Sharp
-En C Sharp las variables deben iniciar la primera palabra en minuscula y las segunda palabra en mayuscula. 
- Console.WriteLine("") : Permite imprimir por pantalla.
-  El signo "+" : Permite concatenar texto con Variables o variables con variables.
-  Var : manera para declarar variables de manera implícita , automáticamente entiende el tipo de variable.
- Cuando se declara un numero decimal y se guarda en un tipo de dato float se debe utilizar la letra f , ejemplo: floar = 32.5f .
- Cuando se declara un numero decimal y se guarda en un tipo de dato decimal se debe utilizar la letra m , ejemplo: floar = 32.5m .
- cosnt: Permite declarar constantes en C#, nunca cambien en el tiempo son inmutables.
- null : Para poder declarar valoes nulos se coloca "?", ejemplo int?.
- parse : permite trasformas el tipo de dato a otro.
- El signo "!" afirma en una opereacion que no va llegar u  valor nulo , ejemplo parse.int(ejmeplo!)
- El signo "$" permite concatenar valores usando {}
- continue : permite continuar con el programa , esto funciona cuando tenemos una excepción para continuar con el programa sin que guarde los resultados anteriores.
- void: palabra reservada para crear un método.
- Get : permite crear métodos que devuelvan un valor.

## Tipo de datos en C Sharp 
### Variables declarados por valor
Guardan un espacio en memoria.}
- int : Guarda números enteros.
- long
- float : Guarda números decimales.
- double : Guarda números decimales.
- byte    : Guarada números enteros muy pequeños "0-256".
- decimal : Guarda números decimales.
- short
- char  : Guarda solo un carácter 
- bool : Solo tiene dos valores "True o False". 
## Variables declarados por referencia
Se indica el espacio de memoria por referencia a donde se debe llegar.
- object
- String : Guarda cadenas de texto.
- dynamic

## Operadores Matemáticos
- Suma +
- Resta -
- Multiplicación *
- División /
## operadores Asignacion
- =
- += permite realizar la suma
- -= permite restar
- *= permite mutiplicar
- /= permite dividir
## condicionales y bucles 
- if y else : Permite validar si una condicion cumple o no.
- Switch : permite tener varias casos, según lo nesecitamos en el programa
- for : permite realizar un bucle segun las veces que nesecitamos.
- while
- do while
## Excepciones 
Error que ocurre dentro del programa con la excepción podemos capturar el error y validar que sucede.
- try {} : acá se puede evaluar una operación que esta sucediendo.
- catch {Exeptio}: captura el error que se produce en la operación que se esta realizando.
## Metodos en C# void (no devuelven valor)
Los métodos permiten factorizar la lógica, permite tener una parte de lógica no mayor a 20 líneas de código, si es mayor de 20 se debe crear otro método. El método debe ser llamada ya que el código que esta en el método esta encapsulado.
Los métodos se crear con la palabra reservada "void".
Los métodos reciben parámetros que son variables que ingresan al interior del metodo.  
los metodos pueden tener un valor por defecto en los parametros , ejemplo void suma (int num = 1, int num2 = 3).
los parámetros por referencia es cuando esperamos que el método nos devuelva un valor , para declarar la variable de salida colocamos la palabra "out" en le método  y declaramos la variable cuando invocamos el método para esperar lo que devuelve el método. 
Los métodos se declaran en mayúsculas. 
## Metodos return value (Devuelven valor) 
Con la palabra "return" devuelve lo que tiene el método. 
## Tuplas 
permite almacenar varios elementos de manera ordenada y valores unicos.

  



