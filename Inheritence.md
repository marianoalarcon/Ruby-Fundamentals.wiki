## Una Clase puede heredar de una sola Clase, no se permite herencia Multiple.
## Si no se especifica lo contrario, las clases heredan de la Clase OBJECT .
## En algunas ocaciones puede ser útil heredar de la clase en blanco BlanckState -> Basic Object , cuando pudiera haber conflictos de nombres de metodos de la clase Objetos.

### el metodo superclass permite ver de que Clase se hereda, osea ver el padre.
EJ : puts Tecnico.superclass

La palabra reservada SUPER permite que se pueda heredar las funcionabilidades de un metodo de la clase padre.Se debe tener en cuenta los parametros que recibe el metodo y pasarselo desde SUPER 

No existiria la idea de clase Abstracta. 

`class Person`
  `def initialize(name,sourname, age)`
    `@nombre = name`
    `@apellido = sourname`
    `@edad = age`
  `end`

  `def mostrar`
    `puts nombre`
    `puts apellido`
    `puts edad`

  `end`
  `attr_accessor :nombre, :apellido, :edad`
`end`

`class Client < Person`
  `attr_accessor :codCliente`

  `def initialize(name,sourname,age,codCliente)`
    `@codCliente = codCliente`
    `super(name,sourname,age)`
  `end`
  `def mostrar`
    `puts codCliente`
    `super`
  `end`
`end`

`c1 = Client.new("Peter","Park",21,222)`
`c1.mostrar`