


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