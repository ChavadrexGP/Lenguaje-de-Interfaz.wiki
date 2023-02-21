# REPORTES DE PRACTICAS

* ## UNIDAD 1

    * ### PRACTICA 1

         * RESUMEN

             * El acercamiento a un entorno Linux es lo que pretende hacer, como aprender a navergar entre directorios y archivos en Linux atravez de su terminal ademas de como utilizar un editor de codigo en el misma terminal



         * OBJETIVO

             * El aprender el entorno del Sistema operativo Linux que sera utilizado para aprender el lenguaje ensamblador.



         * INTRODUCCIÓN

             * En este reporte se presentara los comandos basicos y lo que utilizamos para movernos y crear lo que teniamos como objetivo.



         * METODOLOGÍA

             * _Como moverse en el shell de Linux_
                 
                 * El sistema de archivo de Linux es complejo a la vez que sencillo ya que solo tienes que aprender los comandos para moverte entre ellos puedes manejar de todos los tipos de archivos ejecutables


             * _LISTA DE COMANDOS_

                 * ls      --> Lista archivos y carpetas del directorio
                 * ls - l  --> Lista los archivos y carpetas con toda la información de cada uno
                 * ls - lh --> ista los archivos y carpetas con la información legible para humanos
                 * cd      --> Es el acronimo de "Change Directory" como argumento requiere la ruta
                 * cd ..   --> Nos sirve para volver un directorio "atrás"
                 * clear   --> limpia el texto en la terminal
                 * mdkir   --> Crear un directorio (carpeta)
                 * rm      --> (Remove) sirve para eliminar documentos
                 * rm -rf  --> Sirve para eliminar de formula recursiva


             * _Configuracion del entorno de desarrollo_

                 * **1.- Instalar NASM** (Netwide Assembler) el cual es un ensamblador para arquitectura de x86 y uno de los ensambladores mas populares para Linux, para ellos ejecutar el siguiente comando en la Shell:

                 * `sudo apt install nasm`

                 * **2.- Instalar build-essential**: build-essential es una paquetería que contiene todos lo componentes necesario para compilar softwares en Linux, contiene básicamente la colección del compilador GNU/g++ y algunas otras librerías necesarias para compilar software. Se instala con en siguiente comando:

                 * `sudo apt-get install build-essential`

                 * Hecho lo anterior ya se tiene todo listo para correr un programa el ensamblador

                 * **3.- Instalar en editor de código** (en este caso se utilizara VisualStudioCode)

                 * Para la instalacion de VS es muy sencillo la que en Linux hay un apartado con las aplicaciones mas utilizadas seria la Ubuntu Software en la cual se puede encontrar el VS e instalar como si fuera una app en el Android.

                 * Y ya esta todo listo para poder empezar a programar en VS, por ejemplo con el siguiente código:

                 * ![image](https://user-images.githubusercontent.com/111896058/218649691-779e949e-b448-4e9b-9b47-25b217abb445.png)


             * _Para su ejecucion:_

                 * Crear un archivo con la extensión .asm con el código en ensamblador

                 * Una vez hecho el código compilar el archivo .asm a código objeto con el siguiente comando:

                 * `nasm -f elf64 nombre-archivo.asm`

                 * Lo anterior generara un archivo con extensión .o que ahora deberá ser convertido a un ejecutable, para ello se deberá usar el siguiente comando:
                 * `ld -o nombre-archivo nombre-archivo.o`

                 * Ahora tenemos un archivo con el nombre "nombre_archivo" que esta listo para ser ejecutado como a continuacion:

                 * `./nombre_archivo`

         * RESULTADOS

             * Como resultado se obtuvieron los archivos de ensamblador, objeto y el ejecutable .asm, .o y ejecutable la cual imprimio el mensaje en la pantalla que gracias a una aplicacion de herramienta para mejorar efectos visuales de la ejecucion.


             * ![image](https://user-images.githubusercontent.com/111896058/218646626-a9bee939-97e3-4671-ae0f-7ca23d855315.png)



         * ANÁLISIS

             * El objetivo planteado se cuplio ya que se aprendio el proceso de como moverse en Linux y las bases del lenguaje ensamblador.



         * CONCLUSIONES


             * Para concluir en la practica se obtubo el manejo basico para navegar entre archivos, se vio como crear una manera correcta de hacer un entorno de trabajo para crear el programa en lenguaje ensamblador.


         * REFERENCIAS

             * Código de Ensamblador - Hola Mundo en Ensamblador para LINUX y Procesadores x86. (s. f.). [https://www.lawebdelprogramador.com/codigo/Ensamblador/6228-Hola-Mundo-en-Ensamblador-para-LINUX-y-Procesadores-x86.html](https://www.lawebdelprogramador.com/codigo/Ensamblador/6228-Hola-Mundo-en-Ensamblador-para-LINUX-y-Procesadores-x86.html)






* ## UNIDAD 2

    * ### PRACTICA 1

        * [SUMADOR EN MINECRAFT (Link del video)](https://youtu.be/t8mqaGkXwt8)

        * En esta practica se hizo un medio sumador en Minecraft.
        

        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220245233-62fb1502-6759-4a26-b0c2-8dc4e5252376.png"></p>

            * Este es el sumador realizado en Minecraft como se puede observar, la vista general presentada se realizo una representación de una compuerta lógica XOR y una AND. 

 
        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220246028-a275df0b-e7b1-4f22-a996-4780c824413e.png"></p>

            * En esta vista se puede apreciar de mejor forma las dos lamparas que serán la salidas.


        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220246365-a42bacd6-9d32-43ce-a3bc-64f627b52c18.png"></p>

            * Hay dos entradas la A y B y la salida CR es el Carrier que resulta de la compuerta AND. 

        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220247290-860dc2dc-37bd-4b21-b811-310dbe9ab5d2.png"></p>

            * Ahora se prueba activar una palanca la cual seria que la entrada A es 1 y la B es 0 y se puede observar que la lampara que sale del XOR es la que enciende.

        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220247493-af05c9f8-6954-4812-8b9a-cd37f7dc710f.png"></p>

            * Al activar la palanca B en 1 y la A en 0 se enciende de igual forma la lampara XOR.


        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220248834-8f6065ac-8f1e-4a70-8614-946842cec2db.png"></p>

            * Al tener ambas entradas en 1 se enciende la lampara del Carrier.

        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220248966-cc14940d-d637-4ba2-876b-4defba5c62a4.png"></p>

            * Al final probamos en no mandar nada ósea tener ambas entradas en 0 y no se encenderá ninguna lampara.


        * <p align="center"><img width="760" src="https://user-images.githubusercontent.com/111896058/220249182-b671c923-2a84-4774-92bd-a06b017cbb29.png"></p>

            * Y eso seria todo de como es el funcionamiento de esta representación de compuertas lógicas.



    * ### PRACTICA 2

        * RESUMEN

             * 


         * OBJETIVO

             * 



         * INTRODUCCIÓN

             * 


         * METODOLOGÍA

             * _Como moverse en el shell de Linux_
                 
                 

         * RESULTADOS

             * 



         * ANÁLISIS

             * .



         * CONCLUSIONES


             * 


         * REFERENCIAS

             * 





* ## UNIDAD 3

* ## UNIDAD 4