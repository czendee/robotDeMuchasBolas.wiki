[<-Regresar](https://github.com/czendee/robotDeMuchasBolas/wiki)
## Spring 04

   Created on June 2020.
### Stories


       Granja
                  Movil con  capacidad de carga y grua  para moverse en el interior granja -  (Cargante)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga
                                                                                      un modulo de grua
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores


                to move  itself from its nest             to the Mantto Area
                to move  itself from the the Mantto Area  to the nest

                to move  itself from its nest             to the Storage Area
                to move  itself from the the Storage Area to the nest

                to move  itself from the Storage Area to the Work Area(s) in the Granja

                to move  itself from the Work Area(s) in the Granja to the Storage Area
                to move  itself from the Work Area(s) in the Granja to the Basurero Area
                to move  itself from the Work Area(s) in the Granja to the nest
                to move  itself from the Work Area(s) in the Granja to the Mantto

                             to load     [things] from the Storage Area
                to unload   [things] into the Storage Area

                             to load     [things] from the Work Area(s)
                to unload   [things] into the  Work Area(s)

                to unload   [things] into the Basurero Area


                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion


Llevar CuboCarga Leno de Area Storage a una de las Work Area(S) de la Granja

                                   102   
                                           Paso 1- recibe la posicion Destino [Area Starage/Almacenamiento]  de donde cargara un CuboCarga Lleno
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
                                           Paso 1- recibe la posicion Destino [Area Trabajo/Work Area] de donde Descargara el CuboCarga Lleno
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

                                  Si Destino  es Area Storage/Almacenamiento  para recolectar CuboCarga Lleno
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


Llevar CuboCarga Vacio de Area Storage a una de las Work Area(S) de la Granja

                                   102   
                                           Paso 1- recibe la posicion Destino [Area Starage/Almacenamiento]  de donde cargara un CuboCarga Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CuboCarga Vacio
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del  CuboCarga Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del CuboCarga Vacio hasta que el CuboCarga Vacio queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CuboCarga Vacio quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el CuboCarga Vacio
                                    105
                                           Paso 1- recibe la posicion Destino [Area Trabajo/Work Area] de donde Descargara el CuboCarga Vacio
                                           Paso 2- reporta que se movera a la posicion Destino donde Descargara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Descargara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Descargara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Descargara
                                           Paso 4- reporta estar en la posicion Destino donde Descargara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Descargar  el CuboCarga Vacio
                                           Paso 2 – ejecuta las instrucciones para Descargar
                                           Paso 3 – reporta que el CuboCarga Vacio  fue dejado/Descargado


                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion Origen|Area de Carga para recolectar otro CuboCarga Vacio]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Area Storage/Almacenamiento  para recolectar otro CuboCarga Vacio
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


Llevar CuboCarga Vacio  de una de las Work Area(S) de la Granja al  Area Storage

                                   102   
                                           Paso 1- recibe la posicion Destino [Work Area granja]  de donde cargara un CuboCarga Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CuboCarga Vacio
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del  CuboCarga Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del CuboCarga Vacio hasta que el CuboCarga Vacio queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CuboCarga Vacio quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el CuboCarga Vacio
                                    105
                                           Paso 1- recibe la posicion Destino [Area Storage/Almacenamiento] de donde Descargara el CuboCarga Vacio
                                           Paso 2- reporta que se movera a la posicion Destino donde Descargara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Descargara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Descargara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Descargara
                                           Paso 4- reporta estar en la posicion Destino donde Descargara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Descargar  el CuboCarga Vacio
                                           Paso 2 – ejecuta las instrucciones para Descargar
                                           Paso 3 – reporta que el CuboCarga Vacio  fue dejado/Descargado


                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion Origen|Area de Carga para recolectar otro CuboCarga Vacio]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Work Area granja para recolectar otro CuboCarga Vacio
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107



Llevar CuboCarga Lleno  de una de las Work Area(S) de la Granja al  Area Storage

                                   102   
                                           Paso 1- recibe la posicion Destino [Work Area granja]  de donde cargara un CuboCarga Lleno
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
                                           Paso 1- recibe la posicion Destino [Area Storage/Almacenamiento] de donde Descargara el CuboCarga Lleno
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

                                   Si Destino es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Work Area granja para recolectar otro CuboCarga Lleno
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


Llevar CuboCarga Lleno  de una de las Work Area(S) de la Granja al  Basurero Area 

                                   102   
                                           Paso 1- recibe la posicion Destino [Work Area granja]  de donde cargara un CuboCarga Lleno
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
                                           Paso 1- recibe la posicion Destino [Basurero Storage] de donde Descargara el CuboCarga Lleno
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


                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion Origen|Work Area para recolectar otro CuboCarga Lleno]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Work Area granja para recolectar otro CuboCarga Lleno
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


Llevar CuboCarga Vacio  del Basurero Area  hacia una de las Work Area(S) de la Granja 

                                   102   
                                           Paso 1- recibe la posicion Destino [Basurero Area  ]  de donde cargara un CuboCarga Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CuboCarga Vacio
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del  CuboCarga Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del CuboCarga Vacio hasta que el CuboCarga Vacio queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CuboCarga Vacio quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el CuboCarga Vacio
                                    105
                                           Paso 1- recibe la posicion Destino [Work Area] de donde Descargara el CuboCarga Vacio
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


                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion Origen|Basurero Area para recolectar otro CuboCarga Lleno]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino  es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Basurero Area para recolectar otro CuboCarga Vacio
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


                  limpiador interior granja - movil 
                  Movil con  capacidad de carga y grua   para usarse en el Interior de la Granja -  (Barrendero Interior)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga: basura recolectada
                                                                                      un modulo de grua : limpiador arm
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                  mantener limpios los carriles de transito entre areas:
                                                          Fence/Cargo area
                                                          Storage Area   
                                                          Basurero Area
                                                          Work Area(s)
                                                          Nest(s)
                                                          Mantto Area(s)

                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion

Llevar CestoBasura Vacio para limpiar  los carriles de transito dentro de la Granja

                                   102
                                           Paso 1- recibe la posicion Destino de donde cargara CestoBasura Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CestoBasura Vacio
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del  CestoBasura Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del CestoBasura Vacio hasta que el CestoBasura Vacio queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CestoBasura Vacio  quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el CestoBasura Vacio
                                    105
                                           Paso 1- recibe la posicion Destino de donde Limpiara
                                                                        Carriles que van a la Fence/Cargo area
                                                          Carriles que van a la Storage Area   
                                                          Carriles que van a la Basurero Area
                                                          Carriles que van a la Work Area(s)
                                                          Carriles que van a la Nest(s)
                                                          Carriles que van a la Mantto Area(s)
                                           Paso 2- reporta que se movera a la posicion Destino donde Limpiara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Limpiara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Limpiara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Limpiara
                                           Paso 4- reporta estar en la posicion Destino donde Limpiara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Limpiar y collector basura en CestoBasura Vacio
                                           Paso 2 – ejecuta las instrucciones para Limpiar
                                           Paso 3 – reporta que el CestoBasura esta Lleno
                                                                                                    
                                           Paso 1- recibe la posicion Destino de donde dejara el CestoBasura Lleno
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  CestoBasura Llenos
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el CestoBasura Lleno de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar ell CestoBasura Lleno.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CestoBasura Lleno quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el CestoBasura Lleno

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro CestoBasura Vacio]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                           Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino


                                           Paso 3 – reporta que termino de Limpiar y el CestoBasura  aun no esta Lleno
                                           Paso 1- recibe la posicion Destino de donde dejara el CestoBasura semi Lleno
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  CestoBasura semi Lleno
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el CestoBasura semi Lleno de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar ell CestoBasura semi Lleno.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CestoBasura semi  Lleno quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el CestoBasura semi Lleno

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro CestoBasura Vacio]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Estacion A-recolectar CestoBasura Vacio
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


                  limpiar periodicamente el espacios interiore de: 
                  Movil con  capacidad de carga y grua   para usarse en el Interior de la Granja -  (Barrendero Interior)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga: basura recolectada
                                                                                      un modulo de grua : limpiador arm
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores


                                Fence/Cargo area
                                                          Storage Area   
                                                         Basurero Area
                                                          Work Area(s)
                                                          Nets(s)
                                                          Mantto Area(s)

                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion

Llevar CestoBasura Vacio para limpiar  las areas dentro de la Granja

                                   102
                                           Paso 1- recibe la posicion Destino de donde cargara CestoBasura Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CestoBasura Vacio
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del  CestoBasura Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del CestoBasura Vacio hasta que el CestoBasura Vacio queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CestoBasura Vacio  quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el CestoBasura Vacio
                                    105
                                           Paso 1- recibe la posicion Destino de donde Limpiara
                                                                        Fence/Cargo area
                                                          Storage Area   
                                                          Basurero Area
                                                          Work Area(s)
                                                          Nest(s)
                                                          Mantto Area(s)
                                           Paso 2- reporta que se movera a la posicion Destino donde Limpiara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Limpiara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Limpiara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Limpiara
                                           Paso 4- reporta estar en la posicion Destino donde Limpiara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Limpiar y collector basura en CestoBasura Vacio
                                           Paso 2 – ejecuta las instrucciones para Limpiar
                                           Paso 3 – reporta que el CestoBasura esta Lleno
                                                                                                    
                                           Paso 1- recibe la posicion Destino de donde dejara el CestoBasura Lleno
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  CestoBasura Llenos
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el CestoBasura Lleno de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar ell CestoBasura Lleno.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CestoBasura Lleno quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el CestoBasura Lleno

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro CestoBasura Vacio]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                           Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino


                                           Paso 3 – reporta que termino de Limpiar y el CestoBasura  aun no esta Lleno
                                           Paso 1- recibe la posicion Destino de donde dejara el CestoBasura semi Lleno
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  CestoBasura semi Lleno
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el CestoBasura semi Lleno de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar ell CestoBasura semi Lleno.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el CestoBasura semi  Lleno quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el CestoBasura semi Lleno

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro CestoBasura Vacio]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino  es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Estacion A-recolectar CestoBasura Vacio
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107

                  limpiar periodicamente el area exterior del techo de:  
                  Movil con  capacidad de carga y grua   para usarse en el Interior de la Granja -  (Barrendero Interior)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga: basura recolectada
                                                                                      un modulo de grua : limpiador arm
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                                Fence/Cargo area
                                                          Storage Area   
                                                          Basurero Area
                                                          Work Area(s)
                                                          Nets(s)
                                                          Mantto Area(s)


                  pintador interior granja - movil 
                  Movil con  capacidad de carga y grua   para usarse en el Interior  de la Granja - Calle -  (Pintor )
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga: pintura
                                                                                      un modulo de grua : aplicador de pintura
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                  pintar periodicament la señalizacion de los carriles de transito                
                  pintar periodicament el suelo de los carriles de transito   
                  pintar periodicament los 50 cm de alto en las paredes de:
                                                          Storage Area   
                                                          Basurero Area
                                                          Work Area(s)
                                                          Net(s)
                                                          Mantto Area(s)
                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion

Llevar TuboConPintura Llenos para pintar  areas dento de la Granja

                                   102
                                           Paso 1- recibe la posicion Destino de donde cargara Pintura
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los tubos con la pintura
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del Tubo de Pintura de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del Tubo de Pinturase hasta que el Tubo queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el Tubo de Pintura quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el Tubo de Pintura
                                    105
                                           Paso 1- recibe la posicion Destino de donde Pintara 
                                                          Storage Area   
                                                          Basurero Area
                                                          Work Area(s)
                                                          Net(s)
                                                          Mantto Area(s)

                                           Paso 2- reporta que se movera a la posicion Destino donde Pintara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Pintara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Pintara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Pintara
                                           Paso 4- reporta estar en la posicion Destino donde Pintara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Pintar con la Pintura contenida en el Tubo de Pintura
                                           Paso 2 – ejecuta las instrucciones para Pintar
                                           Paso 3 – reporta que el Tubo de Pintura esta vacio
                                                                                                    
                                           Paso 1- recibe la posicion Destino de donde dejara el Tubo de Pintura Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  Tubos de Pintura vacios
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el Tubo de Pintura Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar ell Tubo de Pintura Vacio.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el Tubo de Pintura Vacio quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el Tubo de Pintura Vacio

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro Tubo de Pintura]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                           Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino


                                           Paso 3 – reporta que termino de Pintar y el Tubo de Pintura aun no esta vacio
                                           Paso 1- recibe la posicion Destino de donde dejara el Tubo de Pintura No Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  Tubos de Pintura No vacios
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el Tubo de Pintura No Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar ell Tubo de Pintura No Vacio.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el Tubo de Pintura No Vacio quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el Tubo de Pintura No Vacio

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro Tubo de Pintura]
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

                                  Si Destino  es Estacion A-recolectar Tubo Pintura
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107


                  impermeabilizador interior granja - movil 
                  Movil con  capacidad de carga y grua   para usarse en el Interior de la Granja -  (Techador)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga: basura recolectada
                                                                                      un modulo de grua : limpiador arm
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                  aplicar periodicament impermeabilizante el techo de:  
                                                          Storage Area   
                                                          Basurero Area
                                                          Work Area(s)
                                                          Net(s)
                                                          Mantto Area(s)
              

Llevar TuboConImpermeabilizante Llenos para Impermeabilizar  areas dento de la Granja

                                   102
                                           Paso 1- recibe la posicion Destino de donde cargara Impermeabilizante
                                           Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los TuboConImpermeabilizante Lleno
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion
                                    103
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino
                                    104
                                           Paso 1-se libera el mecanismo del TuboConImpermeabilizante Lleno de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo del TuboConImpermeabilizante Lleno hasta que el Tubo queda cargado.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el TuboConImpermeabilizante Lleno quede cargado en el Movil Bot
                                           Paso 5- reporta su posicion y que ya tiene el TuboConImpermeabilizante Lleno
                                    105
                                           Paso 1- recibe la posicion Destino de donde Impermeabilizara
                                                          Storage Area   
                                                          Basurero Area
                                                          Work Area(s)
                                                          Net(s)
                                                          Mantto Area(s)

                                           Paso 2- reporta que se movera a la posicion Destino donde Impermeabilizara
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino donde Impermeabilizara
                                           Paso 4- reporta su posicion
                                    106
                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino donde Impermeabilizara
                                           Paso 3- termina de moverse al llegar a la posicion Destino donde Impermeabilizara
                                           Paso 4- reporta estar en la posicion Destino donde Pintara
                                     107
                                           Paso 1- recibe las instrucciones que llevara acabo para Impermeabilizar con la Impermeabilizante contenida en el TuboConImpermeabilizante Lleno
                                           Paso 2 – ejecuta las instrucciones para Impermeabilizar
                                           Paso 3 – reporta que el TuboConImpermeabilizante esta vacio
                                                                                                    
                                           Paso 1- recibe la posicion Destino de donde dejara el TuboConImpermeabilizante Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  TuboConImpermeabilizante vacios
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el TuboConImpermeabilizante Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar el TuboConImpermeabilizante Vacio.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el TuboConImpermeabilizante Vacio quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el TuboConImpermeabilizante Vacio

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro TuboConImpermeabilizante]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                           Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino


                                           Paso 3 – reporta que termino de Impermeabilizar y el TuboConImpermeabilizante aun no esta vacio
                                           Paso 1- recibe la posicion Destino de donde dejara el TuboConImpermeabilizante No Vacio
                                           Paso 2- reporta que se movera a la pared (estante/estacion B ) donde estan colgados los  TuboConImpermeabilizante  No vacios
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                                           Paso 4- reporta su posicion

                                           Paso 1-se libera el mecanismo que recibira el TuboConImpermeabilizante No Vacio de la posicion Destino
                                           Paso 2-se mueve un centimetro para estar justo debajo de donde dejar ell TuboConImpermeabilizante No Vacio.
                                           Paso 3- reporta su posicion
                                           Paso 4-se levanta  el mecanismo para que el TuboConImpermeabilizante No Vacio quede cargado en el estante/Estacion B
                                           Paso 5- reporta su posicion y que ya dejo en esl estante/estacion B el TuboConImpermeabilizante No Vacio

                                           Paso 1 – recibe su siguietne posicion Destino [ Nest | Estacion A para recolectar otro TuboConImpermeabilizante]
                                           Paso 2- reporta que se movera a la posicion Destino 
                                           Paso 3 – comienza a moverse en su trayecto  a posicion Destino 
                                          Paso 4- reporta su posicion

                                           Paso 1- reporta su posicion
                                           Paso 2- reporta esta aproximandose a posicion Destino
                                           Paso 3- termina de moverse al llegar a la posicion Destino
                                           Paso 4- reporta estar en la posicion Destino

                                   Si Destino es Nest 
                                       108
Paso 1- reporta su posicion Destino.
Si es Nest- reporta que  se apagara
                                           Paso 2- se apaga estando en su Nest

                                  Si Destino  es Estacion A-recolectar TuboConImpermeabilizante Lleno
                                                  102
                                                  103
                                                  104
                                                  105
                                                  106
                                                  107

