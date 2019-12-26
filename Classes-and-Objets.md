### Algo interesante del cuerpo de las clases en Ruby es que son expresiones como las mayoria de las cosas.Por lo tanto se ejecutan como cualquier otro bloque de codigo.

Names classes start with Capital letter  and user CamelCase : ej 👍 
class NombreDeMiClase
end

Instancia de una Clase:

instancia = NombreDeMiClase.new

Variables vs Objetos: En Ruby todos son objetos, exceptos las variables que son etiquetas  para los objetos.
una forma de ver el id de un objeto: 
Ej: a = "abc"
b = a 
a.inspect
b.inspect 
MOSTRARAN LAS MISMAS DIRECCIONES YA QUE ES UN UNICO OBJETO
PARA CLONAR 
a.clone
instancia.object_id 

Variables de instancia:

`class SpaceShip`
  `def launch(destination)`
    `@destination = destination   # variable de instancia`
    `#go towards destination`
  `end`
`end`

`ship = SpaceShip.new`
`ship.launch("Tierra")`

`puts ship.inspect   # El metodo de instancia inspect permite inspeccionar el objeto`
p ship  #hace lo mismo que inspect  SIRVE PARA INSPECCIONAR UN OBJETO