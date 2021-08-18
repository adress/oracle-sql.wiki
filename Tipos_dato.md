# TIPOS DE DATO

* `CHAR(N)` : cadena de caracteres de longitud fija rellena longitud faltante con espacios
* `VARCHAR2(N)` : cadena de caracteres de tamaño dinámico (obligatorio especificar tamaño) :star:
* `NUMBER(p,s)` : p: numero de dígitos, s: de los decimales de los dígitos :star:
* `DATE` : Fecha que almacena fracciones de segundo :star:
* `LONG` : cadenas de caracteres larga (ya no se usa) 👎 
* `CLOB` : grandes cadenas de caracteres
* `NCLOB` : como CLOB pero permite alacenar caracteres de dsitinta region (unicode)
* `RAW(N)` : binarios tiene el mismo tamaño que varchar
* `LONG RAW` : tamaños grandes de binarios (2GB) (ya no se usa) 👎 
* `BLOB` : Objeto binario. Hasta 4GB*DB_BLOCK_SIZE
* `BFILE` : Contiene punteros a ficheros externos a la Base de Datos
* `ROWID` : Representa el ID único de una fila AAAI8HAAEAAAAHPABD
* `TIMESTAMP` : Fecha que almacena fracciones de segundo. Hay alguna variación como por ejemplo WITH TIMEZONE o WITH,LOCALTIMEZONE
* `INTERVAL YEAR TO MONTH` : Almacena tiempo como un intervalo de años y meses.
Normalmente se usa para representar la diferencia entre dos
valores de tipo DATE, donde solo importa el año y el mes
* `INTERVAL DAY TO SECOND` : Similar al anterior, almacena un intervalo de días, horas,
minutos y segundos
