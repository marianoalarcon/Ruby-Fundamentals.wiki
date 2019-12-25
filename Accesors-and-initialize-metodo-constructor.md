Getter y Setter
class Spaceship
  attr_accessor :destination #los dos puntos antes de destination indican que es un 
  attr_writer :nombres 

  
SIMBOLO, luego se vera de que se trata.
end

class SpaceShip
#constructor que permite inicializar objetos sin parametros al instanciarlo.
  def initialize(destino=nil,name=nil,nombres=nil)
    @name = name
    @destino = destino
    @nombres = nombres
  end

  def launch(destination)
    @destination = destination
    #go towards destination
  end

  def destination
    @destination
  end

  attr_accessor :destino , :name
 
end
