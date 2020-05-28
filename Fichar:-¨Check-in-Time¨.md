"Check in Time" es un proyecto que se creó con el objetivo de elaborar un sistema para fichar empleados de una forma sencilla, intuitiva y eficaz. Además, lo que en primera instancia buscamos con este trabajo fue que mediante el uso de ficheros, el programa almacenase toda información necesaria: datos del empleado, historial de quien y en que momento ha fichado... Estos datos pueden ser consultados tanto abriendo los propios ficheros, como desde el mismo programa, a través de una serie de opciones limitadas por una clave que conozcan aquellos empleados que la empresa desee. Además, implementamos una opción nueva que es la del salario que no habíamos pensado poner en un principio.

Además, para facilitar la adaptación al usuario el programa ofrece la posibilidad de añadir un nuevo empleado completo en todo momento. De esta manera, si llegase un empleado nuevo a la empresa podría incluirse en el fichero que almacena los empleados junto a todos sus datos, de una forma inmediata. Desde el momento en que este empleado se registra en el programa puede fichar como el resto de empleados.

En el programa se utilizan 3 ficheros distintos. El primero es un fichero denominado "empleados.txt" Entre los datos que se almacenan en este fichero se encuentran: nombre, apellidos, edad y número de identificación de cuatro dígitos, propio de la empresa. 
El segundo fichero es un fichero denominado "auxiliar.txt", fichero en el que tan solo se almacenan el nombre y el número de identificación de cada uno de los empleados. El principal uso de este fichero es en la función fichar.
El último fichero, denominado "hoja_fichar" almacena los datos no personales del empleado y los datos relativos al día y el momento de fichar.

Las funcionalidades principales del programa son:(Imagen del menú principal)

1. Fichar. En esta función se le pide al usuario que ingrese un número de identificación. Con ese número de identificación se detecta al usuario, al que se le pide que ingrese fecha y hora. Estos datos se almacenan en el fichero "hoja_fichar.txt".
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/fichar.png)


2. Agregar empleados. Se crea una ficha de empleado completa, con todos los datos mencionados anteriormente. Se pueden agregar tantos empleados como el usuario quiera, de una sola vez. Los empleados son almacenados en el archivo de texto "empleados.txt". 
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/empleado.png)


3. Lista de empleados. Cualquier usuario con el código de gerente puede acceder a la información contenida en el fichero "empleados.txt". Se imprimen por pantalla los datos de todos los empleados almacenados en este fichero. 

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/lista.png)


4. Consultar datos del día o del mes. Existen dos funciones que permiten a cualquier usuario con el código de gerente los datos de los empleados que ficharon en un periodo de tiempo determinado. Entre estos datos se recogen nombre, número de identificación, día, mes y hora en qué este usuario ha fichado en dicho periodo de tiempo. Estos periodos de tiempos determinados se clasifican en dos tipos: día y mes. 
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/datos.png)


5. Consultar salario de un empleado. La última funcionalidad del programa es la consulta del salario de cada empleado. Los cálculos de esta función se realizan en función del departamento al que pertenezca el empleado y de las horas extra que haya realizado. 
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/salario.png)



//Incluir fragmentos de código o capturas en las explicaciones.

Explicar los ficheros utilizados, formato de almacenamiento de los datos en su interio, utilidad, y cómo se realiza el acceso a los datos que contienen.


A continuación se explicarán las funciones que están implementadas en el programa.

-_Función copia_: es una función que se utiliza para copiar el texto escrito en la estructura empl[i].nombres y escribirlo en la cadena de caracteres "temp".

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20copia.png)

-_Función vaciar_: es una función que se usa junto a función copia, y que sirve para vaciar la cadena de caracteres "temp"

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20vaciar.png)

-_Función fichar_: Esta es una función que sirve para escribir en el fichero "hoja_fichar" el día del mes, el nombre del empleado, el N de identificación, la hora y finalmente la fecha entre paréntesis.

Lo primero que hace la función es abrir los ficheros "auxiliar.txt" y "hoja_fichar.txt" para comprobar si se abren correctamente. A continuación, se lee el número de líneas que tiene "auxiliar.txt" y se pone el cursor al inicio del fichero. Luego reservamos espacio en la memoria, vaciamos "temp" y escribimos una lista del nombre de los empleados con su identificación. Finalmente te pide tu número de identificación y te reconoce, te pide la hora y la fecha para fichar, escribe todos esos datos en el fichero "hoja_fichar.txt" y cierra los dos ficheros



![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20fichar%201.png)
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20fichar%202.png)
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20fichar%203.png)

-_Función agregar empleado_: es una función que sirve para meter datos de los trabajadores en el sistema.

Lo que hace la función es abrir los ficheros "auxiliar.txt" y "empleados.txt" y pedir al usuario que introduzca su nombre, apellidos, edad y número de identificación. Escribe todos estos datos en "empleados.txt" separados por un espacio y en "auxiliar.txt" escribe el nomre y la identificación separadas por un guión.

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20agr_empl.png)

-_Función lista de empleados_: Es una función que te muestra la lista con todos los datos mencionados anteriormente (nombre, apellidos, edad y número de identificación) de cada trabajador.

Lo que hace la función es abrir el fichero "empleados.txt" y leer cada línea (1 línea por trabajador) para luego imprimir sus datos en forma de tabla de esta manera: Nombre Apellidos (Edad)--> identificación.

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20list_empl.png)

-_Funciones consultar día y consultar mes_: son dos funciones que nos permiten ver quién ha fichado hoy o este mes.

lo que hacen ambas funciones es abrir el fichero "hoja_fichar.txt" y ver las coincidencias entre día de hoy (en el caso de la función consultar mes es lo mismo solo que la coincidencia se aplica al mes) y el día en el que el empleado fichó, si son iguales imprime en pantalla los datos del empleado.

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20Con_Dia.png)
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20Con_Mes.png)

En esta sección vamos a explicar los ficheros que se utilizan.

-"empleados.txt" es un fichero en el que se guardan los datos de todos los empleados de esta forma: nombre apellidos edad N_identificación. Este fichero se usa pricipalmente para la función lista de empleados.

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/fich_emp.png)

-"hoja_fichar.txt" es un fichero en el que se escribe: "fecha" El empleado "Nombre" con numero de identificación "N_identificación" ha fichado a las "Hora" ("fecha"). Se utiliza para la función fichar y para las dos funciones de consultar.

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/fich_fich.png)

-"auxiliar.txt" es una función que tiene escrita las datos del nombre y el número de identificación separados por un guión: "Nombre"-"N_identificación". Esta función se utiliza en la función fichar, agregar empleados y las funciones de consultar día y consultar mes.

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/fich_aux.png)





