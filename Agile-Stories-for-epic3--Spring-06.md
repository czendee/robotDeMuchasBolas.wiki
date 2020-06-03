[<-Regresar](https://github.com/czendee/robotDeMuchasBolas/wiki)
## Spring 06

   Created on June 2020.
### Stories


                     Storage Area   
                             [BBB]
Lugar(es)  para almacenar  [  Cubo(s) Movil(es)  ] 
              Se estacionan en el lugar  asignado donde duermen [temporalmente y en tiempo real esos lugares son reasignados]
              Se mueven de la Area de Intercambio del Storage Area a su Lugar Asignado donde Duermen
              Se mueven de su Lugar Asignado donde duermen a la Area de Intercambio

              Se mueven de su Lugar Asignado donde duermen a la Area de espera de Mantto
              Se mueven del Area de espera de Mantto a su Lugar Asignado donde duermen

                            El Storage Area se component de:
                                           Estacionamiento de Cubos moviles
                                                          Definidos los lugares donde duermen los Cubos
                                                          Pasillos de translado
                                                          Elevador entre niveles del estacionamiento

                                                        Un [Cargante] lleva un carga al Lugar Designado

                                                                                                     El modulo de movilidad del [Cubo Almacenista]  continua en trayecto para moverse de la posicion Destino al Lugar Asignado donde Dormira
                                                                                                     El modulo de comunicacion del [Cubo Almacenista] continua reportando recepcion de los datos de localizacion del Lugar Asignado donde Dormira
                                                                                                     …
                                                                                                     El modulo de movilidad del [Cubo Almacenista]  continua en trayecto para moverse de la posicion Destino al Lugar Asignado donde Dormira
                                                                                                     El modulo de comunicacion del [Cubo Almacenista] continua reportando recepcion de los datos de localizacion del Lugar Asignado donde Dormira
                                                                                                     El modulo de movilidad del [Cubo Almacenista]  termina el trayecto al llegar al Lugar Asignado donde Dormira
                                                                                                     El modulo de comunicacion del [Cubo Almacenista] reporta que ha llegado al Lugar Asignado donde Dormira

                                           Area de Intercambio
                                                          Area donde los  [Cargante(s)] hace unload 
                                                                        Esta dividido por varios Slots de Intercambio
                                                                        Cada Slot de Intercambio es asi:
                                                                                      Posicion  Origen
                                                                                      Posicion Destino
                                                                       En esta Area de Intercambio funcionan los siguietnes robots:
                                                                                      [Cubo Almacenista]
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga/storage
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                                                                        Los pasos para un Intercambio son:
                                                                                                     El modulo de movilidad del [Cargante] notifica aproximacion a la Posicion Origen
                                                                                                     El modulo de movilidad del [Cargante] se detiene en un Lugar Descarga Designado como Origen
                                                                                                     El modulo de comunciacion del [Cargante] confirma esta en posicion Origen
                                                                                                     El modulo de movilidad del [Cubo Almacenista] se detiene en un Lugar de Descarga Designado como destino
                                                                                                     El modulo de comunciacion del [Cubo Almacenista] confirma esta en posicion Destino
                                                                                                     El modulo de comunciacion del [Cargante] confirma inicio de Descarga desde la posicion de Origen a la posicion Destino

                                                                                                     La grua del [Cargante] toma el [Thing] de su Modulo de Carga
                                                                                                     El modulo de comunciacion del [Cargante] confirma  el [Thing] esta en la Modulo de Grua
                                                                                                     El modulo de comunciacion del [Cargante] confirma  el [Thing] esta en trayecto de Origen a Destino
                                                                                                     La grua del [Cargante] mueve el [Thing] al Modulo de Carga de [Cubo Almacenista]
                                                                                                     El modulo de comunciacion del [Cargante] confirma  el [Thing] esta en el Destino
                                                                                                     La grua del [Cargante] regresa vacia a su posicion de Origen
                                                                                                     El modulo de comunciacion del [Cubo Almacenista] confirma  el [Thing] esta en el Destino
                                                                                                     El modulo de comunciacion del [Cubo Almacenista] confirma esta listo para moverse de la posicion Destino
                                                                                                     El modulo de comunciacion del [Cubo Almacenista] confirma recepcion de los datos de localizacion del Lugar Asignado donde Dormira

                                                                                                     El modulo de comunciacion del [Cubo Almacenista] confirma comienza trayecto para moverse de la posicion Destino al Lugar Asignado donde Dormira
                                                                                                     El modulo de movilidad del [Cubo Almacenista]  comienza trayecto para moverse de la posicion Destino al Lugar Asignado donde Dormira

                                                                                                     El modulo de comunciacion del [Cargante] confirma esta listo para moverse de la posicion Origen
                                                                                                     El modulo de comunciacion del [Cargante] confirma comienza trayecto para moverse de la posicion Origen y  salir del Storage 
Area
                                                                                                   El modulo de movilidad del [Cargante]  comienza trayecto para moverse de la posicion Origen  y  salir del Storage Area

