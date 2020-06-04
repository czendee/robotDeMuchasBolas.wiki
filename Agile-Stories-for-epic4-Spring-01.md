[<-Regresar](https://github.com/czendee/robotDeMuchasBolas/wiki)
## Spring 01

   Created on June 2020.
### Stories
       Granja
                  Movil con  capacidad de carga   para moverse en el interior granja -  (Cargante)


 Como va a funcionar?
       101
               Paso 1- se enciende estando en su Nest
  Como se encendera estando en el Nest?
                Sensor de luminosidad?
                Timer
                Una persona lo encendera:
                              Desconectar el BOT de la corriente electrica
                              Encender el BOT
              
  Como se cargara estando en el Nest
                Una persona lo conecta a la corriente electrica
  Logica:
                Rutina de Inicializacion de la Jornada
                              000 registra los datos de inicio de operaciones

                Paso  001 – revisa si esta conectado a  BT (Bluetooth)
                              Sino esta – conectarse a BT (Bluetooth) 
                          003 – recibe el Rol que sera hoy. 
                               Registra el rol que sera hoy
                               Registra en Log de actividades quien sera hoy y que esta en el Nest

                          002 -  revisa su ultimo estado de Log de Role- de quien fue ayer
                          000 – recibe las Rutinas que podra realizar hoy.
Cada Rutina esta compuesta de pasos que debe realizar el BOT
Registra las Rutinas y los pasos 

                              
               Paso 2- reporta su posicion
                ARD  001 – revisa si esta conectado a  BT (Bluetooth)
                              Sino esta – conectarse a BT (Bluetooth)
                ARD   002 – envia el Rol que sera hoy y la posicion al BT
                               La posicoon de que esta en el Nest, podria hacerse con lector de color, y que el area Nest tenga un color (C01) definido
                               Registra en Log de actividades quien sera hoy, que esta en Nest y que ya report su posicion.

                APP  Recibe los datos de la posicion, rol, hora y fecha
                APP  Asigna un estatus al BOT : listo en Nest
                APP  Registra los datos en la Cloud: BOT, rol, Fecha, Fecha-Hora, estatus



Llevar CuboCarga Leno de Area Storage a una de las Work Area(S) de la Granja

       102   
               Paso 1- recibe la posicion Destino [Area Starage/Almacenamiento]  de donde cargara un CuboCarga Lleno

                CLOUD proceso automatico que se ejecuta todo el tiempo
                              Revisa si hay BOTs con estatus de 
                 Estatus igual a Listo en Nest
                               Verifica las Tareas de la Granja Pendientes por ser asignadas
                  Revisa si el BOT puede realizar alguna de las Tareas Pendientes por Asignar.
                                Si puede realizar una Tarea
                   Genera un nuevo registro: BOT-Tarea-Fecha-Hora
                                 BOT se le asigna estatus de ASIGNADO pendiente por Moverse
                                 Tarea se le asigna estatus de RECIEN ASIGNADA
                APP Constatemente monitorea si hay una Tarea con estatus RECIEN ASIGNADA
                APP  Pide los  datos de la Cloud: BOT, rol, Fecha, Fecha-Hora, estatus, Posicion Destino, Datos  de la Tarea, Tipo de Rutina
                APP  Envia los datos al BT


                ARD  001 – revisa si hay datos en el BT
                              Revisa si esta conectado a  BT (Bluetooth)
                              Sino esta – conectarse a BT (Bluetooth)
                ARD   002 – Recibe desde el BT : el Destino donde debe desplazarse el BOT, fecha y hora
                               Registra en Log de actividades que recibio los datos.


               Paso 2- reporta que se movera a la pared (estante/estacion A ) donde estan colgados los CuboCarga Lleno
                ARD  001 – revisa si hay datos en el BT
                              Revisa si esta conectado a  BT (Bluetooth)
                              Sino esta – conectarse a BT (Bluetooth)
                ARD   002 – Envia al BT : BOT, fecha y hora, y que esta en MOVIMIENTO

                               Registra en Log de actividades que envio los datos.

                APP  Recibe los datos de la posicion, rol, hora y fecha
                APP  Asigna un estatus al BOT 
                APP  Registra los datos en la Cloud: BOT, rol, Fecha, Fecha-Hora, estatus
APP  Envia los  datos de la Cloud: BOT, rol, Fecha, Fecha-Hora, estatus, Posicion Destino, Datos  de la Tarea, Tipo de Rutina

               Paso 3 – comienza a moverse en su trayecto  a posicion Destino
                ARD   002 –ejecuta la Rutina rumbo al Destino
    
                ARD   000   cada 5 pasos de la rutina, o por timer, se envia donde esta
                ARD   000   cuenta marcas de un color cada 1 metro, o por el timer, y calculo de distancia
       Envia al BT : BOT, fecha y hora,posicion o unidades de desplazamiento que lleva, y que estatus Continua en MOVIMIENTO
                               Registra en Log de actividades que envio los datos.

                ARD   000   Se detiene hasta que se completan los Pasos, o se recibe commando de Pausa, o commando de Detener.

               Paso 4- reporta su posicion (cubierto en los pasos anteriores)

        103
               Paso 1- reporta su posicion
                ARD   002 –ejecuta la Rutina rumbo al Destino
    
                ARD   000   cada 5 pasos de la rutina, o por timer, se envia donde esta
                ARD   000   cuenta marcas de un color cada 1 metro, o por el timer, y calculo de distancia
       Envia al BT : BOT, fecha y hora,posicion o unidades de desplazamiento que lleva, y que estatus Continua en MOVIMIENTO
                               Registra en Log de actividades que envio los datos.

                ARD   000   Se detiene hasta que se completan los Pasos, o se recibe commando de Pausa, o commando de Detener.

               Paso 2- reporta esta aproximandose a posicion Destino

                ARD   002 –ejecuta la Rutina rumbo al Destino
    
                ARD   000   cada 5 pasos de la rutina, o por timer, se envia donde esta,
                ARD   000   cuenta marcas de un color cada 1 metro, o por el timer, y calculo de distancia, si faltan 5 unidades para llegar al Destino
       Envia al BT : BOT, fecha y hora,posicion o unidades de desplazamiento que lleva, y que estatus Continua en MOVIMIENTO
                               Registra en Log de actividades que envio los datos.

                ARD   000   Se detiene hasta que se completan los Pasos, o se recibe commando de Pausa, o commando de Detener.

               Paso 3- termina de moverse al llegar a la posicion Destino
                ARD   000   Se detiene hasta que se completan los Pasos, o se recibe commando de Pausa, o commando de Detener.

               Paso 4- reporta estar en la posicion Destino
                ARD   000   cuenta marcas de un color cada 1 metro, o por el timer, y calculo de distancia, si ya esta en  Destino de acuerdo al color del area y/o unidades desplazadas
       Envia al BT : BOT, fecha y hora,posicion o unidades, y que estatus DETENIDO,ESTA EN DESTINO
                               Registra en Log de actividades que envio los datos.
