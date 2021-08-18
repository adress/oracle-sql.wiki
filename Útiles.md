## Consultas útiles

Obtener fecha del sistema, en general cuando se consulta algo que no viene de una tabla en especifico se consulta de la tabla dual.\
```
SELECT sysdate FROM dual;
```
<br>

Limitar la consulta a un numero de filas\
```
SELECT * FROM employees fetch first 10 rows only
```
<br>