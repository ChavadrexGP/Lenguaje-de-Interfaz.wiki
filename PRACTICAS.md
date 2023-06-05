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

             * En la practica se vio el uso de el ensamblador en la terminal de Linux y se probo la funcionalidad con un simple mensaje de "Hola mundo,  nos gusta programar!"


         * OBJETIVO

             * Instalar las paqueterías para lenguaje ensamblador y aprender lo básico de un programa en ensamblador.



         * INTRODUCCIÓN

             * En introducción el ensamblador es el lenguaje de bajo nivel por excelencia el cual es y fue la base para la creación de programas y desarrollo de la lógica de los aprendices. Tiene un gran control con los registros del procesador y es lo que nos hará aprender como funciona todo.


         * METODOLOGÍA

             * _Instalación de paqueterías_

                 * Primero se abre una termina en Linux y después se escribirá `sudo apt install nasm` despues ingresas la contraseña y se ejecutara la instalación. NASM es un ensamblador de plataformas, es decir un programa que convierte el código fuente en lenguaje ensamblador en código objeto.

                 * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/220257736-3942aa5e-8486-415f-8580-62163c59e380.png"></p>   

             * _Creación de código_

                 * Despues se creara el archivo .asm (ensamblador) con el codigo necesario para hacer lo que se requiere para la practica 


                 * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/220257965-182a3986-3f99-4a64-8e1f-7ce949510ecc.png"></p>  
 

                 * En arquitecturas Intel (que será la elegida por nosotros) podemos distinguir un total de 8 registros:

                     * **EAX (Extended Accumulator Register)** – Destacamos dos funcionalidades de uso común para este tipo de registro: Almacenar el valor de retorno de una función y utilizarlo como contenedor para resolver sencillas operaciones matemáticas. Es un registro volátil, dado que su valor no es almacenado. A pesar de que se establezca el valor de retorno de una función al contenido del mismo.

                     * **EBX (Extended Base Register)** - Suele utilizarse como apoyo para acelerar el cálculo de operaciones. Es un registro no volátil.
                     * **ECX (Extended Counter Register)** – Registro volátil que puede ser utilizado como contador de bucle o contenedor de parámetros que sean pasado a funciones
                     * **EDX (Extended Data Register)** – Registro volátil usado mayormente como parámetro para funciones. Normalmente se usa también para almacenar variables a corto plazo dentro de una función.
                     * **ESI (Extended Source Index)**– Registro no volátil que normalmente es usado como puntero. Es utilizado por aquellas funciones que requieren un origen y un destino para los datos que se utilizan. Apuntando este al origen en todo momento.
                     * **EDI (Extended Destination Index)** - Al igual que el registro ESI, es no volátil y usado como puntero, a diferencia de que este apunta al destino siempre.
                     * **EBP (Extended Base Pointer)** – Registro no volátil con dos usos comunes según el compilador que utilicemos, así puede desempeñar el papel de un registro como otro cualquiera o ser el puntero al marco de pila.
                     * **ESP (Extended Stack Pointer)** – Almacena un puntero a la parte inferior de la pila. Tras ejecutar una función el valor que tenía el registro al principio debe de coincidir con el asociado tras la función
                     * **EIP (Extended Instruction Pointer)**

                     * **MOV EBX, EDX :** En éste caso mueve la totalidad del registro DX a la totalidad del registro BX, en éste caso se está trabajando con los registros en forma extendida (32 bits), pero hay que tener precaución ya que el procesador 8086 no interpretará correctamente ésta instrucción (El procesador 8086 es obsoleto por ésta desventaja y otras más, por ejemplo sólo puede direccionar 1 MB), además el debug no puede interpretar ésta instrucción.
                     * **mov:** Es una abreviatura para “move” y sirve para mover un valor.
                     * **int:** Indica al procesador que se quiere realizar una interrupción del sistema.
                     * **0x80:** Es un numero hexadecimal que indica que se quiere realizar una llamada al sistema.
     
             * _Continuación de la ejecución del programa_

                 * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/220257884-0effa627-15a9-4829-8c51-b18ae809d614.png"></p>  


                 * Una vez que estamos dentro de la ruta ahora ingresaremos el primer código que es `nasm -f elf64 hola.asm` y damos enter. La instrucción “-f” especifica el formato del archivo objeto que se generara. El “elf64” solo dice que el formato será un archivo para sistemas de 64 bits. 

                 * Despues escribimos `ld -o hola hola.o` y damos enter. La “ld” es para utilizar un enlazador que enlaza objetos y bibliotecas para crear un archivo ejecutable. 

                 * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/220257908-7f9dc167-24db-433e-95c5-0665606c6b65.png"></p>                   

                 * Al final lo que queda es escribir ./hola para que nos ejecute nuestro archivo llamado "hola" que nos creó y muestre el mensaje en la consola.


                 * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/220257924-b21f0462-929d-4009-9611-e5c5bc180b15.png"></p>  


         * RESULTADOS

             * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/220257945-ffecd885-7acc-4d08-a116-515fa04da986.png"></p>  

             * Despues de que s ejecutaron los pasos anteriormente mencionados podremos ver exitosamente el mensaje que queremos mostrar que creamos en el ensamblador



         * ANÁLISIS

             * En esta practica introductoria al mundo del lenguaje ensamblador es fácil de realizar ya que solo imprime un mensaje el cual aparece en la consola de Linux.



         * CONCLUSIONES


             * Para concluir esta practica podemos decir que el lenguaje ensamblador es el inicio de toda lógica para el desarrollo de aplicaciones ya que trabaja directamente con los registros del procesador.


         * REFERENCIAS

             *  Código de Ensamblador - Hola Mundo en Ensamblador para LINUX y Procesadores x86. (s. f.).[https://www.lawebdelprogramador.com/codigo/Ensamblador/6228-Hola-Mundo-en-Ensamblador-para-LINUX-y-Procesadores-x86.html](https://www.lawebdelprogramador.com/codigo/Ensamblador/6228-Hola-Mundo-en-Ensamblador-para-LINUX-y-Procesadores-x86.html)

            * Principios en ensamblador. (s. f.).[https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html ](https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html )

            * Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (s. f.).[https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos)


    * ### PRACTICA 3

         * RESUMEN

             * La practica se trata de sumar dos digitos e imprimirlos en la pantalla


         * OBJETIVO

             * El hacer funcional el sumar dos digitos.



         * INTRODUCCIÓN

             * En este reporte se presentara la suma de dos digitos el cual se mostrara en la pantalla es una cosa simple para seguir practicando.



         * METODOLOGÍA

             * _Codigo_

             * El codigo mostrado se realizo en un archivo .asm

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221333961-27a5c9db-039e-4ad3-99df-0cb50a65bc50.png"> </p>

             * El codigo tiene la misma estructura la parte que hace la operacion, y la que imprime en la pantalla el resultado y su distingida forma de finalizar el ejercicio


         * RESULTADOS

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221336156-34ebc840-cbdf-49dd-b72e-759975485d3a.png"> </p>



         * ANÁLISIS

             * En esta practica se realizo lo basico de una suma de 2 digitos. 



         * CONCLUSIONES


             * Para concluir en esta practica el ensamblador tiene muchas cosas peculiares y a la hora de hacer la practica se puede complicar de muchas formas.


         * REFERENCIAS

            * Principios en ensamblador. (s. f.).[https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html ](https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html )

            * Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (s. f.).[https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos)

            * Ensamblador en entorno Linux. (s. f.). webs. [https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf](https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf) 


    * ### PRACTICA 4

         * RESUMEN

             * La practica se trata de restar dos digitos e imprimirlos en la pantalla es similar a la practica anterior solo cambian algunos comandos.


         * OBJETIVO

             * El hacer funcional el restar dos digitos.



         * INTRODUCCIÓN

             * En este reporte se presentara la resta de dos digitos el cual se mostrara en la pantalla es un codigo similar al anterior practica ya que solo cambian agunas cosas que hace que el ensamblador haga la resta.



         * METODOLOGÍA

             * _Codigo_

             * El codigo mostrado se realizo en un archivo .asm


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221338141-2d1505a1-ef01-40d9-a863-e8b469a9f7b8.png"> </p>

             * El codigo tiene la misma estructura de la practica anterior ya que seria la parte contraria a la suma.


         * RESULTADOS

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221338174-0a584d89-3140-427c-a556-1aa1d3215d76.png"> </p>



         * ANÁLISIS

             * En esta practica se realizo lo basico de una resta de 2 digitos y que con pocos cambios puede hacer muchas cosas distintas. 



         * CONCLUSIONES


             * Para concluir en esta practica la resta realizada es una resta simple y es lo basico para un programa en ensamblador asi como el anterior ejercicio.


         * REFERENCIAS

            * Principios en ensamblador. (s. f.).[https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html ](https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html )

            * Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (s. f.).[https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos)

            * Ensamblador en entorno Linux. (s. f.). webs. [https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf](https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf) 


    * ### PRACTICA 5

         * RESUMEN

             * La practica se trata de multiplicar dos digitos e imprimirlos en la pantalla


         * OBJETIVO

             * MUltiplicar dos digitos con el lenguaje ensamblador


         * INTRODUCCIÓN

             * En este reporte se presentara la multiplicacion de dos digitos los cuales se imprimiran en la pantalla



         * METODOLOGÍA

             * _Codigo_

             * El codigo mostrado se realizo en un archivo .asm

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221338236-922542bc-544c-4189-aad6-c99631be4cdd.png"> </p>

             * El codigo almacena primero los digitos a multiplicar y se continua con lo basico para imprimir el resultado y terminar la practica 
             
             * **MUL**. El ensamblador asume que el multiplicando sera del mismo tamaño que el del multiplicador, por lo tanto multiplica el valor almacenado en el registro que se le da como operando por el que se encuentre contenido en AH si el multiplicador es de 8 bits o por AX si el multiplicador es de 16 bits.


         * RESULTADOS

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221338253-bbf7d7ab-ecba-444f-8c19-52ca7b621fe1.png"> </p>



         * ANÁLISIS

             * En la practica se hicieron nuevas cosas para poder multiplicar dos digitos y se utilizaron nuevos codigos como el `mul` 



         * CONCLUSIONES


             * Para concluir en esta practica se aplicaron instrucciones nuevas que ayudaron a poder multiplicar los dos digitos y asi poder hacer la practica con exito.


         * REFERENCIAS

            * Principios en ensamblador. (s. f.).[https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html ](https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html )

            * Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (s. f.).[https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos)

            * Ensamblador en entorno Linux. (s. f.). webs. [https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf](https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf) 


    * ### PRACTICA 6

         * RESUMEN

             * La practica de dividir dos digitos los cuales se añaden nuevas instrucciones para poder maniobrar los registros.


         * OBJETIVO

             * Hacer que dos digitos se dividan con exito.



         * INTRODUCCIÓN

             * En este reporte se muestra la division de dos digitos los cuales se almacenan en los registros **bx** y **dx**



         * METODOLOGÍA

             * _Codigo_

             * El codigo mostrado se realizo en un archivo .asm


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221338431-c86be1ab-eedb-4a27-a3a3-a0b52ad53da0.png"> </p>

             * El codigo implementa una nueva instruccion la cual es el `div` y continua con la forma de imprimir el resultado y para terminar el codigo

             * **DIV**. El divisor puede ser un byte o palabra y es el operando que se le da a la instrucción. Si el divisor es de 8 bits se toma como dividendo el registro de 16 bits AX y si el divisor es de 16 bits se tomara como dividendo el registro par DX:AX, tomando como palabra alta DX y como baja AX

             * Ademas de utilizar el **XOR** el cual su función es efectuar bit por bit la disyunción exclusiva lógica de los dos operandos. 

         * RESULTADOS


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/221338455-cd3258cf-652d-4552-a88f-9649a1d48212.png"> </p>



         * ANÁLISIS

             * En esta practica se dividio dos digitos de forma satisfactoria implementando nuevas funciones o codigos de ensamblador.



         * CONCLUSIONES


             * Para concluir, en esta practica se avanzo un poco con nuevas cosas para poder dividir dos digitos en el ensamblador
y al parecer se realizo la operacion de forma exitosa.


         * REFERENCIAS

            * Principios en ensamblador. (s. f.).[https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html ](https://seguesec.blogspot.com/2011/01/principios-en-ensamblador.html )

            * Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (s. f.).[https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos)

            * Ensamblador en entorno Linux. (s. f.). webs. [https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf](https://webs.um.es/einiesta/miwiki/lib/exe/fetch.php?media=asm-linux.pdf) 


    * ### PRACTICA 7 (Desplazamiento derecha y izquierda)

         * RESUMEN

             * En esta practica se trata de el desplazamiento a la izquierda y derecha en el registro que se recorre de bit por bit

         * OBJETIVO

             * Hacer el recorrido en la pila del registro bit por bit a la izquierda y derecha


         * INTRODUCCIÓN

             * En este reporte se realiza el desplazamiento tanto a la izquierda como a la derecha se hace el recorrido en la pila como se muestra en la siguiente imagen de ejemplo el como graficamente funciona este codigo.

             * <p align="center"> <img width="450" src="https://user-images.githubusercontent.com/111896058/222873911-043db3c4-0aff-4520-9539-43d8b3d1a33c.png"> </p>


         * METODOLOGÍA

             * _Codigo_

             * El codigo mostrado se realizo en un archivo .asm

             * DESPLAZAMIENTO A LA DERECHA

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222872696-8b19968b-ebb1-4bef-815f-bb63fd0b6f97.png"> </p>

             * El codigo se implemento las cosas basicas para imprimir y recibir pero con ligeros cambios como la seccion para poder hacer un salto de linea en la terminal el cual esta en la parte superior el `.data`.

             * **SHR**. Utilice SHR para desplazar el operando de la izquierda, que es siempre tratado como sin signo. El número de bits a desplazar viene dado por el operando de la derecha, interpretado como un valor entero entre 0 y 32.

             * El uso del `shr` es para poder desplazarnos a la derecha del registro y como el codigo dice antes el `shr` indica que se desplazara 2 lugares a la derecha.

             * DESPLAZAMIENTO A LA IZQUIERDA

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222872729-287c1188-cc7e-4d05-8be7-0e47558fd55f.png"> </p>

             * El codigo se implemento lo mismo para imprimir y recibir pero con ligeros cambios como la seccion para poder hacer un salto de linea en la terminal el cual esta en la parte superior el `.data`.

             * **SHL**. Utilice SHL para desplazar el operando de la izquierda, que es siempre tratado como sin signo. El número de bits a desplazar viene dado por el operando de la derecha, interpretado como un valor entero entre 0 y 32.

             * El uso del `shl` es para poder desplazarnos a la izquierda del registro y como el codigo dice antes el `shl` indica que se desplazara 2 lugares a la izquierda.


         * RESULTADOS


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222873503-347f2eba-31d8-4d64-ae29-d35f9b2e5743.png"> </p>

             * El resultado del desplazamiento a la derecha

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222873533-2a316587-95e7-40c1-a90a-df4b0bd9692f.png"> </p>

             * El resultado del desplazamiento a la izquierda

         * ANÁLISIS

             * En esta practica vio como se comporta el desplazamiento de bit por bit en la pila de registros lo cual es una manera de multiplicar un operando, interpretado con signo, por una potencia de 2 y de la misma forma en division dependiendo si va a la izquierda o derecha.



         * CONCLUSIONES


             * Para concluir, en la practica se vio una manera de hacer multiplicaciones y divisiones de base 2 en la pila de los registros a traves del desplazamiento.


         * REFERENCIAS

            * SHL. (s. f.). ehu. (http://www.sc.ehu.es/sbweb/webcentro/automatica/web_avr/archivos/Ensamblador%20AVRs/operadores/shl.htm)

            * SHR.(s. f.) ehu. [http://www.sc.ehu.es/sbweb/webcentro/automatica/web_avr/archivos/Ensamblador+AVRs/operadores/shr.htm](http://www.sc.ehu.es/sbweb/webcentro/automatica/web_avr/archivos/Ensamblador+AVRs/operadores/shr.htm). 

            * Ensamblador. (s. f.). Microsoft Word - Esamblador 8086.doc. [https://www.cs.buap.mx/~mgonzalez/asm_mododir2.pdf](https://www.cs.buap.mx/~mgonzalez/asm_mododir2.pdf)


    * ### PRACTICA 8

         * RESUMEN

             * La practica consta de hacer la rotacion a la izquierda, las rotaciones a la izquierda **(ROL y RCL)** desplazan a la izquierda los bits del registro designado. Las instrucciones de rotación a la izquierda estipulan datos lógicos (sin signo) y aritméticos (con signo)

         * OBJETIVO

             * Realizar la rotacion hacia la izquierda en la pila del registro


         * INTRODUCCIÓN

             * En este reporte se realiza la rotacion a la izquierda de la pila y las rotaciones a la izquierda (ROL y RCL) desplazan a la izquierda los bits del registro designado. 


         * METODOLOGÍA

             * _Codigo_

             * El codigo mostrado se realizo en un archivo .asm


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222872768-9e73ec44-c5d2-4e91-81ce-ff0eb281f80d.png"> </p> <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222872795-208bc292-8b1e-47bc-ab87-4606b34c7107.png"> </p>


             * El codigo implementa la base para mostrar mensaje y recibir ademas de la seccion `.data` la cual en esa seccion se implementa el salto de linea y la reutilizacion del hola mundo para poder hacer un mesaje con mas contenido.

             * **ROL**. El ROL desplaza el bit de mas a la izquierda del BL a la posición vacante de mas a la derecha. La segunda y tercera operaciones ROL realizan la rotación de los tres bits de mas a la izquierda.

 

         * RESULTADOS


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222873574-90a4df44-d34b-4a20-9b8a-1e85dc0b53f9.png"> </p>



         * ANÁLISIS

             * En esta practica se roto a la izquierda del registro para obtener el resultado que se hizo 128 veces la rotacion



         * CONCLUSIONES


             * Para concluir, en la practica de realizo con exito la rotacion a la izquierda del registro. 


         * REFERENCIAS


            * J., & Profile, V. M. C. (s. f.). Ensamblador I: 6.4. CORRIMIENTO Y ROTACION. [http://ensam1.blogspot.com/2005/09/64-corrimiento-y-rotacion.html](http://ensam1.blogspot.com/2005/09/64-corrimiento-y-rotacion.html)

            * Ensamblador. (s. f.). Microsoft Word - Esamblador 8086.doc. [https://www.cs.buap.mx/~mgonzalez/asm_mododir2.pdf](https://www.cs.buap.mx/~mgonzalez/asm_mododir2.pdf)



    * ### PRACTICA 9

         * RESUMEN

             * La practica consta de hacer la rotacion a la derecha, las rotaciones a la derecha **(ROR y RCR)** desplazan a la derecha los bits en el registro designado. Las instrucciones de rotación a la derecha estipulan datos lógicos (sin signo) o aritméticos (con signo)

         * OBJETIVO

             * Realizar la rotacion hacia la derecha en la pila del registro


         * INTRODUCCIÓN

             * En este reporte el ROR provoca que la bandera de acarreo participe en la rotación. Cada bit que se desplaza fuera de la derecha se mueve al CF y el bit del CF se mueve a la posición vacante de la izquierda. 


         * METODOLOGÍA

             * _Codigo_

             * El codigo mostrado se realizo en un archivo .asm


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222872862-fa9dbc72-dff0-4e42-9c12-50016e27d74f.png"> </p> <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222872894-5ebff395-4e57-41ec-8ae7-2115cb1e1f47.png"> </p>

             * El codigo implementa la base para mostrar mensaje y recibir ademas de la seccion `.data` la cual en esa seccion se implementa el salto de linea y la reutilizacion del hola mundo para poder hacer un mesaje con mas contenido.

             * **ROR**. El ROR desplaza el bit de mas a la derecha del BH a la posición vacante de mas a la izquierda. La segunda y tercera operaciones ROR realizan la rotación de los tres bits de mas a la derecha.

         * RESULTADOS


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/222873610-bf496cb1-5981-4345-ba91-247797081d9b.png"> </p>


         * ANÁLISIS

             * En esta practica se realizo la rotacion a la derecha del registro hasta el 128.



         * CONCLUSIONES


             * Para concluir, se roto hacia la derecha exitosamente hasta el 128 que se tiene que convetir en el numero ASCII y es la p.


         * REFERENCIAS

             * J., & Profile, V. M. C. (s. f.). Ensamblador I: 6.4. CORRIMIENTO Y ROTACION. [http://ensam1.blogspot.com/2005/09/64-corrimiento-y-rotacion.html](http://ensam1.blogspot.com/2005/09/64-corrimiento-y-rotacion.html)

            * Ensamblador. (s. f.). Microsoft Word - Esamblador 8086.doc. [https://www.cs.buap.mx/~mgonzalez/asm_mododir2.pdf](https://www.cs.buap.mx/~mgonzalez/asm_mododir2.pdf)



* ## UNIDAD 3

    * ### PRACTICA 1

         * RESUMEN

             * En la practica se aprendio a utilizar el AND



         * OBJETIVO

             * Utilizar el AND en un codigo en ensamblador


         * INTRODUCCIÓN

             * En la practica se utilizo el AND y hacer una operacion simple con el mismo


         * METODOLOGÍA

             * _El codigo es:_

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233762135-1ab562cd-b9d3-4b59-924f-93273e0583d6.png"> </p>

             * Propósito: Realiza la conjunción de los operandos bit por bit.

             * Sintaxis:

                * AND destino, fuente

             * Con esta instrucción se lleva a cabo la operación "y" lógica de los dos operandos:


                        Fuente Destino | Destino
                        --------------------------
                        1 1 | 1
                        1 0 | 0
                        0 1 | 0
                        0 0 | 0
             
             * El resultado de la operación se almacena en el operando destino.

         * RESULTADOS

             * El resultado es:

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763456-3a2c080a-6dc7-4ce9-aa64-82e42b7dfa7e.png"> </p>


         * ANÁLISIS

             * El objetivo planteado se cuplio ya que se aprendio el uso de ADN en un codigo en ensamblador


         * CONCLUSIONES


             * El uso del AND en esta practica se utilizo exitosamente

         * REFERENCIAS

             * Las instrucciones del ensamblador. (s. f.-b).[ https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino]( https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino)



    * ### PRACTICA 2

         * RESUMEN

             * Se utilizo el OR para hacer unas operaciones sencillas aqui en ensamblador



         * OBJETIVO

             * Utilizar el OR en una operacion en un codigo


         * INTRODUCCIÓN

             * EN la practica se vera el uso del OR en un codigo ensamblador


         * METODOLOGÍA

             * _Y el codigo es el siguiente_


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763467-5bb2389d-b078-4041-b8cc-d1348cbf977a.png"> </p>

             * Propósito: OR inclusivo lógico

             * Sintaxis:

                 * OR destino, fuente

             * La instrucción OR lleva a cabo, bit por bit, la disyunción inclusiva lógica de los dos operandos:


                      Fuente Destino | Destino
                      --------------------------
                      1 1 | 1
                      1 0 | 1
                      0 1 | 1
                      0 0 | 0

         * RESULTADOS

             * El resultado es:


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763475-e262a53b-96d9-442f-a21f-9a5954bb38d2.png"> </p>


         * ANÁLISIS

             * El objetivo planteado se cuplio ya que se aprendio el uso del OR en un codigo en ensamblador

         * CONCLUSIONES


             * El OR se implemento correctamente justo como en la practica anterior en AND

         * REFERENCIAS

             * Las instrucciones del ensamblador. (s. f.-b).[ https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino]( https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino)


    * ### PRACTICA 3

         * RESUMEN

             * La practica es para poder identificar si el numero es par o impar utilizando los saltos ya aprendidos anteriormente



         * OBJETIVO

             * Poder obtener si el numero es par o impar


         * INTRODUCCIÓN

             * En la practica se trabajo con saltos para poder comparar si el numero ingresado es par o impar


         * METODOLOGÍA

             * _Codigo_

             * El codigo que se realizo en `.asm` para saber cual es el par e impar es: 


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233762628-f67bd92c-c62d-477f-a309-85be4b57de39.png"> </p>


             

         * RESULTADOS

             * El resultado obtenido es siguiente


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233762928-786c6b42-3021-4cac-a2bf-b7569b8fc4fb.png"> </p>


         * ANÁLISIS

             * Se logro completar el objetivo al hacer esta practica que nos dejo ver cual numero es par e impar


         * CONCLUSIONES


             * La practica es sencilla pero funcional ya que ayuda a ver cual numero es par o impar

         * REFERENCIAS

             * Las instrucciones del ensamblador. (s. f.).[https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.](https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.)
             
             * Las instrucciones del ensamblador. (s. f.-b).[ https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino]( https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino)


    * ### PRACTICA 4

         * RESUMEN

             * La practica del if es para ver como son las condiciones aqui en el ensamblador



         * OBJETIVO

             * Realizar un if para ver si se cumple la condicion en la practica


         * INTRODUCCIÓN

             * Se vera el codigo de un if basico que basicamente esta relacionado con saltos 


         * METODOLOGÍA

             * _El codigo es:_



             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763295-3afcca01-2c94-4996-92ac-e16aca2db3c7.png"> </p>

             

         * RESULTADOS

             * Logrando el resultado de:



             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763316-866eb7ca-dfeb-45fe-be3a-c0614517b94f.png"> </p>


         * ANÁLISIS

             * La estructura del if es distinta a todo lo conocido en otros lenguajes y se utiliza los saltos con condiciones para lograrlo


         * CONCLUSIONES


             * Se cumplio el objetivo de hacer un if y que mostrara el resultado despues de pasar la condicion

         * REFERENCIAS

             * Las instrucciones del ensamblador. (s. f.).[https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.](https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.)


    * ### PRACTICA 5

         * RESUMEN

             * Esta practica es casi la misma que la anterior ya que solo se le agrega la funcion Else la cual es cuando la condicion if no se cumplio.



         * OBJETIVO

             * Que la funcion if no se cumpla y la funcion else entre en accion 


         * INTRODUCCIÓN

             * En la practica se vera como el if no se cumple y la duncion else se ejecuta que en pocas palabras se utilizo un salto condicional.


         * METODOLOGÍA

             * _El codigo es el siguiente:_


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763355-26af2580-6781-4660-84b6-988e15afdf8f.png"> </p>

             

         * RESULTADOS

             * Y al ejecutarse el Else salio de resultado 0 ya que esa es la condicion dada



             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763336-80fc8561-1bb2-41fe-ac76-4bdc27f63c18.png"> </p>


         * ANÁLISIS

             * Se cumplio el utilizar el else conjunto al if en ensamblador solo se agregaron unos pocos pasos mas


         * CONCLUSIONES


             * Se realizo exitosamente el conjunto de If/Else en esta practica asi da mucha capacidad para hacer mas cosas en ensamblador 

         * REFERENCIAS

             * Las instrucciones del ensamblador. (s. f.).[https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.](https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.)

    * ### PRACTICA 6

         * RESUMEN

             * La practica es realizar un ciclo for en ensamblador el cual se utilizo varios elementos nuevos y ya utilizados en esta unidad



         * OBJETIVO

             * Hacer un ciclo for en ensamblador 


         * INTRODUCCIÓN

             * En este caso el ciclo for se utilizo para hacer  una sumatoria de numeros de solo un bit


         * METODOLOGÍA

             * _Y el codigo es:_

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763400-da3d7111-5a47-46fa-918e-b4f175cb9359.png"> </p>

             * Propósito: Generar un ciclo en el programa.

             * Sintaxis:

                 * LOOP etiqueta

                 * La instrucción loop decrementa CX en 1, y transfiere el flujo del programa a la etiqueta dada como operando si CX es diferente a 1.
              

         * RESULTADOS

             * Como resultado de la sumatoria del numero 3 es el siguiente:


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/233763411-1827ef64-4fb8-416c-afa2-73aa097bce9a.png"> </p>

             * El cual seria sacar el factorial del numero dado


         * ANÁLISIS

             * En la practica se realizo la sumatoria del numero gracias al ciclo for


         * CONCLUSIONES


             * Se logro todo lo que teniamos que hacer en esta practica implementado varias cosas ya conocidas

         * REFERENCIAS

             * Las instrucciones del ensamblador. (s. f.).[https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.](https://moisesrbb.tripod.com/unidad5.htm#:~:text=Instrucci%C3%B3n%20JE%20(JZ)&text=Salta%20si%20es%20igual%20o,realiza%20si%20ZF%20est%C3%A1%20activada.)
             
             * Las instrucciones del ensamblador. (s. f.-b).[ https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino]( https://moisesrbb.tripod.com/unidad4.htm#:~:text=Instrucci%C3%B3n%20AND,los%20operandos%20bit%20por%20bit.&text=Con%20esta%20instrucci%C3%B3n%20se%20lleva,Fuente%20Destino%20%7C%20Destino)


    * ### PRACTICA 7

         * RESUMEN

             * En la practica se realiza un procedimiento la cual es u conjunto de instrucciones que realizan una tarea y preferentemente solo una que se ha de utilizar en más de una ocasión pero se declara una sola vez en el código fuente.


         * OBJETIVO

             * Hacer un procedimiento en ensamblador 


         * INTRODUCCIÓN

             * En este caso el procedimiento se guarda en memoria cuando se ensambla y ejecuta y entonces puede ser llamado tantas veces como sea necesario, ahorrando espacio y facilitando el desarrollo de software gracias a que permite organizarlo.


         * METODOLOGÍA

             * _Y el codigo es:_

             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/235285376-4f04fc34-199a-470a-b758-22c0c71db10a.png"> </p>

             * Los procedimientos deben ser cortos, de no más de una o dos páginas.

              

         * RESULTADOS

             * Como resultado del procedimento es:


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/235285405-ca9f7e36-7074-4a50-b92d-e0fd85f89f5c.png"> </p>




         * ANÁLISIS

             * En la practica el procedimiento mas de una vez solo declarandolo usa sola vez como dice en la explicacion ahorrandonos memoria.

         * CONCLUSIONES


             * EL procedimiento es una buena herramienta para llamar a otro, y este a su vez a otro y así sucesivamente


         * REFERENCIAS

             * Procedimientos Y Macros En Lenguaje Ensamblador | Monografías Plus. (s. f.). [https://www.monografias.com/docs/Procedimientos-Y-Macros-En-Lenguaje-Ensamblador-FKAL9CYMZ](https://www.monografias.com/docs/Procedimientos-Y-Macros-En-Lenguaje-Ensamblador-FKAL9CYMZ)
             



    * ### PRACTICA 8

         * RESUMEN

             * La practica es realizar una macro que es un símbolo definido por el usuario que representa un bloque de una o más líneas fuente de ensamblador.


         * OBJETIVO

             * Completar la macro realizada

         * INTRODUCCIÓN

             * Una vez tengas definida una macro tú puedes usarla en tu programa como una directiva de ensamblador o como un mnemónico de ensamblador.


         * METODOLOGÍA

             * Estas directivas permiten al usuario definir macros.
 
             * Estas directivas son las siguientes: 
             
                 * ENDM 
                 * ENDR
                 * EXITM
                 * LOCAL
                 * MACRO
                 * REPT 
                 * REPTC 
                 * REPTI.


             * _Y el codigo es:_


             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/235285427-003512e1-b788-4148-bba1-20f5334c167e.png"> </p>


             * Sintaxis
 
                 * ENDM
                 * ENDR
                 * EXITM
                 * LOCAL symbol [,symbol] ...
                 * name MACRO [argument] ...
                 * REPT expr
                 * REPTC formal, actual
                 * REPTI formal, actual [, actual] ...
  
            * Parámetros

                * **actual:** Cadena que se va a cambiar.
                * **argument:** Nombre de argumento simbólico.
                * **expr:** Una expresión.
                * **formal:** Argumento en el cual cada carácter de "actual" (REPTC) o cada "actual" (REPTI) es sustituido.
                * **name:** Nombre de la macro.
                * **symbol:** Símbolo local a la macro.



         * RESULTADOS

             * Y el resultado de la macro es la siguiente:



             * <p align="center"> <img width="750" src="https://user-images.githubusercontent.com/111896058/235285442-85427900-eb0a-4f5b-a61e-6c30a654b796.png"> </p>




         * ANÁLISIS

             * Cuando el ensamblador encuentra una macro, busca su definición e inserta las líneas que la macro representa como si estuviesen incluidas en el archivo fuente en esa posición.



         * CONCLUSIONES


             * De la practica podemos obtener que una vez tengas definida una macro tú puedes usarla en tu programa como una directiva de ensamblador ya que es muy util y se puede usar en cualquier momento del ejercicio.

         * REFERENCIAS

             * DIRECTIVAS DE TRATAMIENTO DE MACROS. (s. f.). [http://www.sc.ehu.es/sbweb/webcentro/automatica/web_avr/archivos/Ensamblador%20AVRs/directivas/directivas_tratamiento_macros.htm](http://www.sc.ehu.es/sbweb/webcentro/automatica/web_avr/archivos/Ensamblador%20AVRs/directivas/directivas_tratamiento_macros.htm)


* ## UNIDAD 4

    * ### PRACTICA 1

         * RESUMEN

             * En esta practica se realiza el control de la pantalla de la terminal para mostrar mensajes personalizados y varias cosas.


         * OBJETIVO

             * Mostrar y modificar la pantalla de la terminal.



         * INTRODUCCIÓN

             * En este reporte estara documentado el codigo y el resultado de como se realizo la practica.



         * METODOLOGÍA

             * _Este es el codigo para mostrar y modificar cosas que la pantalla de la terminal_
                 

             * <p align="center"> <img width="750" src="https://github.com/ChavadrexGP/Lenguaje-de-Interfaz/assets/111896058/ca657285-a9e1-44c1-81bf-53c1402ef5f5"> </p>
            

         * RESULTADOS

             * Como resultado se obtuvieron la ejecucion del cambio o muestra de el mensaje en la terminal.


             * <p align="center"> <img width="750" src="https://github.com/ChavadrexGP/Lenguaje-de-Interfaz/assets/111896058/05e82fde-a707-424d-b4e3-c4e1cde205e4"> </p>


         * ANÁLISIS

             * El objetivo planteado se cuplio ya que se modifico la pantalla de la terminal a nuestro gusto.



         * CONCLUSIONES


             * Para concluir en la practica se obtubo el manejo de la pantalla de la terminal para mostrar mensajes personalizados.


         * REFERENCIAS

             * 1.10 Desplegado de mensajes en el monitor. (2018, 12 noviembre). Lenguajes de interfaz. [https://ittlenguajesdeinterfaz.wordpress.com/1-10-desplegado-de-mensajes-en-el-monitor/](https://ittlenguajesdeinterfaz.wordpress.com/1-10-desplegado-de-mensajes-en-el-monitor/)


