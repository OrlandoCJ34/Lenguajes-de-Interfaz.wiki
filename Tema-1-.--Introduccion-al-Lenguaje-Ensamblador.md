<h1>1.1 Importancia de la programación en lenguaje ensamblador
<h3>Lenguaje ensamblador
<p>
El lenguaje ensamblador es un lenguaje de bajo nivel utilizado para programar directamente en el lenguaje de máquina de un procesador por ejemplo no es lo mismo programar ensamblador en una computadora con un procesador Intel que en una con AMD o ARM

<img src="https://ca-times.brightspotcdn.com/dims4/default/0024be9/2147483647/strip/true/crop/3000x2000+0+0/resize/840x560!/quality/80/?url=https%3A%2F%2Fcalifornia-times-brightspot.s3.amazonaws.com%2Fa0%2F59%2F4a3d335342c8aefe33785370c922%2Fla-oe-duckworth-ungar-chatbot-chat-gpt-white.gif"
width="500"
height="400"
padding-top:1em>


Aunque el Lenguaje ensamblador no se usa muy a menudo por ser un lenguaje de bajo nivel se sigue usando para realizar optimizaciones a software de forma mas rapida y eficiente ya que podemos controlar las exepciones a nivel de hardware y por lo tanto podemos tener un poco mas de control sobre que y que no podemos optimizar 

<h2>Sistemas Embebidos
<p>
Es Usado en la programación de sistemas embebidos, donde los recursos son muy limitados y el tamaño del código es importante para optimizar lo que mas se pueda
<h2>Optimizaciones de Codigo
<p>
Programar en lenguaje ensamblador nos da la posibilidad del control mas especifico del hardware, por ende podemos hacer que una aplicacion o un software este completamente optimizado en la mayoria de los casos que si lo hicieramos con lenguajes como Java o C++ que son lenguajes de alto nivel

<h1>1.2 El procesador y sus registros internos

<img src="https://ecciarquitecturadehardwarecr.files.wordpress.com/2016/09/img2.png?w=756"
width="500"
height="300"
padding-top:1em>

<h3>Componentes Principales de una computadora

<li>Unidad Central de Procesamiento (CPU): Es el cerebro de la computadora básicamente realiza todo tipo de procesos</li>
<ol><h3>Componentes del CPU
<li> <b> ALU:</b> Completa las instrucciones aritméticas que llegan al procesador para completar el proceso.</li>
<li> <b>Unidad de Control:</b> Básicamente coordina todas las instrucciones para completar el procesamiento</li>
<li> <b>Registros:</b> Los registros básicamente son pilas que almacenan temporalmente las instrucciones que están siendo procesadas</li>
<li> <b>Buses de datos: </b> Son los canales de comunicación que permiten la transferencia de datos entre los componentes de la pc
</ol>
<li>Tarjeta Madre: Es donde se conectan todos los componentes de una computadora desde el procesador hasta la memoria ram,etc</li>
<li>Memoria RAM(Random Access Memory): Almacena los datos y programas que se están utilizando así como aquí es donde se precarga el sistema operativo.</li>
<li>Disco Duro: Almacenamiento principal de la computadora, también pueden ser ssd </li>
<li>Tarjeta de Video :En los procesadores sin gráficos se encarga de procesar todo lo grafico </li>
<li>Fuente de Poder: Es la que proporciona energía a los componentes de la pc.</li>
<li>Pantalla: Pc manda la señal de video a un dispositivo digital para visualizar lo que hacemos</li>
<li>Teclado y Mouse: Dispositivos necesarios de entrada para interactuar con la pc.</li>
<br>
<h1>Evolución de los transistores
<p>fue inventado en 1947 y rápidamente se convirtió en un componente clave en la electrónica, se descubrió que también podían ser usados para crear circuitos lógicos básicos.
Poco después los ingenieros electrónicos comenzaron a desarrollar compuertas lógicas basadas en transistores. Las compuertas lógicas son elementos básicos que pueden realizar operaciones lógicas. A medida que la tecnología avanzó, los flip-flops y las compuertas lógicas se integraron en chips más grandes y complejos, conocidos como microprocesadores

<h2> Microprocesadores
<p>Un microprocesador es un chip o un circuito donde se almacenan todos los transistores del CPU así como su arquitectura, las unidades de ejecución, los registros y la unidad de control, la alu,etc. La combinación de flip-flops, compuertas lógicas y transistores en un solo chip permitió a los ingenieros crear procesadores más pequeños, más rápidos y más eficientes. Actualmente los procesadores se crean en tamaños de 7nm para abajo 

<h2> Arquitecturas 
<p> La arquitectura es la forma en la que un procesador realiza sus ciclos de instrucciones para realizar un proceso
<p> Las Arquitecturas mas conocidas son:
<li>Arquitectura Von Neumann (1946)</li>
<li>Arquitectura Harvard (1950)</li>
<li>Arquitectura CISC (1960s-1970s)</li>
<li>Arquitectura RISC (1980s)</li>
<li>Arquitectura VLIW (1980s-1990s)</li>
<li>Arquitectura EPIC (1990s-2000s)</li>
<li>Arquitectura x86 (1978-presente)</li>

<h1>1.3 Memoria Principal RAM

<img src="https://ddtech.mx/assets/uploads/9fa5ac69b930682c498e48124f854089.jpg"
width="600"
height="400"
padding-top:1em>

<p> La ram es una forma de facilitarle el acceso a datos al procesador para hacerle la carga mas ligera, por ejemplo en la ram se carga el sistema operativo el cual esta en la unidad de almacenamiento o también cuando estamos jugando la ram ayuda a que la carga del procesador sea menor almacenando por ejemplo las texturas de los juegos en la ram cuando el procesador requiera algunos datos de la ram los recoge y los procesa de manera mas rápido

<h2> Características de la RAM
<li> Es un tipo de Memoria volátil por lo que cuando deja de recibir energía se borran los datos</li>
<li> Capacidad: Generalmente se mide en GB </li>
<li> Velocidad Esta es la frecuencia a la que trabajan o almacenan los datos se mide en Mhz o Ghz </li>
<li> Latencias Es el tiempo o retraso que tarda el procesador en acceder a los datos se mide en CL o CAS Latency</li>
<li> Set-Up: Se pueden configurar en single slot o dual, se recomienda el dual channel al armar una pc para aumentar el rendimiento </li>
<h3>Tipos de Memoria Ram
<li> SRAM : no requiere ser refrescada para mantener los datos almacenados</li>
<li> DRAM : requiere ser refrescada constantemente para mantener los datos almacenados</li>
<li> SDRAM : sincroniza su reloj con el reloj de la placa base</li> 
<li> DDR : Es una versión más rápida de la SDRAM, que permite una tasa de transmisión de datos doble </li>
<li> DDR2 : transmisión de datos aún más rápida y una mayor eficiencia en el uso de energía funciona de 400 a 800Mhz </li>
<li> DDR3 : Aumenta la eficiencia energética y una mayor transmisión de datos funciona de 800 a 1600Mhz </li>
<li> DDR4 : Esta memoria es el estándar ofrece velocidades desde 2133 hasta 3600Mhz </li>
<li> DDR5 : Estas aun están siendo implementadas en las nuevas generaciones la desventaja es que tienen latencias mas altas

<img src="https://ddtech.mx/assets/uploads/0177c7cc60671b155c309ff037b109ab.png"
width="300"
height="150"
padding-top:1em>

<h1>1.4 Concepto de Interrupciones

<h3>¿Qué son las Interrupciones?
<p>son excepciones de software en el SO que permite que un programa pueda ser interrumpido para abrir otro
es también una suspensión temporal que hace el cpu para atender otra instrucción mas importante
<img src="https://karenescobarj.files.wordpress.com/2009/03/inte4.jpg?w=470"
align="left"
width="500"
height="300"
padding-top:1em>

<h3> Interrupciones de Software
<p> Son aquellas generadas por el propio software, como una excepción, una llamada a sistema, una interrupción programada
Un ejemplo de estas es el famoso "alt+del+supr" el cual interrumpe al sistema para llamar a la interrupción del task manager

<h3> Interrupciones de Hardware
<p> Estas se producen como independientemente de las instrucciones del procesador por lo general son producidas por dispositivos de entrada/salida como por ejemplo:<b> Disco Duro, Teclado, Mouse, o una Tarjeta Grafica/Video

<h3> Interrupciones de Nivel Alto
<p> Estas interrupciones son las que tienen mas prioridad en el cpu, una interrupción de este tipo puede interrumpir a una de bajo nivel pero una de bajo no puede interrumpir a una de alto


<h3> Interrupciones de Nivel Bajo
<p> Son interrupciones con menor prioridad que las de alto nivel y estas se manejan en el orden en el que se reciben

<h3>Interrupciones de Servicio
<p> Son aquellas que proporcionan un servicio específico a la CPU, como la gestión del reloj o la entrada/salida de datos.

<h3>Interrupciones de Tiempo
<p> Son generadas por un timer o un contador interno a la CPU para indicar que ha transcurrido un tiempo específico o en un lapso de tiempo 

<h2> Sistema de Prioridad
<li> Interrupciones Simultaneas
<li> Interrupciones Anidadas
<li> Inhibición de interrupciones











