<h1> Practica 1.- Configuración del entorno de programación

<h3> Resumen
<p> En la práctica se realizó la instalación de algunos paquetes de Linux para poder a comenzar a trabajar con el ensamblador que en este caso es NASM, podemos usar cualquier editor de texto para realizar un programa de ensamblador, en nuestro caso usamos visual studio code.
Finalmente, realizamos el “Hola Mundo” que prácticamente es lo primero que se hace cuando estamos aprendiendo un nuevo lenguaje de programación. 

<br>

<h3> Objetivo
<p> El objetivo de la practica es ver cómo es que podemos compilar un código de lenguaje ensamblador para convertirlo a código objeto y así poder hacer un archivo ejecutable y visualizarlo en este caso en Linux.

<br>

<h3> Introducción
<p> Normalmente, cuando programamos, lo hacemos en lenguajes de alto nivel como Java, C++, C#, entre otros. Sin embargo, cuando buscamos optimizar el código o escribir implementaciones más eficientes, debemos utilizar lenguajes de bajo nivel. La práctica se realizó para saber cómo configurar el entorno para el lenguaje ensamblador y así poder realizar futuras prácticas.  

<br>

<h3> Metodología
<p> Antes de poder usar ensamblador debemos de instalar NASM, para ello lo hacemos con el siguiente comando.
<pre><code><b>sudo apt install nasm</code></pre>
<p>1.-Instalamos los paquetes de “Build Essential”.
  
![1](https://user-images.githubusercontent.com/95391107/218627429-2988d3df-5dca-432f-898b-b8f970e313ee.png)

<p> 2.-Escribimos nuestro código de ensamblador en un editor de texto.


![2](https://user-images.githubusercontent.com/95391107/218627676-64319ce3-82ab-4c8a-a914-934318a559ac.png)

<p> 3.-Escribimos los siguientes comandos para compilar nuestro código y convertirlo a un lenguaje objeto, en este caso dependiendo de la arquitectura podemos poner <code>elf</code> o <code>elf64</code>.

![3](https://user-images.githubusercontent.com/95391107/218628078-e14fbe06-a89d-4d6f-9131-e367e35575e2.png)

<p> 4.-Lo siguiente a realizar es hacer el enlace o el linker para así poder compilar el código objeto en un archivo ejecutable para ello escribimos lo siguiente <code>ld -o hola hola.o </code>.

![4](https://user-images.githubusercontent.com/95391107/218629513-6c29b93b-776b-46d2-ae11-e093aa535519.png)

<h3> Resultados

Finalmente, una vez que tengamos nuestro archivo ejecutable procedemos a ejecutarlo con el comando <code>./hola</code> en este caso hola es el nombre del archivo generado y tenemos como resultado un “Hola Mundo”.

![5](https://user-images.githubusercontent.com/95391107/218629753-3274a1d8-5fb6-4307-ae59-9518646f7e91.png)

<h3> Análisis
<p>La práctica se realizó sin ningún percance ya que como pudimos observar en la parte de resultado se logró el objetivo de la práctica que era preparar el entorno de Linux para lenguaje ensamblador, pudimos visualizar nuestro primer programa en ensamblador con el clásico “Hola Mundo”. 

<br>
<h3> Conclusiones
<p>En conclusión, aprendimos a configurar el entorno de programación de ensamblador, el cual es un poco diferente a cuando lo hacemos para un lenguaje de alto nivel como Java. No obstante, pudimos empezar a usar el lenguaje ensamblador "NASM", en el cual observamos con certeza cómo podemos compilar código de ensamblador realizado en un bloc de notas o en Visual Studio, obteniendo como resultado un programa ejecutable que podemos visualizar en la consola de Linux.


<h3> Referencias </h3>

*Hello world in Linux x86-64 assembly. (2018, 10 marzo). jameshfisher.com.* https://jameshfisher.com/2018/03/10/linux-assembly-hello-world/
<br>
*Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática.* https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/
<br>
*Lenguajes de Programación: Entornos de programación. (s. f.).* http://descargas.pntic.mec.es/mentor/visitas/nav_Inici_Progr/lenguajes/len20.html

<h4>Documento de Reporte de la práctica </h4>
 
[Practica-1 Configuracion_del_entorno.pdf](https://github.com/OrlandoCJ34/Lenguajes-de-Interfaz/files/10728840/Practica_1_Configuracion_del_entorno.pdf)



