# TRABAJO DE CONSULTA
## INTRODUCCIÓN
Dentro de las matemáticas existen varios métodos de integración numérica las cuales se pueden implementar dentro de programación para facilitar procesos matemáticos, el día de hoy se va a analizar e implementar un método de integración numérica en el idioma de programación Scala 3.

## SIMPSON 1/3
El método de integración de Simpson 1/3 es una técnica numérica para aproximar la integral definida de una función. El método de Simpson 1/3 es especialmente recomendable cuando se está aproximando la integral definida de una función "suave" y relativamente regular.

La formula de este método de integración es la siguiente:
![image](https://github.com/JuanPabloS1610/Trabajo-de-consulta/assets/116182097/221cb64d-de5a-4e22-972a-1fb6aa01722a)

donde x corresponde a:
![image](https://github.com/JuanPabloS1610/Trabajo-de-consulta/assets/116182097/2d3135b8-1a66-4d04-b198-7dc57cd2fbcb)

Un ejemplo de aproximación puede ser lo siguiente:
![image](https://github.com/JuanPabloS1610/Trabajo-de-consulta/assets/116182097/15bbface-7090-4636-ab6d-f11ad4ea0308)

## IMPLEMENTACIÓN DEL CODIGO
En cuanto la implementación del código, primeramente se crea una función con nombre llamada "integración" en la cual se implementa la formula del método Simpson 1/3 para calcular el valor aproximado de cualquier función.
Esta función contiene 3 parámetros, el parámetro f que recibe un Doublé y devuelve un Doublé, el parámetro a y b los cuales son los limites de la integral definida.

```scala

def integracion (f:Double => Double, a: Int, b:Int): Double = (b - a) * ((f(a) + 4* (f((a+b)/2))+f(b)) / 6)

```

## APROXIMACIÓN DE INTEGRALES DEFINIDAS 

Para implementar integrales definidas dentro de Scala 3, se crea una función sin nombre la cual va a tener un parámetro x que recibe un Double, posteriormente se implemente la integral que se desea aproximar, por ultimo se crea otra función la cual se va a encargar de calcular el resultado en base a los limites que nos de la función usando la función llamada "integración" que se creó anteriormente.

```scala

val funcion1 = (x:Double) => (-x*x + 8*x - 12)
val resultado1 = integracion(funcion1, 3, 5)

```

En este caso se crea la función llamada funcion1 para implementar integral definida, en la función llamada resultado1 se llama al método "integración" y se colocan los limites de la integral, en este caso los limites van desde 3 hasta 5.

## CALCULAR EL ERROR EN CADA APROXIMACIÓN

Dentro de cada aproximación existe un pequeño margen de error que se debe calcular, para esto se debe sacar el valor absoluto de la resta entre el valor esperado y el valor obtenido, entonces, se debe implementar una función que se encargue de calcular este margen de error.

```scala

def calcularValorAbsoluto (valorEsperado: Double, valorObtenido: Double):Double = scala.math.abs(valorEsperado - valorObtenido)

```

En este caso, se crea una funcion llamada "calcularValorAbsoluto" la cual obtiene como parametros "valorEsperado" y "valorObtenido", ambos reciben valores de tipo Double. Posteriormente se consigue el valor absoluto de la resta anteriormente mencionada con un metodo de Scala 3 llamado scala.math.abs el cual se encarga principalmente de calcular el valor absoluto de cualquier operación. 

Para terminar, se debe crear otra función que llame a la función anteriormente mencionada para calcular el error que exista en cada aproximación en base al valor esperado y el valor obtenido la cual es la siguiente:

```scala

val Error1 = calcularValorAbsoluto(7.33, resultado1)

```

Se crea la función llamada Error1 que llama a la función implementada anteriormente y recibe el valor esperado que se lo implementa directamente y el valor obtenido el cual se consigue de la función implementada para calcular la aproximación de la integral definida.





   