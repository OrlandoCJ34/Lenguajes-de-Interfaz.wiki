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


# 2.7 Incremento y decremento


# 2.8 Captura de cadenas con formato

# 2.9 Instrucciones aritméticas

# 2.10 Manipulación de la pila
