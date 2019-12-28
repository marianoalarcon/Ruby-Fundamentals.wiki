### Las excepciones se encapsulan en un objeto de EXCEPCION  DE CLASE o en una de su subclases.
Existen dos formas:

`def traer_dato(x,y)`
  `x/y`
`end`
`def say_hello`
  `puts "Hello its me"`
`end`
`def division(x,y)`
`***1)   begin`

    `traer_dato(x,y)`
  `rescue Exception => e`
    `puts "no se puede dividir por cero   " + e.to_s`
  `end`
  `say_hello`
`end`

`def division_2(x,y)`
  `say_hello`
  `traer_dato(x,y)`
  `true`
`***2)  rescue Exception => e`
    `puts "no se puede dividir por cero   " + e.to_s`
    `false`
`end`


`puts division_2(2,0)`

# ## Ruby define bastantes excetions de clases, pero estas tres son las destacadas:

1. Exception
1. StandarError
1. RunTimeError

Tener en cuenta que se pueden agregar varios errores de excepcion , pero hay que ir desde las subclases hacia la padre para que no alla conflictos, y tampoco colocar Exception como basica, ya que saltaria por cualquier error de sintaxis.
