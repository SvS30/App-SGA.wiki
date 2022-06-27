Welcome to the App-SGA wiki!

La problemática a satisfacer con este programa es: en un **mundo 2D**, dada la posición de un **objeto fijo en coordenadas (X, Y)**, **un cañón** ubicado **en el origen (0,0)**, deberá de tener una configuración del cañón, con la cual llegue a **impactar al objetivo**, o que el **impacto este a 0.6 m** del objetivo.

Por lo tanto, los mejores individuos serán los que tengan menor distancia entre el impacto y el objetivo.
En esta aplicación consideraremos como individuos la **configuración del cañón**, la cual contempla: **Velocidad Inicial, Ángulo de elevación, Ángulo azimuth**.

Es necesario tomar en cuenta los siguientes conceptos para un mejor entendimiento.
- Población: Conjunto de individuos.
- Individuo: Solución a la problemática planteada.
- Fitness: Valor de la función para cada individuo.
- Ángulo de elevación: Es la distancia angular vertical.
- Ángulo de azimuth: Es la distancia angular horizontal.
- Abscisa: Coordenada horizontal en un plano cartesiano.
- Ordenada: Coordenada vertical en un plano cartesiano.

<details> <summary>Introducción</summary>
Un algoritmo genético es una técnica de inteligencia artificial inspirada en la idea de que el que sobrevive es el que está mejor adaptado al medio, es decir la misma que subyace a la teoría de la evolución que formuló Charles Darwin y que combina esa idea de la evolución con la genética.

**¿Cómo se implementa esto con fórmulas matemáticas?** Pues lo que haces es transformar la resolución de cualquier problema en un conjunto de soluciones en el que cada una de ellas funciona como si fuera un individuo. Abordas los problemas de manera que puedas decir, este conjunto de soluciones es como una población, una población de soluciones.
</details>

<details> <summary>Explicación de Métodos</summary>
Para poder llevar a cabo estos algoritmos, y saber la solución o el conjunto de soluciones, es necesario que la población (individuos) pase por acciones semejantes a las que actúan en la evolución biológica (selección, cruza, mutación). En este caso, nuestra población pasó por estos métodos:

- Distancia entre 2 puntos
  - √(x2-x1)<sup>2</sup> + (Y2-Y1)<sup>2</sup>
    - <code>X1,Y1: Coordenadas, punto 1.</code>
    - <code>X2,Y2: Coordenadas, punto 2</code>

- Alcance máximo: Alcance del tiro parabólico.
  - xMax = ( Vo<sup>2</sup> &bull; sin(2θ) ) / g
    - θ: ángulo de elevación
    - Vo: velocidad inicial
    - g: gravedad

- Convertir coordenadas: Polares :arrow_right: Cartesianas
  - X = xMax &bull; cos(α)
  - Y = xMax &bull; sin(α)
    - α: ángulo azimuth

- Posición X: Posición en eje X del tiro parabólico
  - x = x + Vo &bull; cos(θ) &bull; t
    - Vo: velocidad inicial
    - θ: ángulo de elevación
    - t: tiempo recorrido (incrementos de 0.0.1)

- Posición Y: Posición en eje Y del tiro parabólico
  - x = x + Vo &bull; sin(θ) &bull; t - g &bull; t<sup>2</sup>
    - Vo: velocidad inicial
    - θ: ángulo de elevación
    - t: tiempo recorrido (incrementos de 0.0.1)
    - g: gravedad

- Selección (Competencia): aleatorizar parejas
  - Dado el conjunto de individuos, estos se desordenaran.
  - Una vez desordenados, se escogerán parejas secuencialmente, con ello aseguramos que la "genética" o "descendencia" sea más diversa y genere mejores individuos.

- Cruza
  - Tomando parejas de individuos, se deberán tomar los valores de los `genes a cruzar`.
    - <code>p1=18.5</code> <code>p2=20.3</code>
  - Se debe de generar un número aleatorio entre (0, 1)
    - <code>a = 0.347</code>
  - Calculamos el valor del hijo de `p1` y `p2`
    - <code>h1 = a&bull;p1 + (1-a) &bull; p2 = 19.68</code>
    - <code>h2 = a&bull;p2 + (1-a) *z p1= 19.12</code>

- Mutación: en una etapa.
  - Tomando el valor el `gen` de un individuo.
    - <code>h = 19.68</code>
  - Se debe de generar un número aleatorio entre (-1, 1).
    - <code>y = -0.5</code>
  - Calculamos el rango de la nueva configuración al origen, con el método `Distancia entre 2 puntos`.
  - Calculamos el valor del hijo de `h`.
    - <code>h = h + y*(r/2)= 11.98</code>

- Poda: Estrategia 1
  - Eliminar las peores soluciones (individuos con peor fitness) que sobrepasan el limite de población, comparando con los demás individuos.

- Clonación
  - En caso de una población impar, se clonaría el ultimo individuo a sí mismo.
</details>