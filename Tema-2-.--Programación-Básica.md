# 2.1 Ensamblador (y ligador) a utilizar
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/48/Netwide_Assembler.svg/800px-Netwide_Assembler.svg.png"
width="300"
height="200"
padding-top:1em>
### ¿Qué es ensamblador? 
<p> Ensamblador es un a un tipo de programa informático que se encarga de traducir un fichero fuente escrito en un lenguaje ensamblador, a un fichero objeto que contiene código máquina, ejecutable directamente por el microprocesador </p>

 ### <b> Ensamblador NASM (Netwide Assembler)</b>

<p> Es un ensamblador de código abierto utilizado para escribir programas de bajo nivel para sistemas operativos basados en Intel x86. Permite a los programadores escribir código en lenguaje ensamblador. NASM se puede usar para generar código objeto en formatos ELF, COFF, Mach-O y otros, y también es compatible con varias extensiones de procesador, como SSE, MMX y AVX

# 2.2 Ciclos numéricos
<P> En programación, hay situaciones en las que se necesita que un programa no siga una secuencia lineal de instrucciones, sino que repita varias veces una misma instrucción o bloque de instrucciones antes de continuar con el resto del programa. Para manejar este tipo de situaciones, se utilizan los ciclos, también conocidos como bucles. Los ciclos permiten repetir un conjunto de instrucciones hasta que se cumpla una determinada condición, lo que puede ahorrar tiempo y evitar la repetición innecesaria de código. 

Ejemplos de ciclos en ensamblador

<ul> 1.- LOOP
<p> Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

<pre>mov cx,25 :    Número de veces que se repetirá el ciclo, en este caso 25.
ciclo :  Etiqueta que se utilizará como referencia para el ciclo loop.
int 21h : Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
loop :  Ciclo loop que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero </pre>

<ul> 2.- LOOPE
<p> Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

Ejemplo
<pre> ; Configuración de los registros
MOV ECX, 10         ; Configura el contador en 10
MOV AL, 0           ; Inicializa el valor de AL en 0

; Inicio del ciclo
LOOP_START:
CMP ECX, 0          ; Compara el valor de ECX con 0
LOOPE LOOP_BODY     ; Salta a LOOP_BODY si ECX no es cero y ZF está en 1
JMP LOOP_END        ; Salta a LOOP_END si ECX es cero o ZF está en 0

; Cuerpo del ciclo
LOOP_BODY:
ADD AL, 1           ; Incrementa el valor de AL en 1
DEC ECX             ; Decrementa el contador en 1
JMP LOOP_START      ; Salta al inicio del ciclo

; Fin del ciclo
LOOP_END:
</pre>

<ul> 3.- LOOPNE
<p> Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo

<pre> MOV ECX, 5      ; Configura el contador en 5
MOV ESI, OFFSET cadena  ; Configura ESI para que apunte a la cadena de caracteres
LOOP_START:
MOV AL, [ESI]   ; Mueve el valor de la cadena apuntada por ESI a AL
INC ESI         ; Incrementa el puntero a la cadena
CMP AL, 0       ; Compara el valor de AL con 0
JE LOOP_END     ; Salta a LOOP_END si AL es 0
LOOPNE LOOP_START   ; Salta a LOOP_START si ECX no es cero y ZF está en 0
LOOP_END: </pre>

<ul> 4.- LOOPZ 
<p> Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción.
Ejemplo:

<pre> ciclo: Etiqueta que se utilizará como referencia para el ciclo loopz.
    int 21h: Instrucción contenida dentro del ciclo (puede contener más de una instrucción).
    loopz: Ciclo loopz que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a uno. </pre>

<ul> 5.-LOOPNZ:
<p> Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.
Ejemplo:
<pre>  ciclo: Etiqueta que se utilizará como referencia para el ciclo loopnz.
    int 21h: Instrucción contenida dentro del ciclo.
    loopnz: Ciclo loopnz que transferirá el control a la línea de la etiqueta ciclo en caso de que CX no sea cero y ZF sea igual a cero.</pre>

<p> La forma en que se llaman a los registros para hacer los ciclos puede variar ligeramente en cada ensamblador 

# 2.3 Captura básica de cadenas
<p> Dentro del lenguaje ensamblador no existe el tipo de dato cadena (string en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.

Aquí los métodos para emplear cadenas en lenguaje ensamblador

<li> MOVSB: Mueve un byte desde una localidad de memoria hasta otra.</li>
<li> MOVSW: Mueve una palabra desde una localidad de memoria hasta otra.</li>
<li> LODSB: Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.</li>
<li> LODSW: Mueve un byte desde una localidad de memoria hasta otra.</li>
Ejemplo: 

<pre> section .data
cadena1 db 'Hola, mundo!',0
longitud equ $-cadena1 ; Calcula la longitud de la cadena

section .bss
cadena2 resb 13 ; Reserva espacio para la segunda cadena

section .text
global _start

_start:
    ; Copiar cadena1 en cadena2
    mov esi, cadena1 ; Pone la dirección de cadena1 en SI
    mov edi, cadena2 ; Pone la dirección de cadena2 en DI
    mov ecx, longitud ; Pone la longitud de la cadena1 en CX
    cld ; Establece el indicador de dirección hacia adelante
    rep movsb ; Repite el movimiento de un byte
    
    ; Terminar programa
    mov eax, 1 ; Función de sistema para salir (1 = exit)
    xor ebx, ebx ; Código de salida 0
    int 0x80 ; Llamada al sistema </pre>

# 2.4 Comparación y prueba
<p> La comparación y prueba son instrucciones especiales con las que cuenta el microprocesador, estas son CMP y TEST respectivamente.

## Comparación (CMP)

####  Esta instrucción compara los dos valores que se le den como parámetros y modifica las banderas de signo (SF), de cero (ZF) y de acarreo (CF) según sea necesario.

<p> <code> CMP ah,10h:</code> Compara el valor almacenado en el registro ah con el valor 10 hexadecimal.

## Prueba (TEST):

#### Verifica que los valores que se le introduzcan como parámetros sean iguales realizando la operación lógica AND, no almacena ningún resultado pero modifica banderas según sea necesario.

<p> <code> TEST al, 1: </code> Verifica que el valor almacenado en al sea 1.


# 2.5 Saltos
<p>¿Qué son los saltos?
Los saltos son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, existen los saltos condicionales y los saltos incondicionales

## Saltos Incondicionales
<p> Los saltos incondicionales se utilizan mediante la instrucción JMP, la cual transfiere el control a la línea especificada después de la palabra JMP, la cual puede ser un valor directo o una etiqueta.

También se puede contar como un salto incondicional la instrucción CALL, la cual llama una procedimiento y al terminarla devuelve el control a la línea siguiente de donde se inicio la llamada

Ejemplo: 

 <code> Salto: </code> Etiqueta a la que se hará referencia para el salto incondicional.
 <code>JMP Salto: </code> Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto.


## Saltos Condicionales

<p>Los saltos condicionales transfieren el control del programa a la ubicación que se les dé como parámetro si al hacer una comparación se cumple la condición establecida en el salto

saltos condicionales

<li> <b> JA (Jump if Above):</b> Salta cuando el valor es superior  </li>
<li> <b> JAE (Jump if Above or Equal): </b> Salta cuando el valor es superior o igual  </li>
<li> <b> JB (Jump if Below): </b> Salta cuando el valor es menor  </li>
<li> <b> JBE (Jump if Below or Equal): </b> Salta cuando el valor es menor o igual  </li>
<li> <b> JE (Jump if Equal): </b> Salta cuando el valor es igual. </li>
<li> <b> JZ (Jump if Zero): </b> Salta cuando el valor es cero.  </li>
<li> <b> JNE (Jump if Not Equal): </b> Salta cuando el valor no es igual. </li>
<li> <b> JNZ (Jump if Not Zero):</b> Salta cuando el valor no es cero. </li>
<li> <b> JG (Jump if Greater): </b> Salta cuando el valor es mayor </li>
<li> <b> JGE (Jump if Greater or Equal): </b> Salta cuando el valor es mayor o igual </li>
<li> <b> JL (Jump if Less):</b>  Salta cuando el valor es menor </li>
<li> <b> JLE (Jump if Less or Equal): </b> Salta cuando el valor es menor o igual </li>

# 2.6 Ciclos condicionales
<p> En programación, a veces es necesario repetir una instrucción un número de veces desconocido o que puede variar durante la ejecución del programa. Para lograr esto, se utilizan los ciclos condicionales, que permiten que la instrucción se ejecute repetidamente mientras se cumpla una condición específica. Una vez que la condición ya no se cumple, el ciclo deja de ejecutarse y el programa continúa con su flujo normal.

<p> En ensamblador no existen como tal los ciclos como el if o el for que existen en java por ejemplo, sin embargo en ensamblador se usa lo que son los saltos incondicionales para hacer los ciclos

Ejemplo: 

<pre>-mov al, 0: Asigna el valor cero al registro al.
-ciclo: Etiqueta a la que se hará referencia para el ciclo condicional.
-INC al: Aumenta en 1 el valor del registro al.
-CMP al, bl : Comparación entre el valor almacenado en al y el almacenado en bl.
-JL ciclo: Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta ciclo si el valor de al es menor al de bl.</pre>


# 2.7 Incremento y decremento
<p> Igual que en lenguajes de alto nivel, en ensamblador existen instrucciones para aumentar o decrementar el contenido de algún registro 

<h3> INC
<p> Se usa para incrementar en 1 el registro deseado, ejemplo
<pre>mov ecx, 2 
inc ecx ; aqui el "inc" incrementa el valor de ecx que es 2 a 3
</pre>

<h3> DEC
<p> Se usa para decrementar o reducir en 1 el contenido del registro, ejemplo
<pre>mov eax,3
dec eax ; aqui decrementa el valor que tiene al </pre>


# 2.8 Captura de cadenas con formato
<p> El capturar cadenas con formato permite el movimiento, comparación o búsqueda rápida entre bloques de datos, las instrucciones que podemos usar en ensamblador son las siguientes:

<h3> MOVC
<p>
<code> MOVC </code> Esta instrucción permite transferir un carácter de una cadena.

<h3> MOVW
<p>
<code> MOVW </code> Esta instrucción permite transferir una palabra de una cadena

<h3> CMPC
<p>
<code> CMPC </code> Este comando es utilizado para comparar un carácter de una cadena.

<h3> CMPW
<p>
<code> CMPW </code> Esta instrucción es utilizada para comparar una palabra de una cadena.

<h3> SCAC
<p>
<code> SCAC </code> Esta instrucción permite buscar un carácter de una cadena.

<h3> SCAW
<p>
<code> SCAW </code> Esta instrucción se utiliza para buscar una palabra de una cadena.

<h3> LODC 
<p>
<code> LODC </code> EEsta instrucción permite cargar un carácter de una cadena.

<h3> LODW
<p>
<code> LODW </code> Esta instrucción es utilizada para cargar una palabra de una cadena.
<h3> STOC
<p>
<code> STOC </code> Esta instrucción permite guardar un carácter de una cadena.

<h3> STOW
<p>
<code> STOW </code> Esta instrucción es utilizada para guardar  una palabra de una cadena.


# 2.9 Instrucciones aritméticas
<p> En el lenguaje ensamblador se pueden llevar a cabo  4 instrucciones aritméticas básicas, cada una de ellas cuenta con su propia función:

<h3> Instrucción de Suma ADD
<p> Suma los operandos que se le dan y guarda el resultado en el primer operando.
Ejemplo
<pre> add ax,bx ; aqui se suman los registros y se guarda en ax </pre>

<h3> Instrucción de Resta SUB 
<p> Resta el primer operando al segundo y almacena el resultado en el primero.
Ejemplo:
<pre> sub ax,bx ; Resta el registo de ax con bx y guarda el resultado en ax </pre>

<h3> Instrucción de multiplicación MUL
<p> Multiplica el contenido del acumulador por el operando, a diferencia de los métodos anteriores, solo es necesario indicar el valor por el que se multiplicará
Ejemplo:
<pre> Mul dx ; siempre se multiplica el registro ax por el registro que indiquemos en este caso dx </pre>
<h3> Instrucción de división DIV
<p> Divide un numero contenido en el acumulador entre el operando fuente, el cociente se guarda en AL o AX y el resto en AH o DX según el operando sea byte o palabra respectivamente. Es necesario que DX o AH sean cero antes de la operación por lo que es necesario utilizar el ajuste de división antes del la instrucción DIV.

Ejemplo:

<pre> Div bl ;Instrucción que divide los valores en ax y bl. </pre>


# 2.10 Manipulación de la pila
<h2> Pila
<p> La pila es un grupo de localidades de memoria que se reservan para contar con un espacio de almacenamiento temporal cuando el programa se está ejecutando. 
<p>
La pila es una estructura de datos tipo LIFO (Last In First Out),esto quiere decir que el ultimo dato que entra es el primero que sale a la hora de pedir los datos. Existen 2 tipos de instrucciones para manipular una pila en ensamblador. 

### <b>PUSH y POP</b>
<h4> PUSH
<p> Esta instrucción permite almacenar el contenido del operando dentro de la última posición de la pila.
Ejemplo:
<pre> Push ax ; El valor contenido en ax es almacenado en el último espacio de la pila. </pre>

<h4> POP
<p>Esta instrucción toma el último dato almacenado en la pila y lo carga al operando.
Ejemplo: 
<pre> Pop bx  ;El valor contenido en el último espacio de la pila se almacena en el registro </pre>

Ejemplo de uso de push y pop 
<pre>MODEL tiny 
.CODE 
Inicio: ;Punto de entrada al programa 
Mov AX,5 ;AX=5 
Mov BX,10 ;BX=10 
Push AX ;Pila=5 
Mov AX,BX ;AX=10 
Pop BX ;BX=5 
Mov AX,4C00h ;Terminar programa y salir al DOS 
Int 21h ; 
END Inicio 
END
</pre>

# 2.11 Obtención de cadena con representación decimal
<p> En este modo, los datos son proporcionados directamente como parte de la instrucción.
<pre>Mov AX,34h ;
Copia en AX el número 34h hexadecimal Mov CX,10 ;
Copia en CX el número 10 en decimal
.COMMENT
Programa: PushPop.ASM
Descripción: Este programa demuestra el uso de las instrucciones para el manejo de la pila, implementando la instrucción XCHG con Push y Pop
MODEL tiny
<p>
Inicio: ;Punto de entrada al programa
Mov AX,5 ;AX=5
Mov BX,10 ;BX=10
Push AX ;Pila=5
Mov AX,BX ;AX=10
Pop BX ;BX=5
Mov AX,4C00h ;Terminar programa y salir al DOS
Int 21h ;
END Inicio
END </pre>


# 2.12 Instrucciones lógicas
<p>Ensamblador cuenta con un grupo de cuatro instrucciones lógicas a nivel de bit, las cuales con excepción de la primera requieren de dos operandos
Ejemplo:

![instrucciones](https://user-images.githubusercontent.com/95391107/224457811-9e66190e-3112-487a-93f7-b147ef835a9c.jpg)

<h3>Instruccion NOT
<p> La instrucción NOT o negación requiere un solo operando y su función es cambiar el estado de los bits del mismo, es decir, cambiar los ceros por unos y los unos por ceros.

Ejemplo: 
<pre> NOT ax  </pre> Se aplica la negación al valor del registro ax

<h3> Instruccion AND
<p> Esta instrucción también conocida como producto lógico requiere de dos operandos y su valor será igual a uno cuando los bits que se comparen ambos sean uno.
Ejemplo: 
<pre>AND ax,bx </pre> 
<p>Se aplica el producto lógico a los valores de ax y bx.

<h3> Instruccion OR 
<p> La instrucción OR también conocida como suma lógica requiere de dos operandos y su valor será uno si alguno de los bits que compara es uno
Ejemplo:

<pre>OR ax,bx </pre>
<p> Se aplica la suma lógica a los valores de ax y bx.

<h3> Instruccion XOR 
<p>La instrucción XOR o suma lógica exclusiva requiere dos operandos, los cuales se comparan y el resultado obtenido es uno cuando uno de los bits es uno y el otro cero.
Ejemplo: 
<pre> XOR ax,bx </pre>
<p> Se aplica la instrucción XOR a los valores de ax y bx.

# 2.13 Desplazamiento y rotación
<p> Las instrucciones de desplazamiento son cuatro: shl, shr, sar y sal; y su objetivo es desplazar los bits de un operando un determinado número de posiciones a la izquierda o a la derecha.

<h3> SHL (Shift Left = desplazamiento a la izquierda)

<p> Se desplazan a la izquierda los bits del operando destino tantas posiciones como indique el operando fuente. El desplazamiento de una posición se realiza de la siguiente forma: el bit de mayor peso del operando se desplaza al bit CF del registro de estado, el resto de los bits se desplazan una posición hacia la izquierda, y la posición de menor peso se rellena con un 0

![shl](https://user-images.githubusercontent.com/95391107/224459349-06773e72-7553-4664-b8a3-9c70bc8776a4.jpg)

<h3> SAL (Shift Arithmetic Left = desplazamiento aritmético a la izquierda)
<p> El objetivo de un desplazamiento aritmético a la izquierda es multiplicar un operando, interpretado con signo, por una potencia de 2.
Para llevar a cabo este tipo de desplazamiento, hay que desplazar los bits del operando hacia la izquierda introduciendo ceros por su derecha.

![sal](https://user-images.githubusercontent.com/95391107/224459212-63318aee-98b8-4777-89c8-e97b5f4dc17c.jpg)

<h3> SHR (Shift Right = desplazamiento a la derecha) 
La instrucción shr funciona de la misma forma que shl, pero desplazando los bits a la derecha en lugar de a la izquierda.

![shr](https://user-images.githubusercontent.com/95391107/224459329-daf325b5-d2fc-47be-8894-49e01342e878.jpg)

<h3>SAR (Shift Arithmetic Right = desplazamiento aritmético a la derecha)
<p> Esta instrucción desplaza los bits del operando destino a la derecha tantos bits como indique el operando fuente. Esta forma de funcionamiento es similar a la de la instrucción shr; sin embargo, ambas instrucciones se diferencian en que sar, en vez introducir ceros por la izquierda del operando, replica el bit de mayor peso (bit de signo) en cada desplazamiento.

![sar](https://user-images.githubusercontent.com/95391107/224459299-be17ab4d-56b2-45f2-8cad-5e06cb6cb26e.jpg)



# 2.14 Obtención de una cadena con la representación hexadecimal
<p> La conversión entre numeración binaria y hexadecimal es sencilla. Lo primero que se hace para una conversión de un número binario a hexadecimal es dividirlo en grupos de 4 bits

Ejemplo con el Numero <code>101011 </code>
<blockquote>
<p> lo dividimos en grupos de 4 bits y nos queda:
<pre>
10; 1011 </pre>
<p> Rellenando con ceros el último grupo (el de la izquierda):
<pre> 0010; 1011 </pre>
<p> después tomamos cada grupo como un número independiente y consideramos su valor en decimal:
<pre> 0010 = 2   ;1011 = 11 </pre>
<p> Pero como no podemos representar este número hexadecimal como 211 porqué sería un error, tenemos que sustituir todos los valores mayores a 9 por su respectiva representación en hexadecimal
<pre>2BH ; La "H" Representa la base hexadecimal </pre>
</blockquote>
<h3> Conversión de Binario a Hexadecimal.
<p> La conversión entre numeración binaria y hexadecimal es sencilla. Lo primero que se hace para una conversión de un número binario a hexadecimal es dividirlo en grupos de 4 bits, empezando de derecha a izquierda, En caso de que el último grupo sea menor de 4 bits se rellenan los faltantes con ceros 

# 2.15 Captura y almacenamiento de datos numéricos
<p> La captura y almacenamiento de datos numéricos se realiza mediante la utilización de registros y memoria. Los registros son zonas de almacenamiento interno de la CPU que se pueden acceder de forma rápida y eficiente, mientras que la memoria se utiliza para almacenar datos de forma más permanente.
Las variables numéricas son muy útiles en ensamblador de la misma forma que en otros lenguajes de programación.
<p> La utilización de datos numéricos es similar a la de cadenas, con la diferencia de que en vez de declarar las variables como db, se declaran como dw, lo cual significa que son variables numéricas.

![cap](https://user-images.githubusercontent.com/95391107/224460870-be292400-b9ad-4c54-880a-5af0a2499c3c.jpg)


# 2.16 Operaciones básicas sobre archivos de disco
<p> Un archivo está identificado por un nombre y contiene datos en formato binario.
<p> En lenguajes de alto nivel existen funciones especializadas que permiten el manejo de archivos de forma directa, con instrucciones como crear, leer o escribir archivo

<p> Hay dos formas diferentes de utilizar archivos en ensamblador, la primera y más antigua es mediante bloques de control de archivo o FCB por sus siglas en inglés.

<h3> FCB
<p> Permite tener un gran número de archivos abiertos  y crear volúmenes en dispositivos de almacenamiento.
El manejo de archivos con FCB utiliza el servicio 0FH de la instrucción 21h para abrir un archivo.
Ejemplo:
<blockquote>
<pre>mov ah, 0FH  ->    Servicio para abrir un archivo.
mov dx, OFFSET Archivo  ->    Se carga la dirección del archivo a dx, ‘Archivo’ es una variable que contiene la dirección del archivo al que se desea acceder.                                                                                    
Int 21h  ->    Se llama la interrupción 21h, la cual ejecutara el servicio                                                                                0FH </pre>
</blockquote>

<h3> Handles

Permite un manejo de errores más simple, utiliza la estructura de directorio del sistema operativo y es más sencillo para el programador.
El manejo de archivos por Handles utiliza 3 servicios

<pre>3CH: -> Crea un nuevo archivo.

40H: -> Escribe sobre un archivo existente.

3EH: -> Cierra un archivo que se encuentre abierto.

</pre>
