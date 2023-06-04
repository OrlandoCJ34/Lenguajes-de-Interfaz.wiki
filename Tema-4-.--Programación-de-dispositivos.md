# 4.1 El buffer de video en modo texto
## ¿Qué es el Buffer?

Un buffer es un espacio de memoria dedicado al almacenamiento temporal de información, en el cual se guardan datos durante el tiempo de espera antes de ser procesados. Un ejemplo de buffer es por ejemplo YouTube que la precarga del video se guarda en el buffer para que el video o audio se pueda reproducir de manera mas eficiente y rápida

## ¿Qué es el modo de Texto?
Se llama modo texto a cualquier modo de vídeo de un ordenador en el que el contenido de la pantalla se representa internamente en términos de caracteres textuales en lugar de píxeles individuales

El uso del modo texto se hizo popular a principios de los años 1970, cuando
los terminales de texto orientados a vídeo empezaron a reemplazar a
los teletipos en el uso interactivo de las computadoras.

El uso del modo texto respecto al grafico permite un menor consumo de memoria, una manipulación de pantalla más rápida y requisitos de ancho de banda menores en uso remoto

# 4.2 Acceso a discos en lenguaje ensamblador
### las funciones que debe realizar un computador para ejecutar trabajos de entrada/salida

Direccionamiento o selección del dispositivo que debe llevar a cabo la operación de E/S.
- Transferencia de los datos entre el procesador y el dispositivo (en uno u otro sentido).
- Sincronización y coordinación de las operaciones

Esta última función es necesaria debido a la deferencia de velocidades entre los dispositivos 
y la CPU y a la independencia que debe existir entre los periféricos y la CPU
Se  define  una  transferencia  elemental  de  información  como  la  transmisión  de  una  sola 
unidad  de  información  (normalmente  un  byte)  entre  el  procesador  y  el  periférico  o 
viceversa.  Para  efectuar  una  transferencia  elemental  de  información  son  precisas  las 
siguientes  funciones: 

- Establecimiento de una comunicación física entre el procesador y el periférico para la 
transmisión  de  la  unidad  de  información. 
- Control de los periféricos, en que se incluyen operaciones como prueba y modificación 

## E/S
Definiremos  una  operación  de  E/S  como  el  conjunto  de  acciones  necesarias  para  la 
transferencia de un conjunto de datos (es decir, una transferencia completa de datos). Para 
la  realización  de  una  operación  de  E/S  se  deben  efectuar  las  siguientes  funciones:  
-  Recuento  de  las  unidades  de  información  transferidas  (normalmente  bytes)  para 
reconocer  el  fin  de  operación. 
-  Sincronización  de  velocidad  entre  la  CPU  y  el  periférico. 
-  Detección  de  errores  (e  incluso  corrección)  mediante  la  utilización  de  los  códigos 
necesarios  (bits  de  paridad,  códigos  de  redundancia  cíclica,  etc.) 
-  Almacenamiento  temporal  de  la  información.  Es  más  eficiente  utilizar  un  buffer 
temporal específico para las operaciones de E/S que utilizan el área de datos del programa. 
- Conversión de códigos, conversión serie/paralelo, etc. 

- Para acceder a un dispositivo de almacenamiento, como un disco duro, se debe identificar el puerto de entrada/salida al que está conectado el dispositivo, así como la dirección de memoria física del driver del disco. Luego, se pueden utilizar instrucciones de entrada/salida específicas para leer o escribir datos en los registros del driver que se encargan de coordinar la transferencia de datos entre la memoria del sistema y el dispositivo de almacenamiento.

- <b>Lectura de datos: </b> Se determina la dirección física en el disco donde se encuentra el sector que se quiere leer y se envía una señal al driver para que encuentre ese sector y lo lea.

- <b>Escritura de datos:</b> se debe identificar la dirección física en el disco donde se desea escribir y enviar los datos a través del driver para que se escriban en ese sector

# 4.3 Programación del puerto serial

## Puerto Serial

En lenguaje ensamblador, se puede acudir a la interrupción 14H de la ROM- BIOS para configurar, leer, escribir o simplemente para conocer el estado del
puerto; cada una de estas cuatro opciones es un servicio de la interrupción, y se seleccionan a través del registro AH. En la siguiente tabla podemos observar un ejemplo

![11](https://github.com/OrlandoCJ34/Lenguajes-de-Interfaz/assets/95391107/8cc2985b-33eb-4467-8f6e-5b4e84aa4626)

- En todos los casos, el registro DX debe contener el número del puerto serie; el primero de ellos, COM1 se especifica como 00h.
Para configurar o inicializar el puerto serie, bastará con utilizar el servicio 00 de la interrupción, colocando en el registro AL los valores equivalentes a los parámetros

# 4.4 Programación del puerto paralelo

Es necesario saber que antes de utilizarlo, que el puerto paralelo se compone de los siguientes tipos de pines:

**De estado:**

Dan información al sistema al igual que el de control.

**De datos:**

Que son los más importantes, ya que por estos sale información crucial, la cual es la que se utiliza para mostrar las salidas de datos.

Cada uno de los pines del puerto paralelo cuenta con un identificador y una función como se puede ver en la siguiente imagen

![18](https://github.com/OrlandoCJ34/Lenguajes-de-Interfaz/assets/95391107/3e2be08e-b875-4246-af88-f64c55ab5396)

En lenguaje ensamblador, se puede leer un dato del puerto mediante la instrucción IN ó escribir un dato en el puerto con la instrucción OUT ,  en ambos casos el registro AL debe participar activamente en la instrucción, bien sea como fuente (en operaciones de escritura) o destino (en operaciones de lectura) del dato, como en los siguientes casos:

<pre> out DX, AL          ->       Lleva al puerto DX el contenido del registro AL
 in AL, DX           ->       Lleva al registro AL, el contenido del puerto DX

</pre>

- Otra, exigencia, es que el número del puerto sobre el que se va a realizar la transferencia de datos debe estar señalado por el registro DX, a excepción de los casos en los cuales el número del puerto es inferior a 255 (FFh), en cuyo caso la instrucción que lee o escribe puede señalar directamente el puerto.

# 4.5 Programación hibrida

La programación hibrida consiste en mezclar lenguaje ensamblador con lenguajes de alto nivel, creando programas que aprovechen las ventajas de cada uno de estos, con el fin de que sean mas rápidos y eficientes.

## Ejemplo :

- Se utilizara lenguaje ensamblador y Turbo Pascal, el cual tiene compatibilidad directa con Turbo Ensamblador.

Turbo Pascal permite escribir procedimientos y funciones en código ensamblador e incluirlas como parte de programas escritos en Pascal, para lo cual utiliza dos palabras reservadas: Assembler y Asm.

Assembler permite indicarle a Turbo Pascal que la rutina o procedimiento que se está escribiendo está escrita en código ensamblador.


<pre>Procedure Limpia_Pantalla;                        →             Declaracion del procedimiento en Pascal.
Assembler;                                        →             Instrucción que indica que el código estará escrito en ensamblador.                                                                                         
AsmMov AX,0600h                                   →             Mover 0600h al registro AX.
Int 10h                                           →             Iniciar servicio 06h de la interrupción 10h, es decir, limpiar pantalla.                                                                                         
End                                               →             Fin del procedimiento.
</pre>

# 4.6 Programación de puerto USB

## USB
### ¿Qué es el USB?

- El Bus Universal en Serie o USB por sus siglas en inglés, es un bus estándar industrial que define los cables, conectores y protocolos utilizados en bus para conectar, comunicar y proveer de alimentación eléctrica a dispositivos y periféricos.

- Fue creado por las empresas que buscaban unificar la forma de conectar periféricos a los equipos, y aunque su versión 1.0 se publicó en 1996, no fue sino hasta 1998 con la especificación 1.1 que se comenzó a utilizar de forma masiva.

- La utilización del puerto USB en ensamblador es con los objetivos principales de reorientar la utilización de los periféricos para que tengan mejor rendimiento y utilizar al máximo sus capacidades, así como poder crear nuevos periféricos.

La programación del puerto USB nos obliga a interactuar directamente con el driver del bus USB y los registros de hardware para enviar y recibir datos a través del puerto USB. la programación directa del puerto USB es una tarea compleja debido a la naturaleza del protocolo USB