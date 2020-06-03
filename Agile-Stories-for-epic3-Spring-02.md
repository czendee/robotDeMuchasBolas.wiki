[<-Regresar](https://github.com/czendee/robotDeMuchasBolas/wiki)
## Spring 01

   Created on June 2020.
### Stories



                  limpiador callejero - movil 
                  Movil con  capacidad de carga y grua   para usarse en los alrededores  de la Granja - Calle -  (Barrendero Exterior)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga: basura recolectada
                                                                                      un modulo de grua : limpiador arm
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                  limpiar periodicament la señalizacion de las banquetas y mobiliario calle                 
                  limpiar periodicament las banqueta
                  limpiar periodicament el area de Callejero Basurerolas banqueta
                  limpiar periodicament area de la calle near Fence/Cargo area 

                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion

Llevar CestoBasura Vacio para limpiar  fuera de la Granja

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

                                   Si Destino Nest 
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
