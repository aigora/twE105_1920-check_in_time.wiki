"Check in Time" es un proyecto que se creó con el objetivo de elaborar un sistema para fichar empleados de una forma sencilla, intuitiva y eficaz. Además, lo que en primera instancia buscamos con este trabajo fue que mediante el uso de ficheros, el programa almacenase toda información necesaria: datos del empleado, historial de quien y en que momento ha fichado... Estos datos pueden ser consultados tanto abriendo los propios ficheros, como desde el mismo programa, a través de una serie de opciones limitadas por una clave que conozcan aquellos empleados que la empresa desee.

Además, para facilitar la adaptación al usuario el programa ofrece la posibilidad de añadir un nuevo empleado completo en todo momento. De esta manera, si llegase un empleado nuevo a la empresa podría incluirse en el fichero que almacena los empleados junto a todos sus datos, de una forma inmediata. Desde el momento en que este empleado se registra en el programa puede fichar como el resto de empleados.

En el programa se utilizan 3 ficheros distintos. El primero es un fichero denominado "empleados.txt" Entre los datos que se almacenan en este fichero se encuentran: nombre, apellidos, edad y número de identificación de cuatro dígitos, propio de la empresa. 
El segundo fichero es un fichero denominado "auxiliar.txt", fichero en el que tan solo se almacenan el nombre y el número de identificación de cada uno de los empleados. El principal uso de este fichero es en la función fichar.
El último fichero, denominado "hoja_fichar" almacena los datos no personales del empleado y los datos relativos al día y el momento de fichar.

Las funcionalidades principales del programa son:(Imagen del menú principal)

-Fichar. En esta función se le pide al usuario que ingrese un número de identificación. Con ese número de identificación se detecta al usuario, al que se le pide que ingrese fecha y hora. Estos datos se almacenan en el fichero "hoja_fichar.txt".
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/fichar.png)


-Agregar empleados. Se crea una ficha de empleado completa, con todos los datos mencionados anteriormente. Se pueden agregar tantos empleados como el usuario quiera, de una sola vez. Los empleados son almacenados en el archivo de texto "empleados.txt". 
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/empleado.png)


-Lista de empleados. Cualquier usuario con el código de gerente puede acceder a la información contenida en el fichero "empleados.txt". Se imprimen por pantalla los datos de todos los empleados almacenados en este fichero. 

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/lista.png)


-Consultar datos del día o del mes. Existen dos funciones que permiten a cualquier usuario con el código de gerente los datos de los empleados que ficharon en un periodo de tiempo determinado. Entre estos datos se recogen nombre, número de identificación, día, mes y hora en qué este usuario ha fichado en dicho periodo de tiempo. Estos periodos de tiempos determinados se clasifican en dos tipos: día y mes. 
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/datos.png)


-Consultar salario de un empleado. La última funcionalidad del programa es la consulta del salario de cada empleado. Los cálculos de esta función se realizan en función del departamento al que pertenezca el empleado y de las horas extra que haya realizado. 
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/salario.png)



//Incluir fragmentos de código o capturas en las explicaciones.

Explicar los ficheros utilizados, formato de almacenamiento de los datos en su interio, utilidad, y cómo se realiza el acceso a los datos que contienen.


A continuación se explicarán las funciones que están implementadas en el programa.

-Función copia: es una función que se utiliza para copiar el texto escrito en la estructura empl[i].nombres y escribirlo en la cadena de caracteres "temp".

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20copia.png)

-Función variar: es una función que se usa junto a función copia, y que sirve para vaciar la cadena de caracteres "temp"

![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20vaciar.png)

-Función fichar: Esta es una función que sirve para escribir en el fichero "hoja_fichar" el día del mes, el nombre del empleado, el N de identificación, la hora y finalmente la fecha entre paréntesis.

Lo primero que hace la función es abrir los ficheros "auxiliar.txt" y "hoja_fichar.txt" para comprobar si se abren correctamente. A continuación, se lee el número de líneas que tiene "auxiliar.txt" y se pone el cursor al inicio del fichero. Luego reservamos espacio en la memoria, vaciamos "temp" y escribimos una lista del nombre de los empleados con su identificación. Finalmente te pide tu número de identificación y te reconoce, te pide la hora y la fecha para fichar, escribe todos esos datos en el fichero "hoja_fichar.txt" y cierra los dos ficheros



![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20fichar%201.png)
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20fichar%202.png)
![](https://github.com/aigora/twE105_1920-check_in_time/blob/master/images/Funcion%20fichar%203.png)
