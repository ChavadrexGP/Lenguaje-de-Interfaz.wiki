# Tema 2 Programacion Basica


* ## 2.1 Ensamblador (y ligador) a utilizar

    * Aunque la sintaxis entre ensambladores es parecida, es necesario mencionar que los ejemplos de este manual están hechos para las siguientes herramientas:

    * ### _Turbo Assembler_

    * Turbo Assembler o TASM es un ensamblador desarrollado por Borland el cual además de permitir ensamblar código MASM (Microsoft Macro Assembler) en su modo de compatibilidad, es capaz de soportar programación orientada a objetos desde la versión 3.0 y de generar código para 16 o 32 bits.

    * La característica más importante de Turbo Assembler es que es compatible con lenguajes de alto nivel, por ejemplo: Turbo Pascal, Turbo Basic, Turbo C, Turbo C++.

    * ### _Turbo Linker_

    * Turbo Linker o T-Link es el enlazador (ligador) incluido con Turbo Assembler, el cual se encarga de generar el código ejecutable a partir del código objeto generado por TASM.




* ## 2.2 Ciclos numéricos

    * Un ciclo, conocido también como interacción, es la repetición de un proceso un cierto número de veces hasta que alguna condición se cumpla. En estos ciclos se utilizan los brincos condicionales basados en el estado de la bandera.
Los ciclos numéricos que se utilizan son los siguientes:instrucción jmp, instrucción loop, instrucción cmp, instrucción cmps e instrucción de conteo.

    * ### _Instrucción JMP_

        * Es una instrucción basada comúnmente para la transferencia de control, un salto es incondicional ya que la operación transfiere el control bajo cualquier circunstancia. También vacía el resultado de la instrucción previamente procesada: por lo que un programa con muchas operaciones de saltos puede perder velocidad de procesamiento, el formato general para la instrucción JMP es: [etiqueta] |jmp| dirección corta, cercana o lejana

    * ### _Instrucción LOOP_

        * La instrucción Loop requiere un valor inicial en el registro CX, en cada interación,  Loop de forma automática disminuye 1 de CX. Si el valor en el CX es cero, el control pasa a la instrucción que sigue; si elvalor en el CX no es cero, el control pasa a la dirección del operando.

        * La distancia debe ser un salto corto, desde -128 hasta +127 bites. Para una operación que exceda este limite,el ensamblador envia un mensaje como un salto relativo fuera de rango. 

    * ### _Instrucción CMP_

        * La instrucción CMP por lo común es utilizada para comparar dos campos de datos, uno de los cuales están contenidos en un registro. El formato general para el CMP es: |[etiqueta]|CMP |{registro/memoria}, {registro/memoria/inmediato} La arquitectura de los procesadores x86 obliga al uso de segmentos de memoria para manejar la información, el tamaño de estos segmentos es de 64kb.

        * La razón de ser de estos segmentos es que, considerando que el tamaño máximo de un número que puede manejar el procesador esta dado por una palabra de 16 bits o registro, no sería posible accesar a más de 65536 localidades de memoria utilizando uno solo de estos registros, ahora, si se divide la memoria de la pc en grupos o segmentos, cada uno de 65536 localidades, y utilizamos una dirección en un registro exclusivo para localizar cada segmento, y entonces cada dirección de una casilla específica la formamos con dos registros, nos es posible accesar a una cantidad de 4294967296 bytes de memoria, lo cual es, en la actualidad, más memoria de la que veremos instalada en una PC. Para que el ensamblador pueda manejar los datos es necesario que cada dato o instrucción se encuentren localizados en el área que corresponde a sus respectivos segmentos. El ensamblador accesa a esta información tomando en cuenta la localización del segmento, dada por los registros DS, ES, SS y CS, y dentro de dicho registro la dirección del dato específico.


* ## 2.3 Captura básica de cadenas

    * En el lenguaje ensamblador el tipo de dato cadena(string) no está definido, pero para fines de programación, una cadena es definida como un conjunto de localidades de memoria consecutivas que se reservan bajo el nombre de una variable.

    * ### _Instrucciones para el manejo de strings_
        * Instrucciones para el manejo de strings El lenguaje ensamblador cuenta con cinco instrucciones para el manejo de cadenas:
LODS (cargar un byte o palabra): carga el registro acumulador (AX o AL) con el valor de la localidad de memoria determinada por DS:SI se incrementa tras la transferencia.

        * En el siguiente ejemplo simplemente capturamos una cadena en un vector y la imprimimos cuantas veces quiera el usuario, en este programa  aprendemos a usar vectores en MASM.

        * Los vectores se pueden declarar de cualquier tipo de dato que una variable cualquiera solo que se especifica la longitud del vector y con que tipo de dato inicia al crearse para ello se utiliza la palabra reservada dup.

    * ### _Ejemplo de declaracion de un vector:_

        * vector db 100 dup(‘$’)
        * En este caso declaramos un vector de tipo db con una longitud de 100 posiciones y la iniciamos con cadena vacia (‘$’).
        * Para manejar las posiciones de los vectores se utilizan los registros SI y DI.
        * Ejemplo del programa usuando un vector para almacenar una cadena digitada por el usuario.

                   .model small
                   .stack 64
                   .data
                   inicio db ‘Repetir Texto..’,10,13,’$’
                   ingresar db 10,13,’Ingresa tu nombre’, 10,13,’$’
                   nombre db ‘Su nombre es: $’
                   repetir db 10,13,’Quiere repetir s/n?’,10,13,’$’
                   ;Declaracion del vector
                    vtext db 100 dup(‘$’)


                   .code
                   mov ax,@data
                   MOV DS,AX
                   lea dx,inicio
                   mov ah,09
                   int 21h
    
                   lea dx,ingresar
                   mov ah,09
                   int 21h
                   ;Iniciamos nuestro conteo de si en la posicion 0.
                   mov si,00h
                   leer:
                   mov ax,0000
                   mov ah,01h
                   int 21h
                   ;Guardamos el valor tecleado por el usuario en la posicion si del vector.
                   mov vtext[si],al
                   inc si   ;Incrementamos nuestro contador
                   cmp al,0dh  ;Se repite el ingreso de datos hasta que se teclee un Enter.
                   ja leer
                   jb leer
                   lea dx,nombre
                   mov ah,09
                   int 21h

                   ver:
                   mov dx,offset vtext  ;Imprime el contenido del vector con la misma instrucción de una cadena
                   mov ah,09h
                   int 21h
                   lea dx,repetir  ;imprime si quiere ver de nuevo el texto escrito.
                   mov ah,09
                   int 21h
                   mov ah,01h
                   int 21h
                   cmp al,73h ;Si la tecla presiona es una s se repite la impresión del vector.

                   salir:
                   mov ah,4ch
                   int 21h
 
                   end


* Programa en ejecución:

* <p align="center"> <img width="600"  src="https://user-images.githubusercontent.com/111896058/221332465-ca123043-9ae9-4d69-86ae-4902d11dd6c2.png"></p>



* ## 2.4 Comparación y prueba

    * La comparación y prueba son instrucciones especiales con las que cuenta el microprocesador, estas son CMP y TEST respectivamente.
    * ### _Comparación (CMP):_
       * Esta instrucción compara los dos valores que se le den como parámetros y modifica las banderas de signo (SF), de cero (ZF) y de acarreo (CF) según sea necesario.

       * Ejemplo:
       * CMP ah,10h: Compara el valor almacenado en el registro ah con el valor 10 hexadecimal.
    * ### _Prueba (TEST):_
       * Verifica que los valores que se le introduzcan como parámetros sean iguales relizando la operación lógica AND, no almacena ningún resultado pero modifica banderas según sea necesario.
       * Ejemplo:
       * TEST al, 1: Verifica que el valor almacenado en al sea 1.


       * <p align="center"> <img width="600"  src="https://user-images.githubusercontent.com/111896058/221333118-2b810928-aa53-4d1d-8411-6d4af5447f6b.png"></p>

* ## 2.5 Saltos

    * Los saltos son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, dentro de ensamblador existen dos tipos de salto principales: condicionales e incondicionales.

    * ### _Saltos Incondicionales:_

       * Los saltos incondicionales se utilizan mediante la instrucción JMP, la cual transfiere el control a la línea especificada después de la palabra JMP, la cual puede ser un valor directo o una etiqueta.

       * También se puede contar como un salto incondicional la instrucción CALL, la cual llama una procedimiento y al terminarla devuelve el control a la línea siguiente de donde se inicio la llamada a procedimiento, pero eso se ve con más detalle en la sección 3.1.

       * Ejemplo:

       * **Salto:** Etiqueta a la que se hará referencia para el salto incondicional.
       * **JMP Salto:** Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto.

    * ### _Saltos Condicionales:_

        * Los saltos condicionales transfieren el control del programa a la ubicación que se les dé como parámetro si al hacer una comparación se cumple la condición establecida en el salto, los saltos condicionales son los siguientes:


        * **JA (Jump if Above):**

            * Salta cuando el valor es superior, su condición es equivalente al salto JNBE (Jump if Not Below or Equal).

        * **JAE (Jump if Above or Equal):**

            * Salta cuando el valor es superior o igual, su condición es equivalente al salto JNB (Jump if Not Below).

        * **JB (Jump if Below):**

            * Salta cuando el valor es menor, su condición es equivalente al salto JNAE (Jump if Not Above or Equal).

        * **JBE (Jump if Below or Equal):**

            * Salta cuando el valor es menor o igual, su condición es equivalente al salto JNA (Jump if Not Above).

        * **JE (Jump if Equal):**

            * Salta cuando el valor es igual.

        * **JZ (Jump if Zero):**

            * Salta cuando el valor es cero.

        * **JNE (Jump if Not Equal):**

            * Salta cuando el valor no es igual.

        * **JNZ (Jump if Not Zero):**

            * Salta cuando el valor no es cero.

        * **JG (Jump if Greater):**

            * Salta cuando el valor es mayor, su condición es equivalente al salto JNLE (Jump if Not Less or Equal).

        * **JGE (Jump if Greater or Equal):**

            * Salta cuando el valor es mayor o igual, su condición es equivalente al salto JNL (Jump if Not Less).

        * **JL (Jump if Less):**

            * Salta cuando el valor es menor, su condición es equivalente al salto JNGE (Jump if Not Greater or Equal).

        * **JLE (Jump if Less or Equal):**

            * Salta cuando el valor es menor o igual, su condición es equivalente al salto JNG (Jump if Not Greater).

        * Ejemplo:

        * **Salto:**  Etiqueta a la que se hará referencia para el salto condicional.
        * **CMP al, bl:** Comparación entre el valor almacenado en al y el almacenado en bl.
        * **JG Salto:** Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta Salto si el valor de al es mayor al de bl.

* ## 2.6 Ciclos condicionales

    * Dentro de la programación existen ocasiones en la que es necesario ejecutar una misma instrucción un cierto número de veces, el cual no siempre es conocido por el programador o puede cambiar durante la ejecución del programa, para lo que existen los ciclos condicionales, los cuales una vez se cumpla la condición que tienen establecida, dejaran de ejecutarse como ciclo y permitirán que el programa continúe con su flujo normal.

    * En ensamblador no existen de forma predefinida estos ciclos, pero pueden crearse haciendo uso de los saltos incondicionales, generando ciclos que se repetirán hasta que se cumpla la condición definida por el programador.

    * Ejemplo:

        * **mov al, 0:** Asigna el valor cero al registro al.
        * **ciclo:** Etiqueta a la que se hará referencia para el ciclo condicional.
        * **INC al:** Aumenta en 1 el valor del registro al.
        * **CMP al, bl :** Comparación entre el valor almacenado en al y el almacenado en bl.
        * **JL ciclo:** Instrucción que indica que el flujo del programa continuara desde la ubicación de la etiqueta ciclo si el valor de al es menor al de bl.



* ## 2.7 Incremento y decremento
    * En ensamblador existen dos instrucciones que cumplen con el propósito de aumentar o reducir el valor contenido dentro de un registro.
    
    * ### INC:
        * Incrementa en uno el valor contenido dentro del registro que se le dé como parámetro.
    * ### INC al: 
        * Aumenta en 1 el valor del registro al.
    * ### DEC:
        * Reduce en uno el valor contenido dentro del registro que se le dé como parámetro.
    * ### DEC al: 
        * Reduce en 1 el valor del registro al.

    * <p align="center"> <img width="600"  src="https://user-images.githubusercontent.com/111896058/222878063-a7605500-a091-4286-9651-a383fee1a787.png"></p>




* ## 2.8 Captura de cadenas con formato

    * El capturar cadenas con formato permite el movimiento, comparación o búsqueda rápida entre bloques de datos, las instrucciones son las siguientes:
    * ### MOVC:
        * Esta instrucción permite transferir un carácter de una cadena.
    * ### MOVW:
        * Esta instrucción permite transferir una palabra de una cadena.
    * ### CMPC:
        * Este comando es utilizado para comparar un carácter de una cadena.
    * ### CMPW:
        * Esta instrucción es utilizada para comparar una palabra de una cadena.
    * ### SCAC:
        * Esta instrucción permite buscar un carácter de una cadena.
    * ### SCAW:
        * Esta instrucción se utiliza para buscar una palabra de una cadena.
    * ### LODC:
        * Esta instrucción permite cargar un carácter de una cadena.
    * ### LODW: 
        * Esta instrucción es utilizada para cargar una palabra de una cadena.
    * ### STOC:
        * Esta instrucción permite guardar un carácter de una cadena.
    * ### STOW:
        * Esta instrucción es utilizada para guardar  una palabra de una cadena.

    * <p align="center"> <img width="600"  src="https://user-images.githubusercontent.com/111896058/222878118-23114ff3-ba3e-476a-bd54-5bdf0107b913.png"></p>


* ## 2.9 Instrucciones aritméticas

   * Dentro de ensamblador se pueden llevar a cabo las 4 instrucciones aritméticas básicas, cada una de ellas cuenta con su propia función:

   * ### Instrucción de Suma ADD:
      * Suma los operandos que se le dan y guarda el resultado en el primer operando.

      * Ejemplo:

          * **ADD al, bl:** Suma los valores guardados en los registros al y bl, almacenando el resultado en al.
    * ### Instrucción de Resta SUB:
       * Resta el primer operando al segundo y almacena el resultado en el primero.

       * Ejemplo:

          * **SUB al, bl:** Resta el valor de AL al de BL y almacena el resultado en AL.
    * ### Instrucción de multiplicación MUL:
       * Multiplica el contenido del acumulador por el operando, a diferencia de los métodos anteriores, solo es necesario indicar el valor por el que se multiplicará, ya que el resultado siempre es almacenado en el registro AX.

       * Ejemplo:

          * **MUL DX:** Multiplica el valor del registro acumulador (AX) por el de DX.
    * ### Instrucción de división DIV:
       * Divide un numero contenido en el acumulador entre el operando fuente, el cociente se guarda en AL o AX y el resto en AH o DX según el operando sea byte o palabra respectivamente. Es necesario que DX o AH sean cero antes de la operación por lo que es necesario utilizar el ajuste de división antes del la instrucción DIV

       * Ejemplo:

           * **AAM:** Ajuste ASCII para la división.
           * **DIV  bl:** Instrucción que divide los valores en ax y bl.


* ## 2.10 Manipulación de la pila

    * La pila es un grupo de localidades de memoria que se reservan para contar con un espacio de almacenamiento temporal cuando el programa se está ejecutando.

    * La pila es una estructura de datos del tipo LIFO (Last In First Out), esto quiere decir que el último dato que es introducido en ella, es el primero que saldrá al sacar datos de la pila. Para la manipulación de la pila ensamblador cuenta con dos instrucciones especificas, las cuales son las siguientes:

    * ### Push:

       * Esta instrucción permite almacenar el contenido del operando dentro de la última posición de la pila.

       * Ejemplo:

          * _Push ax_   El valor contenido en ax es almacenado en el último espacio de la pila.

    * ### Pop:

       * Esta instrucción toma el último dato almacenado en la pila y lo carga al operando.

       * Ejemplo:

          * _Pop bx_    El valor contenido en el último espacio de la pila se almacena en el registro

       * El siguiente ejemplo muestra como implementar la instrucción XCHG por medio de las instrucciones Push y Pop. Recuerde que la instrucción XCHG intercambia el contenido de sus dos operandos. 

       * _.COMMENT _
       * Programa: PushPop.ASM 
       * Descripción: Este programa demuestra el uso de las instrucciones para el manejo de la pila, implementando la instrucción XCHG con Push y Pop 

             MODEL tiny 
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


