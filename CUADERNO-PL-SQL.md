# **EJERCICIOS PRIMER CICLO (1-30):**

### **Consultas Básicas:**
Estas consultas recuperan y presentan de manera integral todos los registros contenidos en las tablas especificadas tras la palabra **FROM** Cada sentencia **SELECT** extrae y muestra la totalidad de los datos almacenados en la tabla correspondiente.

1. * Mostrar todos los clientes en la tabla "ClientePLSQL".
**`SELECT * FROM ClientePLSQL;`**
2. * Mostrar todos los autos en la tabla "AutoPLSQL". 
**`SELECT * FROM AutoPLSQL;`**
3. * Mostrar todos los alquileres en la tabla "AlquilerPLSQL".
**`SELECT * FROM AlquilerPLSQL;`**
4. * Mostrar todas las sucursales en la tabla "SucursalPLSQL".
**`SELECT * FROM SucursalPLSQL;`**
5. * Mostrar todas las reservas en la tabla "ReservaPLSQL".
**`SELECT * FROM ReservaPLSQL;`**

### **Filtros y Ordenamiento:**
A continuación, se realizan consultas de filtrado y ordenamiento para responder preguntas en específico como, por ejemplo:

6. * Mostrar los clientes que se llaman "Juan".
**`SELECT *FROM ClientePLSQL WHERE NOMBRE LIKE '%Juan%';`** 

En esta consulta SQL, utilizamos la cláusula **LIKE** para realizar un filtrado en la tabla 'ClientePLSQL'. El operador **%** en el patrón **%Juan%** es un comodín que representa cero, uno o varios caracteres. En este contexto, significa que estamos buscando registros en los que el campo **'NOMBRE'** contiene la palabra 'Juan' en cualquier posición. Esto permite encontrar clientes cuyos nombres pueden tener otros caracteres antes o después de **'Juan'**, y aún así serán incluidos en el resultado. El resultado generado fue tabla con 3 registros encontrados que contiene el nombre Juan (Juan Wilson, Juan Baker y Juan Ortiz) con la información de todas las variables de la gtabla ClientePLSQL.

7. * Mostrar los autos de marca "Toyota".
**`SELECT * FROM AutoPLSQL WHERE MARCA = 'Toyota';`** 

Esta consulta SQL está diseñada para filtrar la tabla **'AutoPLSQL'** según un criterio específico. En este caso, estamos buscando registros en los que el campo **'MARCA'** sea igual a **'Toyota'**. Sin embargo, es importante destacar que, según los resultados obtenidos, parece que la marca 'Toyota' no tiene registros dentro de la tabla **'AutoPLSQL'**.
 
8. * Mostrar los alquileres que ocurrieron después de una fecha específica.
**`SELECT *FROM AlquilerPLSQL WHERE fecha_inicio > '27-08-23';`**

En esta consulta SQL se busca seleccionar todos los registros de la tabla **"AlquilerPLSQL"** donde la columna **"FECHA_INICIO"** es posterior al **27 de agosto de 2023**. 

9. * Mostrar las sucursales ubicadas en "Madrid".
**`SELECT * FROM SucursalPLSQL WHERE PAIS= 'Madrid';`** 

Esta consulta SQL se encarga de filtrar la tabla **'SucursalPLSQL'** en base a un país específico, que en este caso es Ciudad **'Madrid'**. Sin embargo, los resultados de la consulta indican que no existe ninguna sucursal ubicada en el país de **Madrid**. 

10. * Mostrar las reservas realizadas por un cliente específico.
**`SELECT * FROM ReservaPLSQL WHERE ID_CLIENTE ='780'`**

Esta consulta SQL tiene como objetivo filtrar la tabla **'ReservaPLSQL'** en función de un valor específico en la columna **'ID_CLIENTE'**, que en este caso es **'780'**. Los resultados de la consulta muestran una tabla que contiene todas las reservas realizadas por el cliente con el ID 780.

### **Join y Relaciones:**
11. * Mostrar los alquileres con los nombres de los clientes y las marcas de los autos.
**`SELECT A.*, C.NOMBRE AS NOMBRE_CLIENTE, AU.MARCA FROM AlquilerPLSQL A**
**JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE**
**JOIN AutoPLSQL AU ON A.ID_AUTO = AU. ID_AUTO;`**

Esta consulta seleccionará todos los campos de la tabla **"AlquilerPLSQL"** y, para cada alquiler, incluirá el nombre del cliente (campo "NOMBRE_CLIENTE") de la tabla **"ClientePLSQL"** y la marca del automóvil (campo "MARCA") de la tabla **"AutoPLSQL"**.

12. * Mostrar los clientes que han realizado reservas en una sucursal específica.
**`SELECT C.*, S.PAIS AS SUCURSAL_PAIS, R.ID_RESERVA FROM ClientePLSQL C**
**JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE**
**JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL**
**WHERE S.PAIS ='Macao';`**

Esta consulta seleccionará todos los campos de la tabla **'ClientePLSQL'** para los clientes que han realizado reservas en sucursales ubicadas en **'Macao'**. También incluirá el campo **'ID_RESERVA'** de la tabla **'ReservaPLSQL'** y el campo **'PAIS'** de la tabla **'SucursalPLSQL'** con el alias **'SUCURSAL_PAIS'** para las sucursales en **'Macao'**.

13. * Mostrar los autos que han sido alquilados junto con los nombres de los clientes.
**`SELECT A.*,C.NOMBRE AS NOMBRE_CLIENTE FROM AlquilerPLSQL A**
**JOIN AutoPLSQL AU ON A.ID_AUTO = AU.ID_AUTO**
**JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE;`**

Esta consulta seleccionará todos los campos de la tabla **"AlquilerPLSQL"** y, para cada alquiler, incluirá el nombre del cliente (campo "NOMBRE") de la tabla **"ClientePLSQL"** con el alias **"NOMBRE_CLIENTE"** y los detalles del automóvil alquilado de la tabla **"AutoPLSQL"***.

14. * Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.
**`SELECT R.*, C.NOMBRE AS NOMBRE_CLIENTE, S.CIUDAD FROM ReservaPLSQL R**
**JOIN ClientePLSQL C ON R.ID_CLIENTE = C.ID_CLIENTE**
**JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL;`**

Esta consulta seleccionará todos los campos de la tabla **"ReservaPLSQL"** y, para cada reserva, incluirá el nombre del cliente (campo "NOMBRE_CLIENTE") de la tabla **"ClientePLSQL"** y la ciudad de la sucursal (campo "CIUDAD") de la tabla "**SucursalPLSQL"**. 

15. * Mostrar los clientes que no han realizado ninguna reserva.
**`SELECT C.* FROM ClientePLSQL C**
**LEFT JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE**
**WHERE R.ID_RESERVA IS NULL;`**

La consulta SQL realiza una operación **LEFT JOIN** para seleccionar todos los registros de la tabla **"ClientePLSQL"** (alias "C") donde no existe una correspondencia en la tabla **"ReservaPLSQL"** (a través de la columna "ID_CLIENTE") utilizando la condición de que **"ID_RESERVA"** sea nulo en la tabla **"ReservaPLSQL"**.

### **Agregación y Agrupamiento:**
16. * Contar cuántos autos hay de cada marca en la tabla "Auto".
**`SELECT MARCA, COUNT(*)AS CANTIDAD FROM AutoPLSQL**
**GROUP BY MARCA;`**

Esta consulta será una lista que muestra cada marca de automóvil y la cantidad de autos de esa marca presentes en la tabla **"AutoPLSQL"**. 

17. * Calcular la duración promedio de los alquileres.
**`SELECT AVG(MONTHS_BETWEEN(FECHA_FIN, FECHA_INICIO)) AS DUR_PROMED FROM AlquilerPLSQL`**

La consulta SQL calcula la duración promedio de los alquileres en la tabla **"AlquilerPLSQL"** utilizando la función AVG con la función MONTHS_BETWEEN para calcular la diferencia en meses entre las fechas **"FECHA_FIN"** y **"FECHA_INICIO"**. El resultado de esta consulta será un solo valor.

18. * Mostrar el número total de reservas realizadas en cada sucursal.
**`SELECT SUCURSALPLSQL.NOMBRE, COUNT(*) AS TOTAL_DE_RESERVAS FROM ReservaPLSQL**
**JOIN SUCURSALPLSQL ON ReservaPLSQL.ID_SUCURSAL = SUCURSALPLSQL.ID_SUCURSAL**
**GROUP BY SUCURSALPLSQL.NOMBRE**
**ORDER BY TOTAL_DE_RESERVAS DESC;`**

Esta consulta mostrará el nombre de la sucursal y el total de reservas realizadas en cada una, con las sucursales con más reservas en la parte superior debido a la ordenación descendente.

19. * Encontrar el cliente que ha realizado la mayor cantidad de alquileres.
**`SELECT ID_CLIENTE, COUNT(*) AS CANTIDAD_DE_ALQUILER FROM AlquilerPLSQL**
**GROUP BY ID_CLIENTE**
**ORDER BY CANTIDAD_DE_ALQUILERES DESC**
**FETCH FIRST 1 ROW ONLY;`**

Esta consulta proporciona la cantidad de alquileres realizados por cada cliente en la tabla **"AlquilerPLSQL"**, agrupará los resultados por **"ID_CLIENTE"** y luego ordenará los resultados en orden descendente según la cantidad de alquileres. La cláusula **"FETCH FIRST 1 ROW ONLY"** se utiliza para limitar los resultados a la primera fila, que corresponderá al cliente que ha realizado la mayor cantidad de alquileres.

--Otra forma de realizarlo agregando el nombre del cliente: 
**`SELECT C.ID_CLIENTE, C.NOMBRE AS NOMBRE_CLIENTE, COUNT(A.ID_CLIENTE) AS CANTIDAD_DE_ALQUILERES FROM ClientePLSQL C**
**JOIN AlquilerPLSQL A ON C.ID_CLIENTE = A.ID_CLIENTE**
**GROUP BY C.ID_CLIENTE, C.NOMBRE**
**ORDER BY CANTIDAD_DE_ALQUILERES DESC**
**FETCH FIRST 1 ROW ONLY;`**

20. * Calcular el promedio de años de los autos en la tabla "Auto".
**`SELECT AVG(ANO)AS PROM_AÑO FROM AutoPLSQL`**

Esta consulta calcula el promedio de los valores en la columna "AÑO" de la tabla **"AutoPLSQL** y muestra el resultado en una columna llamada **"PROM_AÑO"**. El resultado será el promedio de los valores en la columna **"AÑO"** de todos los registros en la tabla **"AutoPLSQL"**.

### **Subconsultas:**
21. * Mostrar los clientes que han realizado al menos una reserva.
**`SELECT DISTINCT C.* FROM ClientePLSQL C**
**INNER JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE;`**

La consulta utiliza un **INNER JOIN** para combinar la tabla **"ClientePLSQL"** con la tabla **"ReservaPLSQL"** en función del campo **"ID_CLIENTE"** y luego utiliza la cláusula **DISTINCT** para garantizar que cada cliente se muestre solo una vez en los resultados, incluso si han realizado múltiples reservas.
El resultado de esta consulta mostrará la información de los clientes que han realizado al menos una reserva en la tabla **"ReservaPLSQL"**. Cada cliente se mostrará solo una vez en los resultados, independientemente de la cantidad de reservas que hayan realizado.

-- otra forma de hacerlo
**`SELECT * FROM ClientePLSQL**
**WHERE ID_CLIENTE IN (SELECT DISTINCT ID_CLIENTE FROM ReservaPLSQL);`**

22. * Mostrar los autos que no han sido alquilados aún.
**`SELECT * FROM AutoPLSQL**
**WHERE ID_AUTO NOT IN (SELECT ID_AUTO FROM AlquilerPLSQL);`**

La consulta compara los autos disponibles en la tabla **"AutoPLSQL"** con los autos que han sido alquilados en la tabla **"AlquilerPLSQL"**. Utiliza la condición ID_AUTO NOT IN para identificar los autos que no tienen registros de alquiler asociados.

23. * Encontrar los clientes que han alquilado el mismo auto más de una vez.
**`SELECT A.ID_CLIENTE, C.NOMBRE, A.ID_AUTO, COUNT(*) AS NUM_ALQUILERES FROM AlquilerPLSQL A**
**JOIN ClientePLSQL C ON A.ID_CLIENTE = C.ID_CLIENTE**
**GROUP BY A.ID_CLIENTE, C.NOMBRE, A.ID_AUTO**
**HAVING COUNT(*) > 1;`**

Esta consulta mostrará los clientes que han alquilado el mismo automóvil en más de una ocasión, junto con el ID del cliente, el nombre del cliente y el ID del automóvil.

--otra forma
**`SELECT * FROM ClientePLSQL**
**WHERE ID_CLIENTE IN (**
    **SELECT ID_CLIENTE**
    **FROM AlquilerPLSQL**
    **GROUP BY ID_CLIENTE, ID_AUTO**
    **HAVING COUNT(*) > 1);`**

24. * Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven.
**`SELECT C.ID_CLIENTE, C.NOMBRE, C.CIUDAD_RESIDENCIA, A.CIUDAD AS CIUDAD_ALQUILA**
** FROM (SELECT C.ID_CLIENTE, C.NOMBRE, SUBSTR(C.DIRECCION, 1, INSTR(C.DIRECCION, ',')-1) AS CIUDAD_RESIDENCIA FROM CLIENTEPLSQL C) C** 
**INNER JOIN AlquilerPLSQL AL ON C.ID_CLIENTE = AL.ID_CLIENTE**
**INNER JOIN ReservaPLSQL R ON AL.ID_RESERVA = R.ID_RESERVA**
**INNER JOIN SucursalPLSQL AL ON R.ID_SUCURSAL = S.ID_SUCURSAL**
**WHERE C.CIUDAD_RESIDENCIA = A.CIUDAD;`**

se utiliza una subconsulta para calcular la ciudad de residencia de los clientes y luego se compara con la ciudad de la sucursal en la cláusula WHERE. La subconsulta extrae la ciudad de residencia de la dirección del cliente utilizando SUBSTR y INSTR. El resultado se almacena en una columna calculada llamada ciudad_residencia. Luego, la consulta principal se une con esta subconsulta y realiza la comparación en la cláusula WHERE.

25. * Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva._
**`SELECT DISTINCT AU.MARCA, AU.MODELO FROM AutoPLSQL AU**
**INNER JOIN AlquilerPLSQL AL ON AU.ID_AUTO = AL.ID_AUTO**
**INNER JOIN ReservaPLSQL R ON AL.ID_RESERVA = R.ID_RESERVA**
**WHERE AU.ID_AUTO IN (SELECT ID_AUTO FROM AlquilerPLSQL WHERE ID_SUCURSAL = R.ID_SUCURSAL);`**

Utiliza las tablas AutoPLSQL, AlquilerPLSQL y ReservaPLSQL. Se seleccionan los modelos de autos distintos (sin duplicados) que cumplen con esta condición. La consulta se basa en las relaciones entre las tablas, donde se relacionan los autos alquilados con las reservas y, finalmente, se filtran aquellos autos que se alquilaron en la misma sucursal de la reserva.

### **Actualizaciones y Eliminaciones:**
26. * Actualizar la dirección de un cliente específico.
**`UPDATE ClientePLSQL SET DIRECCION = 'AVENIDA PEPITO PEREZ' WHERE ID_CLIENTE = '625';**
--verificación
**SELECT *FROM ClientePLSQL WHERE ID_CLIENTE ='625';`**

El comando UPDATE actualiza la dirección de un cliente específico en la base de datos. En este caso, cambia la dirección del cliente con el ID 625 a 'AVENIDA PEPITO PEREZ'.

27. * Eliminar un auto de la tabla "Auto".
**`DELETE FROM AutoPLSQL WHERE ID_AUTO='10';`**

La consulta elimina el registro de la tabla "AutoPLSQL" en el que la columna "ID_AUTO" sea igual a '10'. Esta es una forma adecuada de eliminar un registro específico de la tabla.

28. * Marcar una reserva como completada actualizando la fecha de fin.
**`UPDATE AlquilerPLSQL SET FECHA_FIN = SYSDATE WHERE ID_RESERVA = '864';`**

Esta consulta seleccionará la columna "FECHA_FIN" de la tabla **"AlquilerPLSQL"** donde el "ID_RESERVA" es igual a '864'. Si la actualización se ha realizado con éxito, esta consulta mostrará la fecha y hora actuales en la columna **"FECHA_FIN"**, lo que indica que la reserva se ha marcado como completada.

29. * Eliminar todas las reservas realizadas por un cliente específico.
**`DELETE FROM ReservaPLSQL WHERE ID_CLIENTE ='780'`**

Después de ejecutar esta sentencia DELETE, todos los registros de reservas asociados al cliente con **ID '780'** se eliminarán de la tabla **"ReservaPLSQL"**.

30. * Actualizar el año de un auto en la tabla "Auto".
**`UPDATE AutoPLSQL SET ANO ='2030' WHERE ID_AUTO ='2';`**

El comando actualiza el año del auto con ID '2' en la tabla **"AutoPLSQL"** a **'2030'**. Después de ejecutar esta sentencia UPDATE, el año del auto con ID '2' se modificará a '2030'.