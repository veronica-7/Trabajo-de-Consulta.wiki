# TRABAJO DE CONSULTA

```scala
/* Se define la función integracion que va a ser nuestra función principal */
scala> def integracion(a:Double, b:Double, h:(Double, Double)=>Double, f:Double=>Double):Double ={
     | (b-a)*((f(a)+4*f(h(a,b))+f(b))/6)
     | }
 f: Double => Double): Double

/* Función de X̄ nombrada como h */
scala> def h(a:Double, b:Double):Double ={
     | (a+b)/2
     | }
def h(a: Double, b: Double): Double
```