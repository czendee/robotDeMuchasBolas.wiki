[<-Regresar](https://github.com/czendee/robotDeMuchasBolas/wiki)
## Spring 01

   Created on June 2020.
### Stories

mobile app - locally

                  callejero basurero 
                  Fijo con  capacidad de almacenamiento y grua   - Calle -  (Callejero –Basurero Sepador Recuperador)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de Recepcion de Desechos: 
                                                                                                                    
                                                                                      un modulo de visualizador: paraa ser utilizado por un humano que separe los desechos.
                                                                                      un modulo de grua : separador de desechos
                                                                                                     el humano lo colocara en la seccion de Almacenamiento de Desechos que corresponda
                                                                                      un modulo de Almacenamiento de Desechos: 
secciones de desechos
  Molino de plasticos/Molino de desechos organicos/Molino de papel/carton
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                 abrirse cuando se acerca la grua Basurera
                 cerrarse cuando se aleja la grua Basurera


                  pintador callejero - movil 
                  Movil con  capacidad de carga y grua   para usarse en los alrededores  de la Granja - Calle -  (Pintor Exterior)
                                                          se compone de un modulo de movilidad
                                                                                      un modulo de carga: pintura
                                                                                      un modulo de grua : aplicador de pintura
                                                                                      un modulo de comunicacion
                                                                                      un modulo de awareness de sus alrededores

                  pintar periodicament la señalizacion de las banquetas y mobiliario calle                 
                  pintar periodicament los 15 cm de alto en las banquetas

                             Como va a funcionar?
                                   101
                                           Paso 1- se enciende estando en su Nest
                                           Paso 2- reporta su posicion

Llevar TuboConPintura Llenos para pintar  fuera de la Granja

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
