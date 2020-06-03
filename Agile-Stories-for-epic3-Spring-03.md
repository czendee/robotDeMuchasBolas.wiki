[<-Regresar](https://github.com/czendee/robotDeMuchasBolas/wiki)
## Spring 03

   Created on June 2020.
### Stories


   calle - granja


                  basurero movil 
                             to take the basura from the farm to the callejero basureo en la calle

                  Movil con  capacidad de carga y grua  para de la Granja al Basurero de la Calle -  (Basurero)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga
                                                                                      un modulo de grua
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores


                to move  itself from its nest             to the Basura area           
                to move  itself from the Basura Area      to the nest
                to move  itself from the Basura area      to outside to the street [Callejero Basurero]
                to move  itself from outside to the street [Callejero Basurero] to the Basura Area 
                to move  itself from its nest             to the Mantto Area
                to move  itself from the the Mantto Area  to the nest


                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion

Llevar CestoBasura Lleno de BasuraArea al CallejeroBasurero Area fuera de la Granja

                                   102
                                           Paso 1- recibe la posicion Destino de donde cargara CestoBasura Lleno
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CestoBasura Lleno
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del  CestoBasura Lleno de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del CestoBasura Lleno hasta que el CestoBasura Lleno queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CestoBasura Lleno  quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el CestoBasura Lleno
                                    105
                                           Paso 1- recibe la posicion Destino de donde Descargara el CestoBasura Lleno 
                                           Paso 2- reporta que se movera a la posicion Destino donde Descargara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Descargara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Descargara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Descargara
                                           Paso 4- reporta estar en la posicion Destino donde Descargara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Descargar el CestoBasura Lleno
                                           Paso 2 – ejecuta las instrucciones para Descargar
                                           Paso 3 – reporta que el CestoBasura fue dejado/Descargado


                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro CestoBasura Lleno]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Estacion A-recolectar CestoBasura Lleno
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


                  
                  Movil con  capacidad de carga y grua  para moverse en el interior granja -  (Recibidor)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga
                                                                                      un modulo de grua
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                             to unload [things] from the truck/
                to load   [things] into diablo movil

                to move  itself from its nest                    to the fence/cargo area           
                to move  itself from its  the fence/cargo area   to the nest
                to move  itself from its nest             to the Mantto Area
                to move  itself from the the Mantto Area  to the nest

                to move  itself from its  the fence/cargo area   to the Storage Area
                to move  itself from its  the  Storage Area to the fence/cargo area 
                to move  itself from its  the  Storage Area to the nest 
                to move  itself from its  the  Storage Area to the Mantto Area

                             to load   [things] from the Storage Area

                to unload   [things] into the Storage Area

                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion

Llevar CuboCarga Lleno de Area Carga/Fence al Area de Storage/Almacenamiento de la Granja

                                   102
                                           Paso 1- recibe la posicion Destino [Fence/Area Carga]  de donde cargara un CuboCarga Lleno
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CuboCarga Lleno
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del  CuboCarga Lleno de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del CuboCarga Lleno hasta que el CuboCarga Lleno queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CuboCarga Lleno quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el CuboCarga Lleno
                                    105
                                           Paso 1- recibe la posicion Destino [Area de Storage/Almacenamiento] de donde Descargara el CuboCarga Lleno
                                           Paso 2- reporta que se movera a la posicion Destino donde Descargara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Descargara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Descargara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Descargara
                                           Paso 4- reporta estar en la posicion Destino donde Descargara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Descargar  el CuboCarga Lleno
                                           Paso 2 – ejecuta las instrucciones para Descargar
                                           Paso 3 – reporta que el CuboCarga Lleno  fue dejado/Descargado


                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion Origen|Area de Carga para recolectar otro CuboCarga Lleno]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Estacion Origen/Fence/Area Carga  para recolectar CuboCarga Lleno
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107
