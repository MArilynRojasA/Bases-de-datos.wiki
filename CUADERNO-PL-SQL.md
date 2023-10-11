## EJERCICIOS PRIMER CICLO (1-30): 

Para mostrar todos los registros de una tabla en SQL, puedes usar la sentencia _SELECT*_ seguida del _nombre de la tabla_

### Consultas Básicas:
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

* Mostrar los clientes que se llaman "Juan".
`SELECT *FROM ClientePLSQL WHERE NOMBRE LIKE '%Juan%';` 

Su utiliza like para buescar registros que contengan la palabra Juan si se utiliza el = no lo encuentra porque no existe un nombre solo Juan

* Mostrar los autos de marca "Toyota".
`SELECT * FROM AutoPLSQL WHERE MARCA = 'Toyota';`

* Mostrar los alquileres que ocurrieron después de una fecha específica.
`SELECT *FROM AlquilerPLSQL WHERE fecha_inicio = '27-08-23';`

* Mostrar las sucursales ubicadas en "Madrid".
`SELECT * FROM SucursalPLSQL WHERE PAIS= 'Madrid';`

* Mostrar las reservas realizadas por un cliente específico.
`SELECT * FROM ReservaPLSQL WHERE ID_CLIENTE ='780'`

### Join y Relaciones:

* Mostrar los alquileres con los nombres de los clientes y las marcas de los autos.
`SELECT A.*, C.NOMBRE AS NOMBRE_CLIENTE, AU.MARCA FROM AlquilerPLSQL A
JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE
JOIN AutoPLSQL AU ON A.ID_AUTO = AU. ID_AUTO;`

* Mostrar los clientes que han realizado reservas en una sucursal específica.
`SELECT C.*, S.PAIS AS SUCURSAL_PAIS, R.ID_RESERVA FROM ClientePLSQL C
JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE
JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL
WHERE S.PAIS ='Macao';`

* Mostrar los autos que han sido alquilados junto con los nombres de los clientes.
`SELECT A.*,C.NOMBRE AS NOMBRE_CLIENTE FROM AlquilerPLSQL A
JOIN AutoPLSQL AU ON A.ID_AUTO = AU.ID_AUTO
JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE;`

* Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.
`SELECT R.*, C.NOMBRE AS NOMBRE_CLIENTE, S.CIUDAD FROM ReservaPLSQL R
JOIN ClientePLSQL C ON R.ID_CLIENTE = C.ID_CLIENTE
JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL;`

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
