[<-Regresar](https://github.com/czendee/robotDeMuchasBolas/wiki)
## Spring 05

   Created on June 2020.
### Stories



                  Mantto Area(s)                             

I.	Build new [Bots]

II.	Add new [Bots]

III.	Retire [Bots]

IV.	Mantto
                                           Preventive mantto for  [Bots]
                                           
V.	Repair [Bots]


                   Detailed description of each AREA


I.Build new [Bots]
      i.Generate Area
       3d Printer
       3d Printer Arm

       ArmOperator  for 3d Printer
                               Put the 3d Pieces generated into a Tubo 
       
      ii.Storage Area/Almacen 
            Ve todos los componentes y pasos descritos para  [BBB]

      iii. Area de Ensamble/Assambly
                                Ensamblado  tipo Circulo: La pieza se arma en el centro de un circulo.
                                                          Los ArmRobots estan a su alrededor en un circulo
                                                          Una vez armado ,es sacado del centro del ciruclo por un ArmRobot que entra para:
                                                                                      Opcion a:Cargarlo fuera del circulo
                                                                                      Opcion b: Activar lo ensamblado, para que de forma autonoma salga del circulo.

                                Ensamble tipo ARAC:TelarañaBot para sujetar en el aire lo que se ensamblara
                                               El mdulo que sujeta lo que se armara empieza en un punto de la habitacion , colgado en el aire, y el TelarañaBot lo mueve de una posicion en la habiatacion a otra
                               
                                ArmOperators en sus posicion para realizar su tarea(s) 
                                ArmOperators Moviles que asisten a los ArmOperators que ensamblan
                                           Traer Tubo(s) con piezas
                                           Traer Tubo(s) Vacios  para las partes ensambladas
                                           Traer Tubo(s) Vacios  con desechos/basura
                                           Traer Tubo(s) Vacios  con los que limpian
                                           Medir si los ArmOperators estan funcionando bien
                                           Emergency – shutdown un ArmOperators 
                                           Emergency – arrojar espuma para sofocar fuego 
                               Ensamble tipo RYU: al armar un movil. Se inicia con una plataforma movil seguidora de linea 
                                                                        Esta plataforma movil armadora se mueve de una posicion a otra rodando

                                ArmOperators en sus posicion para realizar su tarea(s) 
                                ArmOperators Moviles que asisten a los ArmOperators que ensamblan
                                           Traer Tubo(s) con piezas
                                           Traer Tubo(s) Vacios  para las partes ensambladas
                                           Traer Tubo(s) Vacios  con desechos/basura
                                           Traer Tubo(s) Vacios  con los que limpian
                                           Medir si los ArmOperators estan funcionando bien
                                           Emergency – shutdown un ArmOperators 
                                           Emergency – arrojar espuma para sofocar fuego
                                ArmOperators Moviles que supervisan si la plataforma movil avanza bien, antes de mandar otra.
                                           Hacen el recorrido para ver que la linea este libre, y que los ArmOperators esten en su posicion Inicial de Espera.
                                           En caso de que no este libre la linea.
                                                          Notificar Operador Humano
                                                          Plataforma movil remolcarla
                                                          Remover obstruccion
                                                          Una vez se ha removido el obstaculo, ejecutar su rutina de supervision de la linea una vez mas
                                           En caso de que un ArmBot no este en su posicion Inicial de Espera.
                                                          Notificar Operador Humano
                                                          Solicitar se ejecute la rutina de Reinicio.
                                                          Una vez reiniciado , ejecutar su rutina de supervision de la linea una vez mas
                                                                        Si aun hay problemas,
entonces solicitar que se ejecute la rutina para que el ArmOperator vaya al Area de Mantenimiento
                                                                                       Una vez que el ArmOperator haya salido del Area de Ensamble
                                                                                                     Solictiar que otro ArmOperator entre a hacerse cargo de esa posicion y sus tareas.

iv.Area de Quality Control/Contriol de Calidad para evaluar el Armado/Assembly
              Bot se mueve a una posicion de inspeccion inicial,siguiendo una linea
              Posicion Inicial activa un seguro para que Bot se detenga
              Bot se detiene con un seguro en la posicion inicial.

CheckBot reicibe notificacion para ir de una Posicion de Espera Check al area de inspeccion inicial
CheckBot comienza a moverse de su Posicion de Espera Check al area de inspeccion inicial
CheckBot notifica que esta moviendose de su Posicion de Espera Check al area de inspeccion inicial
CheckBot notifica que esta llegando al area de inspeccion inicial
CheckBot se detiene en la Area de inspeccion inicial
CheckBot notifica esta en el Area de inspeccion inicial
CheckBot notifica esta listo para comenzar el Check Inicial en el Area de inspeccion inicial

CheckBot verifica que el Bot Recien Armado esta en el Area de inspeccion inicial
CheckBot notifica que el Bot Recien Armado esta en el Area de inspeccion inicial
CheckBot verifica medidas exteriors del Bot Recien Armado esta en el Area de inspeccion inicial
CheckBot notifica medidas exteriors del Bot Recien Armado esta en el Area de inspeccion inicial
CheckBot notifica comenzara a verificar los sensors del Bot Recien Armado esta en el Area de inspeccion inicial
CheckBot verifica fisicamente el sensors tipo YYY con el numero N del  Bot Recien Armado esta en el Area de inspeccion inicial
CheckBot verifica el funcionamiento del sensor tipo YYY con el numero N del  Bot Recien Armado esta en el Area de inspeccion inicial
  CheckBot Solicita el estatus/valor que el Bot Recien armado reporta como estado Inciial del sensor  tipo YYYY numero N
              CheckBot aplica estimulo tipo RRR01 al  sensors tipo YYY con el numero N del  Bot Recien Armado  para simular un Evento
  CheckBot Solicita el estatus/valor que el Bot Recien armado reporta  del sensor  tipo YYYY numero N despues del anterior estimulo RRR01
              CheckBot aplica estimulo tipo RRR02 al  sensors tipo YYY con el numero N del  Bot Recien Armado  para simular un Evento
  CheckBot Solicita el estatus/valor que el Bot Recien armado reporta  del sensor  tipo YYYY numero N despues del anterior estimulo RRR02
       …
              CheckBot aplica estimulo tipo RRR0M  al  sensors tipo YYY con el numero N del  Bot Recien Armado  para simular un Evento
  CheckBot Solicita el estatus/valor que el Bot Recien armado reporta  del sensor  tipo YYYY numero N despues del anterior estimulo RRR0M
CheckBot  notifica que  el Bot Recien armado esta operando en la secuencia logica para el sensor  tipo YYYY numero N
                                           CheckBot continua con los demas sensores
CheckBot notifica que  el Bot Recien armado esta operando en cada uno de sus sensores
CheckBot reicibe confirmacion para  salir del Area de inspeccion inicial  y regresar a  Posicion de Espera Check 
CheckBot comienza a moverse de Area de inspeccion inicial a la  Posicion de Espera Check
CheckBot notifica que esta moviendose de Area de inspeccion inicial a la  Posicion de Espera Check
CheckBot notifica que esta llegando a la Posicion de Espera Check
CheckBot se detiene en la Posicion de Espera Check
CheckBot notifica esta en Posicion de Espera Check

              Posicion Inicial desactivaa un seguro para que Bot pueda moverse
              Bot comienza a moverse, siguiendo una linea para ir al Area de Inicializacion de Nuevo Bot

                                                          
v.Area de Inicializaciion de un nuevo BOT
              Bot recien armado llega al area de inspeccion

              Bot se mueve a una posicion de Area de Inicializaciion,siguiendo una linea
              Posicion Inicial active un seguro para que Bot se detenga
              Bot se detiene con un seguro en la posicion de Area de Inicializaciion.

SetupBot reicibe notificacion para ir de una Posicion de Espera Check al Area de Inicializaciion
SetupBot comienza a moverse de su Posicion de Espera Check al area de Area de Inicializaciion
SetupBot notifica que esta moviendose de su Posicion de Espera Check al area de Area de Inicializaciion
SetupBot notifica que esta llegando al Area de Inicializaciion
SetupBot se detiene en la Area de Inicializaciion
SetupBot notifica esta en el Area de Inicializaciion
SetupBot notifica esta listo para comenzar el Check Inicial en el Area de Inicializaciion

SetupBot verifica que el Bot Recien Armado esta en el Area de Inicializaciion
SetupBot notifica que el Bot Recien Armado esta en el Area de Inicializaciion
SetupBot comienza Inicializacion

SetupBot notifica que  el Bot Recien armado esta Configurado e Inicializado  correctamente
SetupBot reicibe confirmacion para  salir del  Area de Inicializaciion  y regresar a  Posicion de Espera Check 
SetupBot comienza a moverse de Area de Inicializaciion a la  Posicion de Espera Check
SetupBot notifica que esta moviendose de Area de Inicializaciion a la  Posicion de Espera Check
SetupBot notifica que esta llegando a la Posicion de Espera Check
SetupBot se detiene en la Posicion de Espera Check
SetupBot notifica esta en Posicion de Espera Check

              Posicion del Area de Inicializacion desactivaa un seguro para que Bot pueda moverse
              Bot comienza a moverse, siguiendo una linea para ir al Area de Entrenamiento de Nuevo Bot


vi.Area de Entrenamiento de un nuevo BOT

              Bot recien armado llega al Area de Entrenamiento

              Bot se mueve a una posicion de Area de Entrenamiento,siguiendo una linea
              Posicion Inicial active un seguro para que Bot se detenga
              Bot se detiene con un seguro en la posicion de Area de Entrenamiento.

EntrenadorBot reicibe notificacion para ir de una Posicion de Espera Check al Area de Entrenamiento
EntrenadorBot comienza a moverse de su Posicion de Espera Check al area de Area de Entrenamiento
EntrenadorBot notifica que esta moviendose de su Posicion de Espera Check al area de Area de Entrenamiento
EntrenadorBot notifica que esta llegando al Area de Entrenamiento
EntrenadorBot se detiene en la Area de Entrenamiento
EntrenadorBot notifica esta en el Area de Entrenamiento
EntrenadorBot notifica esta listo para comenzar el Check Inicial en el Area de Entrenamiento

EntrenadorBot verifica que el Bot Recien Armado esta en el Area de Entrenamiento
EntrenadorBot notifica que el Bot Recien Armado esta en el Area de Entrenamiento
EntrenadorBot comienza Entrenamiento
              Funciones de:
Notificar informacion
Recibir informacion
Moverse
Notiifcar localizacion leyendo indicadores de posicionamiento
Saber cuando se aproxima a una Area
Saber cuando ha llegado a una Area
Saber cuando esta listo un Tubo
Saber cuando un Tubo esta Vacio
Saber cuando un Tubo esta Lleno
Saber cuando utilizer el Arm(if any)
  Teclear codigos
  Cargar Tubo
  Descargar Tubo
etc


EntrenadorBot notifica que  el Bot Recien armado ha compeltado su Entrenamiento Basico
EntrenadorBot reicibe confirmacion para  salir del  Area de Entrenamiento y regresar a  Posicion de Espera Check 
EntrenadorBot comienza a moverse de Area de Entrenamiento a la  Posicion de Espera Check
EntrenadorBot notifica que esta moviendose de Area de Entrenamiento la  Posicion de Espera Check
EntrenadorBot notifica que esta llegando a la Posicion de Espera Check
EntrenadorBot se detiene en la Posicion de Espera Check
EntrenadorBot notifica esta en Posicion de Espera Check

              Posicion del Area de Entrenamiento  desactivaa un seguro para que Bot pueda moverse
NuevoBot  notifica que  esta compeltado su Entrenamiento Basico
NuevoBot  reicibe confirmacion para  salir del  Area de Entrenamiento e ir al Area de AddNewBot
NuevoBot comienza a moverse de Area de Entrenamiento a la  Area de AddNewBot
NuevoBot notifica que esta moviendose de Area de Entrenamiento la  Area de AddNewBot


II.Add new [Bots]
NuevoBot notifica que esta moviendose de Area de Entrenamiento la  Area de AddNewBot
NuevoBot notifica que esta llegando a la Area de AddNewBot
NuevoBot se detiene en la Area de AddNewBot
NuevoBot notifica esta en la Area de AddNewBot

AgregadorBot reicibe notificacion para ir de una Posicion de Espera Check al Area de AddNewBot
AgregadorBot comienza a moverse de su Posicion de Espera Check al area de Area de AddNewBot
AgregadorBot notifica que esta moviendose de su Posicion de Espera Check al Area de AddNewBot
AgregadorBot notifica que esta llegando al Area de AddNewBot
AgregadorBot se detiene en la Area de AddNewBot
AgregadorBot notifica esta en el Area de AddNewBot
AgregadorBot notifica esta listo para comenzar el proceso de Agregar (un Nuevo Bot en la Granja)  en el Area de AddNewBot

AgregadorBot verifica que el NewBot  esta en el Area de AddNewBot
AgregadorBot notifica que el NewBot  esta en el Area de AddNewBot
AgregadorBot comienza Proceso de Agregar un NewBot
              Role que tendra este NewBot:
PaintBot
ArmBot
BasureroBot
…

AgregadorBot notifica que  el NewBot  ha sido asignado a un Rol
AgregadorBot reicibe confirmacion para  salir del  Area de AddNewBot  y regresar a  Posicion de Espera Check 
AgregadorBot comienza a moverse de Area de AddNewBot  a la  Posicion de Espera Check
AgregadorBot notifica que esta moviendose de Area de AddNewBot la  Posicion de Espera Check
AgregadorBot notifica que esta llegando a la Posicion de Espera Check
AgregadorBot se detiene en la Posicion de Espera Check
AgregadorBot notifica esta en Posicion de Espera Check

NewBotConRol notifica que  esta compeltado la Asignacion de un Rol
NewBotConRol reicibe confirmacion para  salir del  Area de AddNewBot  e ir al Area del Nest de su Rol
NewBotConRol comienza a moverse de Area de AddNewBot al Area del Nest de su Rol
NuevoBotConRol notifica que esta moviendose del Area de AddNewBot rumbo  al Area del Nest de su Rol


III.Retire [Bots]
                                                                …
IV.Mantto
                                                         Preventive mantto for  [Bots]
                                                                …
V.Repair [Bots]
                                                               …



      ArmOperator Movil  from Generate Area to Storage Area
                               Move Tubo Lleno con 3d piece(s) 
      ArmOperator Movil to move 3d pieces from Storage Area to Generate Area 
                               Move Tubo Vacio para 3d piece(s)
                               Move Tubo Lleno con Material para Generar piece(s)/rollos d PLA/Other material
      ArmOperator Movil to move 3d pieces from Storage Area to Area de Ensamble
                               Move Tubo Vacio para Bots ensamblados
                               Move Tubo Lleno con  partes para ensamablar Bots ( 3d pieces/componentes/tornillos/ )

      ArmOperator Movil to move 3d pieces from Area de Ensamble to Storage Area 
                               Move Tubo Lleno con Bots ensamblados
                               Move Tubo Vacio donde se llevo  partes para ensamblar Bots


