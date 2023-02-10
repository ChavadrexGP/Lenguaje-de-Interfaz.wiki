# Tema 1 Introduccion al lenguaje ensamblador #


*  ## 1.1 Importancia de la programacion en lenguaje ensmblador ##

     * ### _Lenguaje ensamblador_ ###

         * El lenguaje ensamblador o assembler (en inglés: assembler language y la abreviación asm) es un lenguaje de programación que se usa en los microprocesadores. Implementa una representación simbólica de los códigos de máquina binarios y otras constantes necesarias para programar una arquitectura de procesador y constituye la representación más directa del código máquina específico para cada arquitectura legible por un programador. Cada [arquitectura de procesador tiene su propio lenguaje ensamblador que usualmente es definida por el fabricante de hardware, y está basada en los mnemónicos que simbolizan los pasos de procesamiento (las instrucciones), los registros) del procesador, las posiciones de memoria y otras características del lenguaje. Un lenguaje ensamblador es por lo tanto específico de cierta [arquitectura de computador física (o virtual). Esto está en contraste con la mayoría de los lenguajes de programación de alto nivel, que idealmente son portables.

        <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217698917-597b8a95-0cac-43c9-b398-b4f06a0db520.png"/></p>


* ## 1.2 El procesador y sus registros internos ##

     * Los registros se encuentran dentro de cada microprocesador y su función es almacenar los valores de datos, comandos, instrucciones o estados binarios que ordenan qué dato debe procesarse, como la forma en la que se debe hacer. Un registro no deja de ser una memoria de velocidad alta y con poca capacidad.

    * ### _CPU o microprocesador_ ### 

<p align="center">
  <img src="https://user-images.githubusercontent.com/111896058/217981150-ae03def5-f62e-4c56-beaa-d61af5412c1d.png" width="350px"/></p>

* El microprocesador es el cerebro del ordenador, el que se encarga de analizar absolutamente toda la información que pasa por él en forma de unos y ceros. El procesador decodifica y ejecuta las instrucciones de los programas cargados en la memoria principal del ordenador y coordina y controla todos o casi todos los componentes, así como los periféricos conectados. La velocidad con la que procesa estas instrucciones una CPU se mide en ciclos por segundo o hertzios (Hz).

* La CPU no es más que un endemoniadamente complejo chip de silicio en el que hay millones de transistores y circuitos integrados instalados en él junto a una serie de pines o contactos que irán conectados al socket de la placa base.

* Además, las nuevas CPU del mercado no solamente tienen uno de estos chips físicamente hablando, sino que cuentan con varias unidades en su interior llamadas Núcleos o Cores. Cada uno de estos núcleos será capaz de procesador una instrucción a la vez, pudiendo así procesar tantas instrucciones simultáneas como núcleos tenga un procesador.

 * ### _¿Para qué sirve un CPU?_

    * El CPU es la pieza fundamental de todo dispositivo, es considerado el cerebro de un sistema.

    * En primer lugar, es el encargado de recibir e interpretar datos y ejecutar las secuencias de instrucciones a realizar por cada programa valiéndose de operaciones aritméticas y matemáticas. El CPU interpreta todos los datos que provienen del dispositivo, tanto de los programas como la información que envía el usuario a través de aplicaciones.

    * Además, controla el buen funcionamiento de cada componente del sistema para que todas las acciones sean realizadas en tiempo y forma.

* ### _Características de un CPU_

    * Existen ciertas características que diferencian a un CPU de otro:

        * **Consumo energético**. Refiere a la cantidad de energía que consume el CPU al ejecutar acciones, a mayor calidad, mayor el consumo energético.
        * **Frecuencia de reloj**. Refiere a la velocidad de reloj que tiene el CPU y que determina la cantidad de acciones que puede ejecutar en un período de tiempo.
        * **Número de núcleos**. A mayor cantidad de núcleos, mayor la cantidad de acciones que pueden realizarse en forma simultánea.
        * **Número de hilos**. Ayuda al procesador a manejar y ejecutar acciones de forma más eficiente. Divide las tareas o procesos para optimizar los tiempos de espera entre una acción y la otra.
        * **Memoria caché**. Almacena datos y permite acceder a ellos de manera rápida. La velocidad y capacidad de la memoria caché mejora el desempeño del dispositivo.
        * **Tipo de bus**. Refiere a la comunicación que establece el CPU con el resto del sistema.

* ### _Partes del CPU_

<p align="center">
  <img src= "https://user-images.githubusercontent.com/111896058/217982845-bc65d3bc-10b0-4f74-acad-8a3913eb4783.png"/></p>

* Un CPU está compuesto internamente de los siguientes componentes:

    * **Núcleo**. Es la unidad base que constituye a un CPU, que interpreta y ejecuta acciones. Originariamente los procesadores solo tenían uno (single core), pero actualmente lo mínimo es dos.
    * **Unidad de control**. Es un circuito digital que extrae la instrucción de la memoria, la descifra y la ejecuta.
    * **Unidad aritmética lógica**. Es un circuito digital que lleva a cabo las operaciones lógicas, matemáticas y aritméticas entre los datos.
    * **Unidad de coma flotante**. Es un componente especializado en el cálculo de operaciones con coma flotante.
    * **Memoria caché**. Es la memoria en la que se almacenan los datos que el usuario consulta con frecuencia, esto permite ganar velocidad al procesador.
    * **Registros**. Es una memoria de alta velocidad que permite controlar y almacenar las instrucciones en ejecución.
    * **Controlador de memoria**. Es un circuito que puede estar integrado al procesador y que regula el flujo de datos entre el procesador y la memoria.
    * **Bus**. Es un sistema digital que envía y recibe datos entre los componentes.
    * **Tarjeta gráfica**. Es el componente que procesa los datos de video e imagen, que puede estar incluido o no en el CPU.

* ### _Tipos de CPU_

   * Los CPU se clasifican según la cantidad de núcleos en:

        * **De un solo núcleo**. Existe un solo núcleo en el procesador que puede realizar una acción a la vez, es el tipo de procesador más antiguo.
        * **De dos núcleos**. Existen dos núcleos, lo que permite realizar más de una acción a la vez.
        * **De cuatro núcleos**. Existen cuatro núcleos independientes que permiten realizar varias acciones a la vez, suelen ser procesadores más eficientes que los de dos núcleos.


* ## 1.3 La memoria principal (RAM) ##

    * ### _¿Ques es la RAM?_

        * La memoria RAM es la memoria principal de un dispositivo, esa donde se almacenan de forma temporal los datos de los programas que estás utilizando en este momento. Sus siglas significan Random Access Memory, lo que traducido al español sería Memoria de Acceso Aleatorio, y es un tipo de memoria que te puedes encontrar en cualquier dispositivo, desde ordenadores de sobremesa hasta teléfonos móviles.

        * La memoria RAM tiene dos características que la diferencian del resto de tipos de almacenamiento. Por una parte tiene una enorme velocidad, y por otra los datos sólo se almacenan de forma temporal. Esto quiere decir que cada vez que reinicies o apagues tu ordenador, lo normal es que los datos que haya almacenados en la RAM se pierdan.

        * Teniendo en cuenta que la RAM sirve para que el ordenador o dispositivo móvil gestione los datos de las aplicaciones en funcionamiento, la cantidad que tengas afecta directamente al rendimiento de tu dispositivo. Cuanta más RAM tengas más aplicaciones podrás gestionar a la vez, y de ahí su importancia porque si no hay suficiente el ordenador puede ir lento.

        * A lo que te sueles referir como memoria RAM cuando estás hablando de ella como un componente físico es a unas tarjetas que van conectadas directamente a la placa base de tu ordenador. Estas tarjetas tienen diferentes módulos de memoria integrada que están conectados entre sí, y en dispositivos como ordenadores hay ranuras para tener varias de estas tarjetas.

        * De esta manera, si quieres que tu PC tenga 32 GB de RAM puedes tener dos tarjetas, de manera que en el caso de que una se rompa puedas seguir utilizando la otra hasta tener un reemplazo. Esto en los ordenadores de sobremesa y portátiles, porque dispositivos como los teléfonos móviles no suelen poder permitir cambiar sus componentes.

    * ### _Qué tipos de memoria RAM existen_

        * Existen dos tipos de memoria RAM. Las memorias de tipo DDR (Double Data Rate) se caracterizan por ser capaces de llevar a cabo dos operaciones en cada ciclo de reloj, a diferencia de las de tipo SDR (Single Data Rate), que solo ejecutan una operación de lectura o escritura. Para hacerlo posible los chips DDR se activan dos veces en cada ciclo de la señal de reloj, bien por nivel (alto o bajo), bien por flanco (de subida o bajada).

    * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217984304-7449719d-18b3-47a0-b48c-ea498486471a.png"/></p>

        * Esta forma de funcionar es la misma tanto en los estándares **DDR3 **y **DDR4**, así como **el DDR5** que se empezará a ver pronto o sus predecesores. Sin embargo, cuanto más moderno es el estándar que estás utilizando mayor será la velocidad a la que puede operar. Esto quiere decir que no es lo mismo tener una DDR4 con una tasa de datos de 3,2 GB/s y una tasa de transferencia máxima de 25,6 GB/s que una DDR5 con 6,4 GB/s y 51,2 GB/s respectivamente.

        * Por lo tanto, las nuevas generaciones de memoria RAM nos ofrecen un rendimiento más alto que las las anteriores, así como una mayor escalabilidad y eficiencia energética. De ahí que si quieres un mayor rendimiento pueda ser interesante actualizar. Sin embargo existe un problema, y es que el estándar de RAM que puedes utilizar lo define la placa base de tu dispositivo.

        * Por ejemplo, si tienes un viejo ordenador que en su día venía con memorias RAM DDR3, es muy posible que las ranuras que tiene para la RAM estén dedicadas a este estándar. Cada uno tiene un conector diferente, por lo que si quieres poder utilizar una memoria RAM más avanzada vas a necesitar otra placa base.

* ### _Para qué sirve la RAM_

   * Tu ordenador o móvil no ejecuta todas las acciones utilizando únicamente el disco duro, ya que si lo hiciera tardaría demasiado en ejecutarlas. Por eso, se utiliza un tipo de memoria mucho más rápida para hacer estas tareas más inmediatas, y es la encargada de almacenar las instrucciones de la CPU o los datos que las aplicaciones necesitan constantemente. Estas instrucciones quedan allí hasta que se apague el ordenador o hasta que se sustituyan por otros nuevos.

    * Para que lo entiendas, vamos a imaginarnos que estás trabajando en tu escritorio. Los cajones son tu disco duro, donde almacenas todo lo que puedes utilizar. Pero también necesitas poner en el propio escritorio las herramientas y archivos que estás utilizando, y eso es lo que haría en este caso la memoria RAM. Así no tienes que estar abriendo y cerrando los cajones, lo tienes todo en frente.

* ## 1.4 El concepto de interrupciones ##

    * Una interrupción es una situación especial que suspende la ejecución de un programa de modo que el sistema pueda realizar una acción para tratarla. Tal situación se da, por ejemplo, cuando un periférico requiere la atención del procesador para realizar una operación de E/S.

    * Una interrupción es el rompimiento en la secuencia de un programa para ejecutar un programa especial llamando una rutina de servicio cuya característica principal es que al finalizar regresa al punto donde se interrumpió el programa.

 

   * ### _Tipos de interrupciones_

      * #### **Interrupciones de hardware**. 

           * Estas son asíncronas a la ejecución del procesador, es decir, se pueden producir en cualquier momento independientemente de lo que esté haciendo el CPU en ese momento.

      * #### **Excepciones**. 

           * Son aquellas que se producen de forma síncrona a la ejecución del procesador. Normalmente son causadas al realizarse operaciones no permitidas tales como la división entre 0, el desbordamiento, el acceso a una posición de memoria no permitida, etc.

      * #### **Interrupciones por software**

         * Son aquellas generadas por un programa en ejecución. Para generarlas, existen distintas instrucciones en el código máquina que permiten al programador producir una interrupción.

      * #### **Sistemas de prioridad**

         * El sistema operativo necesita un mecanismo para priorizar las interrupciones y tratar primero las más urgentes. Para ello, existen varias alternativas:
  
             * **Interrupciones simultáneas**: No tienen por qué ocurrir de manera simultánea, sino que se refiere a que en un momento dado puede haber varias interrupciones activas.

             * **Interrupciones anidadas**: Mientras se está procesando una determinada rutina de servicio de interrupción sucede otra señal de interrupción.

              * **Inhibición de interrupciones**: Se deshabilitan las demás interrupciones mientras se está tratando una.

          * Determinación de la fuente que genera la interrupción

          * Hay distintas formas de identificar la fuente de una determinada interrupción.

              * **Polling:** el microprocesador comprueba de manera sistemática todos los dispositivos de manera que «busca» cuál de ellos fue el que solicitó la interrupción.

              * **Interrupciones vectorizadas**: Como ventajas podemos destacar que suele ser rápido, pero implica un alto costo en el hardware.

              * **Hardware paralelo**: se utiliza un registro de interrupción cuyos bits se controlan de forma independiente por las señales de petición de interrupción de cada periférico. Según la posición de cada bit en el registro, se establece la prioridad.

* ### _Interrupciones_

   * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217984665-574de3f4-90be-4a12-9422-05e3494d80f6.png)"/></p> 

   * **int 01h**-->un solo paso

   * **int 02h**-->interrupción no enmascarable

   * **int 03h**--> punto de interrupción

   * **int 04h**-->desbordamiento

   * **int 05h**-->impresión de pantalla

   * **int 08h**-->Cronometro

   * **int 15h**-->Servicios del sistema

   * **int 16h**-->Funciones de entrada del teclado

   * **int 18h**-->Entrada con el Basic de ROM

   * **int 1Ah**-->Leer y establecer la hora

   * **int 1Bh**-->Obtener el control con una interrupción de teclado.

   * **int 2oh**-->Terminar un programa

   * **int 33h**->Funciones del Ratón


* ## 1.5 LLamadas a servicios del sistema ##

<p align="center"><img src="https://user-images.githubusercontent.com/111896058/217986547-393b5335-d8ac-440d-9124-3220bdb39979.png"/></p>

   * ### _Llamadas al sistema no bloqueantes _

       * Son aquellas llamadas en las que, si lo que se solicita no está disponible, el proceso no se queda bloqueado, sino que devuelven un valor especial indicando la condición de información no disponible

   * ### _Llamadas al sistema bloqueantes_

       * La aplicación se bloquea a la espera del resultado. Si un hilo hace una llamada bloqueante, todos los hilos se bloquearán. Si hace una llamada no bloqueante, los demás hilos podrán seguir ejecutando.

       * Una llamada al sistema es un método o función que puede invocar un proceso para solicitar un cierto servicio al sistema operativo. Dado que los accesos a ciertos recursos del sistema requieren la ejecución de código en modo privilegiado, el sistema operativo ofrece un conjunto de métodos o funciones que el programa puede emplear para acceder a dichos recursos.

  * ### _Llamadas al sistema_

       * Se activa una interrupción ejecutando una operación especial conocida “Llamada al sistema"

       * Esta se lanza cuando:

            * Una aplicación de usuario solicita un servicio del sistema operativo.

            * Proporciona los medios para que un programa de usuario pida al so que realice tareas reservadas del so en nombre del programa de usuario.

            * Una llamada al sistema se invoca de diversas maneras dependiendo de la funcionalidad proporcionada por el procesador subyacente.

            * Se trata de un método usado por un proceso para solicitar la actuación del SO.

            * Normalmente una llamada al sistema toma la forma de una excepción que efectúa una transferencia a una posición específica en el vector de interrupción.

    * ### _Tipos de llamadas al sistema_

        * #### **Control de procesos**

            * Terminar (end), abortar (abort)

            * cargar (load), ejecutar (execute)

            * crear procesos (create process o submit job), terminar procesos (terminate process)

            * fork: inicia un nuevo proceso

            * exec:el programa se ejecuta

            * obtener atributos del proceso (get process attributes), definir atributos del proceso (set process attributes)



       * #### **Administración de archivos**

           * crear archivos (create), borrar archivos (delete)
           * abrir (open), cerrar (close)
           * leer (read), escribir (write), reposicionar (reposition)
           * obtener atributos del archivo, definir atributos del archivo.


       * #### **Administración de dispositivos**

           * solicitar dispositivo (request), liberar dispositivo (release)
           * leer (read), escribir (write), reposicionar (reposition)
           * obtener atributos de dispositivo, definir atributos de dispositivo
           * conectar y desconectar dispositivos lógicamente.

      * #### **Mantenimiento de la información**

           * obtener la hora (time) o la fecha (date), definir la hora o la fecha
           * obtener datos del sistema, establecer datos del sistema
           * obtener los atributos de procesos, archivos o dispositivos
           * establecer los atributos de procesos, archivos o dispositivos



       * #### **Comunicaciones**

            * crear, eliminar conexiones de comunicación
            * enviar, recibir mensajes
            * transferir información de estado


* ## 1.6 Modos de direccionamiento ##
 
    * La memoria de acceso aleatorio, o RAM, es la memoria principal de una computadora. Las aplicaciones son cargadas y ejecutadas en la memoria RAM. Los modos de direccionamiento asignan memoria RAM en porciones que pueden ser referenciadas individualmente para que la unidad central de procesamiento, o CPU, pueda determinar qué ubicación de memoria está siendo utilizada por una instrucción de la máquina.


    * Se les llama modos de direccionamiento a las distintas formas de combinar los operandos según el acceso que se hace a memoria.


    * ### _Direccionamiento implícito_

        * Depende solamente de la instrucción, es decir, la instrucción no lleva parámetros.
        * Particularmente en instrucciones que no accesan memoria, o bien que tienen una forma específica de accesarla.
        * Ejemplos: PUSHF, POPF, NOP


    * ### _Modo registro_

        * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217990015-a59a2e1e-6c7b-45c3-be6d-5ed7cced884c.png"/></p>

        * Usa solamente registros como operandos

        * Es el más rápido, pues minimiza los recursos necesarios (toda la información fluye dentro del EU del CPU)

        * Ejemplo: MOV AX, BX 

    * ### _Modo inmediato_
 
        * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217990229-5c3b5cb8-2c24-4e91-8ba1-1411ae4e56ee.png"/></p>

        * Tiene dos operandos: un registro y una constante que se usa por su valor.

        * El valor constante no se tiene que buscar en memoria, pues ya se obtuvo al hacer el “fetch” de la instrucción.

        * Ejemplo: MOV AH, 9

    * ### _Modo directo_

        * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217990087-200eb936-065a-4e6f-91a1-2a9453c56211.png"/></p>

        * Uno de los operandos involucra una localidad específica de memoria

        * El valor constante se tiene que buscar en memoria, en la localidad especificada.

        * Es más lento que los anteriores, pero es el más rápido para ir a memoria, pues ya “sabe” la localidad, la toma de la instrucción y no la tiene que calcular.

        * Ejemplo: MOV AH, [0000]



    * ### _Modo indirecto_
        * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217990503-8a89dbae-b746-4a7e-8baa-df36dca72ae6.png"/></p>

        * Se usan los registros SI, DI como apuntadores

        * El operando indica una localidad de memoria, cuya dirección (sólo la parte desplazamiento) está en SI o DI.

        * Es más lento que los anteriores, pues tiene que “calcular” la localidad

        * Ejemplos: MOV AL, [SI]



    * ### _Modo indexado de base_

        * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217990358-f339869c-edd5-4772-9498-fb9e67472418.png"/></p>

        * Formato: [ BX o BP + SI o DI (opcionales) + constante (opcional) ]

            * BX o BP indica una localidad base de la memoria

            * A partir de BX o BP, se puede tener un desplazamiento variable y uno constante

            * La diferencia es el segmento sobre el que trabajan por defecto:

            * BX por defecto en el segmento de datos

            * BP por defecto en el segmento de pila.

      * Ejemplos:

        * MOV AX, [BX]
        * MOV DX, [BX+2]
        * MOV CX, [BX+DI]
        * MOV DL, [BX+SI+3]

    * ### _Absoluto_

       * El campo de operando contiene una dirección en memoria, en la que se encuentra la instrucción. Y no se cancela.



    * ### _Indirecto recursivo_

        * Unos pocos sistemas como el PDP-6 o el PDP-10 tenían la posibilidad de direccionamiento indirecto recursivo. Tal dirección de memoria indirecta tenía un campo de registro para indexación y posiblemente un otro bit indirecto, de modo que el proceso de direccionamiento indirecto con indexación podría teóricamente repetirse cualquier número de veces hasta que se encontrara una dirección sin un bit indirecto en la cadena.

    * ### _Indirecto mediante registros_

        * El campo de operando de la instrucción contiene un identificador de registro en el que se encuentra la dirección efectiva del operando.

        * El control localiza la instrucción de la memoria y utiliza su parte de dirección para acceder a la memoria de nuevo para leer una dirección efectiva. Unos pocos modos de direccionamiento requieren que el campo de dirección de la instrucción sea sumado al control de un registro especificado en el procesador. La dirección efectiva en este modo se obtiene del siguiente cálculo: Dir. efectiva = Dir. de la parte de la instrucción + Contenido del registro del procesador.

 

    * ### _De desplazamiento_

        * Combina el modo directo e indirecto mediante registros.

        * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217990448-bc2ffa18-c0c5-43f9-969a-1b7e3b57108e.png" width="300px"/></p>

    * ### _De pila_

         * Se utiliza cuando el operando está en memoria y en la cabecera de la pila.

         * Este direccionamiento se basa en las estructuras denominadas Pila (tipo LIFO), las cuales están marcados por el fondo de la pila y el puntero de pila (*SP). El puntero de pila apunta a la última posición ocupada. Así, como puntero de direccionamiento usaremos el SP.

         * El desplazamiento más el valor del SP nos dará la dirección del objeto al que queramos hacer referencia. En ocasiones, si no existe C. de desplazamiento solo se trabajará con la cima de la pila.


* ## 1.7 Proceso de ensamblado y ligado ##

1. El programa utiliza un editor de texto para crear un archivo de texto ASCII, conocido como archivo de código fuente. 

2. El ensamblador lee el archivo de código fuete y produce un archivo de código objeto, una traducción del programa a lenguaje máquina. De manera opcional, produce un archivo de listado. Si ocurre un error, el programador debe regresar al paso 1 y corregir el programa. 

3. El enlazador lee el archivo de código objeto y verifica si el programa contiene alguna llamada a los procedimientos en una biblioteca de enlace. 

4. La herramienta cargadora del sistema operativo lee el archivo ejecutable y lo carga en memoria, y bifurca la CPU hacia la dirección inicial del programa, para que éste empiece a ejecutarse. 

   * ### _Edición_

        * Los archivos fuente de código ensamblador deben estar en formato ASCII standard. Para esto puede usarse cualquier editor que permita crear archivos sin formato. 

    * ### _Ensamblado_

        * El ensamblado se lleva a cabo invocando al MASM. Este puede ser invocado, usando una línea de comando, de la siguiente manera: MASM archivo [,[objeto][,[listado][,[cross]]]]][opciones][;] Dónde: Objeto.- Es el nombre para el archivo objeto. Listado. - Nombre del archivo de listado de ensamblado. cross. 

        * Es un archivo de referencias cruzadas.  

            * Objeto. - Es el nombre para el archivo .OBJ 
            * Ejecutable. - Nombre del archivo .
            * EXE Mapa. - Nombre del archivo mapa 
            * Librería. - Nombre del archivo biblioteca de rutinas. 

   * ### _Ejecución_

       * Para la ejecución del programa simplemente basta teclear su nombre en el prompt de MS-DOS y teclear ENTER. Con esto el programa será cargado en memoria y el sistema procederá a ejecutarlo.

    * ### _Como ensamblar un programa fuente._

        * Al tener el código fuente en extensión ya hecho con la extensión .asm y si estamos seguros de que este bien escrito y sin errores se procede a compilarlo en un ensamblador. El proceso de ensamblado es el interpretar el código fuente a código objeto, el cual consta del lenguaje máquina.

        * Podemos usar cualquier compilador, en este caso se utilizara MASM(macro ensamblador de Microsoft ). MASM reconoce los archivos de tipo .asm y a partir de este código fuente MASM genera un archivo de extensión “.obj” 

   * ### _Ejemplos de ensamblador ejecutando estas funciones._

        * Como ejemplo partiremos usado un código fuente que muestra en consola un mensaje. Este se puede escribir en bloc de notas o en NotePad++

   * El mensaje será **HOLA A TODOS** en un archivo llamados saludo.asm”

> `;saludo.asm.186  ; ` <br>
> `.186  ;   o   286` <br>
> `title Programa que muestra un mensaje` <br>
> `pila segment stack 'stack'  ` <br>

>>    `db 64 dup(?)` <br>

> `pila ends` <br>
> `datos segment ` <br>

>>>> `msg db ' <<< HOLA A TODOS >>> $'` <br>

> `datos ends` <br>
> `;` <br>

> `codigo segment` <br>

>>> `assume ds:datos,cs:codigo,ss:pila` <br>
>>> `principal proc far` <br> 

>>>>> `mov ax,datos`<br>
>>>>> `mov ds,ax`<br>
>>>>> `;================= PROGRAMA ===========================`<br>
>>>>> `;lea dx,msg` <br>
>>>>> `mov dx,offset msg` <br>
>>>>> `mov ah,9` <br>
>>>>> `int 21h` <br>
>>>>> `;==================== FIN =============================` <br>
>>>>> `mov ah,4ch ` <br>
>>>>> `int 21h` <br>
>>>>> `ret` <br>

>>> `principal endp` <br>

> `codigo ends` <br>

> `end principal` <br>

* ## 1.8 Desplegado de mensajes en el monitor ##

    * <p align="center"><img src="https://user-images.githubusercontent.com/111896058/217999314-b6799249-bdf8-4b85-865e-3fb5d0afcab6.png"/></p>

    * Para poder desplegar un mensaje en el monitor es necesario que el texto a desplegar se escriba en la RAM de visualización de video, para después ser enviado al monitor mediante el controlador de video. El controlador de video es en sí un microprocesador de propósito especial, que libera a la CPU principal del trabajo de controlar el hardware de video.

    * Para hacer esto se pueden utilizar varios de los servicios con los que cuenta el lenguaje ensamblador, los cuales se describen con detalle en el apéndice A.

    * Para detener la pantalla y permitir al usuario ver lo que se ha desplegado en la misma se utiliza el servicio 00 de la interrupción 16h.

    * Ejemplo:

        * **mov dx,65**   ->           Asignar el Valor 65 ASCII al registro DX

        * **mov ah,02h**    ->           Asignar el valor 02h al registro AH, que corresponde al servicio de                                                             impresión de un caracter.

        * **int 21h**          ->           Llamada a la interrupción 21h, de la que se ejecutará el servicio 02h.