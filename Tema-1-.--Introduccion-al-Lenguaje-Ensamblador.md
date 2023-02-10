<h1>1.1 Importancia de la programación en lenguaje ensamblador
<h3>Lenguaje ensamblador
<p>
El lenguaje ensamblador es un lenguaje de bajo nivel utilizado para programar directamente en el lenguaje de máquina de un procesador por ejemplo no es lo mismo programar ensamblador en una computadora con un procesador Intel que en una con AMD o ARM

<img src="https://ca-times.brightspotcdn.com/dims4/default/0024be9/2147483647/strip/true/crop/3000x2000+0+0/resize/840x560!/quality/80/?url=https%3A%2F%2Fcalifornia-times-brightspot.s3.amazonaws.com%2Fa0%2F59%2F4a3d335342c8aefe33785370c922%2Fla-oe-duckworth-ungar-chatbot-chat-gpt-white.gif"
width="500"
height="400"
padding-top:1em>


Aunque el Lenguaje ensamblador no se usa muy a menudo por ser un lenguaje de bajo nivel se sigue usando para realizar optimizaciones a software de forma mas rápida y eficiente ya que podemos controlar las excepciones a nivel de hardware y por lo tanto podemos tener un poco mas de control sobre que y que no podemos optimizar 

<h2>Sistemas Embebidos
<p>
Es Usado en la programación de sistemas embebidos, donde los recursos son muy limitados y el tamaño del código es importante para optimizar lo que mas se pueda
<h2>Optimizaciones de Código
<p>
Programar en lenguaje ensamblador nos da la posibilidad del control mas especifico del hardware, por ende podemos hacer que una aplicación o un software este completamente optimizado en la mayoría de los casos que si lo hiciéramos con lenguajes como Java o C++ que son lenguajes de alto nivel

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

<img src="https://i0.wp.com/www.ingmecafenix.com/wp-content/uploads/2019/08/TIpos-transistores-portada-1.webp?fit=1920%2C1080&ssl=1"
width="500"
height="300"
padding-top:1em>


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

<img src="https://karenescobarj.files.wordpress.com/2009/03/inte4.jpg?w=470"
width="500"
height="300"
padding-top:1em>

<h3>¿Qué son las Interrupciones?
<p>son excepciones de software en el SO que permite que un programa pueda ser interrumpido para abrir otro
es también una suspensión temporal que hace el CPU para atender otra instrucción mas importante

<h2> Clasificación de interrupciones

<h3> Interrupciones de Software
<p> Son aquellas generadas por el propio software, como una excepción, una llamada a sistema, una interrupción programada
Un ejemplo de estas es el famoso "alt+del+supr" el cual interrumpe al sistema para llamar a la interrupción del task manager

<h3> Interrupciones de Hardware
<p> Estas se producen como independientemente de las instrucciones del procesador por lo general son producidas por dispositivos de entrada/salida como por ejemplo:<b> Disco Duro, Teclado, Mouse, o una Tarjeta Grafica/Video

<h3> Interrupciones de Nivel Alto
<p> Estas interrupciones son las que tienen mas prioridad en el CPU, una interrupción de este tipo puede interrumpir a una de bajo nivel pero una de bajo no puede interrumpir a una de alto


<h3> Interrupciones de Nivel Bajo
<p> Son interrupciones con menor prioridad que las de alto nivel y estas se manejan en el orden en el que se reciben

<h3>Interrupciones de Servicio
<p> Son aquellas que proporcionan un servicio específico a la CPU, como la gestión del reloj o la entrada/salida de datos.

<h3>Interrupciones de Tiempo
<p> Son generadas por un timer o un contador interno a la CPU para indicar que ha transcurrido un tiempo específico o en un lapso de tiempo 

<h2> Sistema de Prioridad
<li> <b>Interrupciones simultáneas:</b> se refiere a que puedan existir varias interrupciones activas
<li> <b>Interrupciones anidadas: </b> mientras se esta ejecutando una interrupción puede llegar otra señal de interrupción
<li> <b>Inhibición de interrupciones: </b> se desactivan la entrada de otras interrupciones en lo que se atiende a la interrupción activa


<h1> 1.5 Llamadas a servicios del sistema

<img src="https://www.srn-ti.cl/media/k2/items/cache/0b1ad7a7b79268a1f4558db78e092446_XL.jpg"
width="300"
height="150"
padding-top:1em>

<p> Es un mecanismo en el cual un programa solicita ciertos servicios al sistema operativo
el acceso a ciertos recursos del sistema requieren la ejecución de código en modo con privilegios, el sistema operativo ofrece un conjunto de métodos o funciones que el programa puede emplear para acceder a dichos recursos la cual se realiza a través de una interrupción especial

<h3> Ejemplos de llamadas de servicios del sistema
<li> open(): para abrir un archivo </li>
<li> read(): para leer datos de un archivo </li>
<li> write(): para escribir datos en un archivo </li>
<li> fork(): para crear un proceso hijo </li>
<li> execve(): para ejecutar un programa en el sistema </li>
<li> Terminar (end), abortar (abort) </li>
<li> request(): solicitar dispositivo  </li>
<li> release(): liberar dispositivo  </li>

<h3> Llamadas al sistema no bloqueantes
<p> Son aquellas llamadas en las que, si lo que se solicita no está disponible, el proceso no se queda bloqueado, sino que devuelven un valor especial indicando la condición de información no disponible

<h3> Llamadas al sistema bloqueantes
<p> La aplicación se bloquea a la espera del resultado. Si un thread hace una llamada bloqueante, todos los threads se bloquearán.
Si hace una llamada no bloqueante, los demás hilos podrán seguir ejecutando.

<h1> 1.6 Modos de Direccionamiento
<p>Son los diferentes métodos que se utilizan para especificar la ubicación de un dato o dirección en la memoria

<h2> Tipos de direccionamiento

<h3> Direccionamiento Inmediato
<p> Es un modo de direccionamiento en el que el valor que se utiliza como operando está directamente incluido en la instrucción, Este modo de direccionamiento es muy útil cuándo se necesita un valor constante para realizar alguna operación
<li> <b>Ejemplo:</li></b> <code> MOV AX, 5 ;</code> carga el valor 5 en <code>AX</code>

<h3> Direccionamiento Absoluto
<p> Este modo utiliza una dirección fija en la memoria para acceder a un dato
<li> Ejemplo: el byte en la dirección absoluta 0x1234 será leído y colocado en el registro
AL<code>MOV AL,[0x1234] </code>

<h3> Direccionamiento Indirecto
<p> Este modo permite acceder a un dato a través de una dirección que se encuentra en otra ubicación en la memoria
<li> Ejemplo: </li>
<p> <code>MOV AX, [BX] </code> el contenido de la dirección de memoria apuntada por BX se cargaría en el registro AX

<h3> Direccionamiento Relativo 
<p> Este modo utiliza una dirección relativa a la posición actual del programa para acceder a un dato en la memoria
<li>Ejemplo: </li> <code> MOV AX, [BP + 4]</code> la instrucción MOV está moviendo el valor que se encuentra en la dirección  <code>BP + 4</code> a <code>+AX</code>

<h3> Direccionamiento de Desplazamiento
<p> es un tipo de direccionamiento que utiliza una dirección base y un desplazamiento o offset para calcular la dirección final de una operación
<li>Ejemplo: </li> <code> MOV AX, [BX + 10] </code> <p> el registro <code> BX </code> es la dirección base, y el número <code> 10 </code> es el desplazamiento. Juntos, estos dos valores se suman para obtener la dirección final en la memoria RAM

<h3> Direccionamiento por Indexación
<p> Este modo permite acceder a una dirección en la memoria a través de una dirección que se encuentra en un registro específico y un desplazamiento adicional que se especifica por un índice 
<li>Ejemplo: </li> <code> MOV AX, [BX + SI + 4] </code> se está moviendo el contenido de la dirección de memoria en <code> BX + SI + 4</code> a      <code> AX BX y SI </code> son registros que contienen valores numéricos y 4 es un desplazamiento fijo.

<h1> 1.7 Proceso de ensamblado y ligado

<img src="https://user-images.githubusercontent.com/95391107/218010237-86bf7809-2788-44ca-be76-5408d9074102.png"
width="450"
height="350"
padding-top:1em>


<p> El proceso de ensamblado y ligado consiste en varias etapas principales en la creación de un programa ejecutable a partir del código fuente escrito en lenguaje de bajo nivel, como el ensamblador para poder ejecutar un programa necesitaremos hacer el ensamblado, compilado y linker o ligado

<h3> Ensamblado: 
<p> El código fuente es escrito en ASCII para lo cual podemos usar cualquier editor de texto como un bloc de notas, después se convierte a código objeto dado que es un archivo binario debemos usar un ligado para hacer nuestro programa ejecutable

<h3> Linker o Ligado:
<p> El código objeto generado en la etapa de ensamblado se combina con otros archivos objeto y bibliotecas para crear un programa ejecutable completo.

<h3> Tipo de ensamblador
<li> Ensamblador de bajo nivel</li>
<p> Trabaja directamente el código máquina y es más rápido y eficiente con la administración de recursos
<li> Ensamblador de nivel medio</li>
<p> Utiliza una sintaxis más cercana al lenguaje de programación de alto nivel es mas fácil de leer y entender 
<li> Ensamblador de alto nivel</li> 
<p> Es el ensamblador que es mas fácil de leer y entender es el mas utilizado hoy en día 

<h3> Tipos de Linkers
<li> Estáticos: </li> 
<p> Crean un archivo ejecutable independiente que contiene todas las secciones necesarias y los recursos necesarios para su ejecución.

<li> Dinámicos: </li> 
<p> Crean un archivo ejecutable que depende de bibliotecas externas para su ejecución

<h1> 1.8 Desplegado de mensajes en el Monitor

<img src="https://static.wixstatic.com/media/426554_5a26356a008f42959d90243ed4191936.jpg/v1/fill/w_728,h_457,al_c,q_80,usm_0.66_1.00_0.01,enc_auto/426554_5a26356a008f42959d90243ed4191936.jpg"
width="450"
height="350"
padding-top:1em>

<h3> Mensajes en el monitor:
<p> El texto que se muestra en el monitor se escribe en la RAM de visualización de video, para después enviarlos al monitor mediante el driver de video.
el driver de video es en sí un microprocesador que libera a la CPU principal del trabajo de controlar el hardware de video también conocido como GPU
<br>
<p>Podemos comenzar a escribir las instrucciones que le indicarán a la computadora que mensaje y como lo va a desplegar
una vez que acabemos de escribir las instrucciones hay que poner la palabra reservada "ENDS" para indicar que allí termina el código
<pre><code>datos SEGMENT
cadena DB "Hola Mundo$"
datos ENDS
codigo SEGMENT
ASSUME CS:codigo,ds:datos
inicio :MOV AX, datos
        MOV DS, AX
        MOV AH,09h
        MOV DX,offset cadena
        INT 21h
fin: MOV AH,4Ch
        INT 21h
codigo ENDS
END inicio
</code></pre>
<p> Una vez terminado el código lo guardamos en formato <b>.nasm</b> para compilarlo y una vez compilado leemos el archivo con el código objeto que nos arrojo el compilador y lo leemos ya sea en una pc con Linux o Windows

<h2> NASM

<img src="https://seeklogo.com/images/N/netwide-assembler-logo-69947C0757-seeklogo.com.png"
width="500"
height="300"
padding-top:1em>



<p> NASM es un acrónimo de Netwide Assembler, es un ensamblador libre y de código abierto utilizado para crear programas en lenguaje ensamblador en sistemas operativos como Linux y Windows
<h3> Características de NASM
<li>Sección de definición de sección</li>
<p> Aquí se definen las secciones de memoria en las que se guardarán los datos y código
<li>Sección de directivas</li>
<p> Se establecen las directivas que el ensamblador utilizará para el ensamblado.
<li>Sección de datos</li>
<p> Se declaran las variables y se definen los valores iniciales de las mismas
<li>Sección de código</li>
<p> En esta sección se escriben las instrucciones en lenguaje ensamblador.
<li>Sección de etiquetas</li>
<p> Se pueden definir etiquetas que hacen referencia a direcciones específicas en el código o en los datos.















