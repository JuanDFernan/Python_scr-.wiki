## Orden de Operaciones

* Primero parentesis
* Potencias
* productos y divisiones 
* sumasa y restas 

## Números Complejos 
* Par ordenado de números reales
* Parte real, primer elemento del par ordenado. 
* Parte imaginaria, segundo elemento del par ordenado. 
Para representarlos en python se hace con j

`z = 2 + 5j` (Parte imaginaria pegada)

También se puede con:

`z = complex(1, -7)`

Se puede extraer la parte real con la funcion `.real` `z.real`

La letra j siempre tiene que ir precedida por el número que conforma su parte imaginaria, asi sea 1 

Para calcular el modulo se usa `abs()`

Para calcular el argumento de un número complejo, se utiliza la funcion `phase()` del paquete cmath

`import cmath`
`cmath.phase(x)`