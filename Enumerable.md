Metodo Map de Enumerable permite modificar los elementos del array o rango.: 

### (1..10).map {|x| x*2}


Ordenar el arreglo: 

### [3,1,2].sort   


Permite obtener la suma de todos los elementos, reduciendo a una sola expresion:

### [2,3,4].reduce(0) {|sum,v| sum + v}       

Para SELECCIONAR numeros pares 

### [2,3,4].select { |n| n.even?}

salida : [2,4]