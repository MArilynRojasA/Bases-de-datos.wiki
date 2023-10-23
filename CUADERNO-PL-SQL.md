## EJERCICIOS PRIMER CICLO (1-30): 

### Consultas Básicas: 
Estas consultas recuperan y presentan de manera integral todos los registros contenidos en las tablas especificadas tras la palabra **FROM** Cada sentencia **SELECT** extrae y muestra la totalidad de los datos almacenados en la tabla correspondiente.

* Mostrar todos los clientes en la tabla "ClientePLSQL".
`SELECT * FROM ClientePLSQL;` 
* Mostrar todos los autos en la tabla "AutoPLSQL". 
`SELECT * FROM AutoPLSQL;`
* Mostrar todos los alquileres en la tabla "AlquilerPLSQL".
`SELECT * FROM AlquilerPLSQL;`
* Mostrar todas las sucursales en la tabla "SucursalPLSQL".
`SELECT * FROM SucursalPLSQL;`
* Mostrar todas las reservas en la tabla "ReservaPLSQL".
`SELECT * FROM ReservaPLSQL;`

### Filtros y Ordenamiento: 
A continuación, se realizan consultas de filtrado y ordenamiento para responder preguntas en específico como, por ejemplo:
* Mostrar los clientes que se llaman "Juan".
`SELECT *FROM ClientePLSQL WHERE NOMBRE LIKE '%Juan%';` En esta consulta SQL, utilizamos la cláusula **LIKE** para realizar un filtrado en la tabla 'ClientePLSQL'. El operador **%** en el patrón **%Juan%** es un comodín que representa cero, uno o varios caracteres. En este contexto, significa que estamos buscando registros en los que el campo **'NOMBRE'** contiene la palabra 'Juan' en cualquier posición. Esto permite encontrar clientes cuyos nombres pueden tener otros caracteres antes o después de **'Juan'**, y aún así serán incluidos en el resultado. El resultado generado fue tabla con 3 registros encontrados que contiene el nombre Juan (Juan Wilson, Juan Baker y Juan Ortiz) con la información de todas las variables de la gtabla ClientePLSQL.

* Mostrar los autos de marca "Toyota".
`SELECT * FROM AutoPLSQL WHERE MARCA = 'Toyota';` Esta consulta SQL está diseñada para filtrar la tabla **'AutoPLSQL'** según un criterio específico. En este caso, estamos buscando registros en los que el campo **'MARCA'** sea igual a **'Toyota'**. Sin embargo, es importante destacar que, según los resultados obtenidos, parece que la marca 'Toyota' no tiene registros dentro de la tabla **'AutoPLSQL'**.
 
* Mostrar los alquileres que ocurrieron después de una fecha específica.
`SELECT *FROM AlquilerPLSQL WHERE fecha_inicio > '27-08-23';` En esta consulta SQL se busca seleccionar todos los registros de la tabla **"AlquilerPLSQL"** donde la columna **"FECHA_INICIO"** es posterior al **27 de agosto de 2023**. 

* Mostrar las sucursales ubicadas en "Madrid".
`SELECT * FROM SucursalPLSQL WHERE PAIS= 'Madrid';`  Esta consulta SQL se encarga de filtrar la tabla **'SucursalPLSQL'** en base a un país específico, que en este caso es Ciudad **'Madrid'**. Sin embargo, los resultados de la consulta indican que no existe ninguna sucursal ubicada en el país de **Madrid**. 

* Mostrar las reservas realizadas por un cliente específico.
`SELECT * FROM ReservaPLSQL WHERE ID_CLIENTE ='780'` Esta consulta SQL tiene como objetivo filtrar la tabla **'ReservaPLSQL'** en función de un valor específico en la columna **'ID_CLIENTE'**, que en este caso es **'780'**. Los resultados de la consulta muestran una tabla que contiene todas las reservas realizadas por el cliente con el ID 780.

### Join y Relaciones:

* Mostrar los alquileres con los nombres de los clientes y las marcas de los autos.
`SELECT A.*, C.NOMBRE AS NOMBRE_CLIENTE, AU.MARCA FROM AlquilerPLSQL A
JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE
JOIN AutoPLSQL AU ON A.ID_AUTO = AU. ID_AUTO;` 

Esta consulta SQL combina información de tres tablas: _"AlquilerPLSQL" (A), "ClientePLSQL" (C), y "AutoPLSQL" (AU)_. **SELECT A.*, C.NOMBRE AS NOMBRE_CLIENTE, AU.MARCA FROM AlquilerPLSQL A** seleccionamos todas las columnas de la tabla _AlquilerPLSQL_ adicional la columna NOMBRES de la tabla _ClientePLSQL _(con un alias) y la variable MARCA de la tabla _AutoPLSQL_. Se realiza un **JOIN** entre la tabla 'AlquilerPLSQL' y la tabla 'ClientePLSQL'. La unión se realiza en el campo "ID_CLIENTE", lo que permite combinar la información de los alquileres con la información de los clientes. Adicional se realiza un **JOIN** entre la tabla _AlquilerPLSQL_y la tabla _AutoPLSQL_, esta vez utilizando el campo "ID_AUTO". Esto combina la información de alquileres con la información de los autos. El resultado obtenido fue una tabla con con (ID_ALQUILER, ID_CLIENTE, ID_AUTO, FECHA_INICIO, FECHA_FIN, ID_RESERVA, NOMBRE_CLIENTE Y MARCA)

* Mostrar los clientes que han realizado reservas en una sucursal específica.
`SELECT C.*, S.PAIS AS SUCURSAL_PAIS, R.ID_RESERVA FROM ClientePLSQL C
JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE
JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL
WHERE S.PAIS ='Macao';`

Esta consulta seleccionará todos los campos de la tabla **'ClientePLSQL'** para los clientes que han realizado reservas en sucursales ubicadas en **'Macao'**. También incluirá el campo **'ID_RESERVA'** de la tabla **'ReservaPLSQL'** y el campo **'PAIS'** de la tabla **'SucursalPLSQL'** con el alias **'SUCURSAL_PAIS'** para las sucursales en **'Macao'**.

* Mostrar los autos que han sido alquilados junto con los nombres de los clientes.
`SELECT A.*,C.NOMBRE AS NOMBRE_CLIENTE FROM AlquilerPLSQL A
JOIN AutoPLSQL AU ON A.ID_AUTO = AU.ID_AUTO
JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE;`

esta consulta seleccionará todos los campos de la tabla **"AlquilerPLSQL"** y, para cada alquiler, incluirá el nombre del cliente (campo "NOMBRE") de la tabla **"ClientePLSQL"** con el alias **"NOMBRE_CLIENTE"** y los detalles del automóvil alquilado de la tabla **"AutoPLSQL"***.

* Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.
`SELECT R.*, C.NOMBRE AS NOMBRE_CLIENTE, S.CIUDAD FROM ReservaPLSQL R
JOIN ClientePLSQL C ON R.ID_CLIENTE = C.ID_CLIENTE
JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL;`

esta consulta seleccionará todos los campos de la tabla **"ReservaPLSQL"** y, para cada reserva, incluirá el nombre del cliente (campo "NOMBRE_CLIENTE") de la tabla **"ClientePLSQL"** y la ciudad de la sucursal (campo "CIUDAD") de la tabla "**SucursalPLSQL"**. 

* Mostrar los clientes que no han realizado ninguna reserva.
`SELECT C.* FROM ClientePLSQL C
LEFT JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE
WHERE R.ID_RESERVA IS NULL;`

### Agregación y Agrupamiento:

* Contar cuántos autos hay de cada marca en la tabla "Auto".
`SELECT MARCA, COUNT(*)AS CANTIDAD FROM AutoPLSQL
GROUP BY MARCA;`

* Calcular la duración promedio de los alquileres.
`SELECT AVG(MONTHS_BETWEEN(FECHA_FIN, FECHA_INICIO)) AS DUR_PROMED FROM AlquilerPLSQL`

* Mostrar el número total de reservas realizadas en cada sucursal.
`SELECT S.NOMBRE, R.ID_SUCURSAL, COUNT(*) AS NUM_RESER FROM ReservaPLSQL R
JOIN SucursalPLSQL S ON R.ID_SUCURSAL =S.ID_SUCURSAL
GROUP BY R.ID_SUCURSAL, S.NOMBRE
ORDER BY NUM_RESER DESC;`

* Encontrar el cliente que ha realizado la mayor cantidad de alquileres.
`SELECT ID_CLIENTE, COUNT(*) AS NUM_ALQUI FROM AlquilerPLSQL
GROUP BY ID_CLIENTE
ORDER BY NUM_ALQUI DESC 
FETCH FIRST 1 ROWS ONLY;`

* Calcular el promedio de años de los autos en la tabla "Auto".
`SELECT AVG(ANO) AS PROM_AÑO FROM AutoPLSQL`

### Subconsultas:

* Mostrar los clientes que han realizado al menos una reserva.
`SELECT C.*,R.ID_RESERVA  FROM ClientePLSQL C
INNER JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE;`

-- otra forma de hacerlo
SELECT * FROM ClientePLSQL
WHERE ID_CLIENTE IN (SELECT DISTINCT ID_CLIENTE FROM ReservaPLSQL);

* Mostrar los autos que no han sido alquilados aún.
`SELECT * FROM AutoPLSQL
WHERE ID_AUTO NOT IN (SELECT ID_AUTO FROM AlquilerPLSQL);`

* Encontrar los clientes que han alquilado el mismo auto más de una vez.
`SELECT A.ID_CLIENTE, C.NOMBRE, A.ID_AUTO, COUNT(*) AS NUM_ALQUILERES FROM AlquilerPLSQL A
JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE
GROUP BY A.ID_CLIENTE, C.NOMBRE, A.ID_AUTO
HAVING COUNT(*) > 1;`

--otra forma
`SELECT * FROM ClientePLSQL
WHERE ID_CLIENTE IN (
    SELECT ID_CLIENTE
    FROM AlquilerPLSQL
    GROUP BY ID_CLIENTE, ID_AUTO
    HAVING COUNT(*) > 1
);`

* Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven.
`SELECT DISTINCT C.* FROM ClientePLSQL C
JOIN AlquilerPLSQL A ON C.ID_CLIENTE = A.ID_CLIENTE
JOIN ReservaPLSQL R ON A.ID_RESERVA = R.ID_RESERVA
JOIN SucursalPLSQL S ON S.ID_SUCURSAL =R.ID_SUCURSAL
WHERE S.CIUDAD = R.CIUDAD;`
---NO PUDE
