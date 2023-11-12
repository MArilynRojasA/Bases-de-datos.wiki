# **EJERCICIOS TERCER CICLO (81-90):**

* **`CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';`** : 

La vista llamada **vista_clientes_alquilados_sucursal**, está diseñada para mostrar los nombres de los clientes que han alquilado autos en la "Sucursal Central," junto con la marca y el modelo de los autos alquilados. Pero, de la forma que esta escrita no es correcto ya que nos falta realizar la unión con la tabla **Autos** quien es la que cuenta con la información de Marca y Modelo. la forma correcta de realizar la consulta es: `CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT C.NOMBRE, A.MARCA, A.MODELO FROM ClientePLSQL c JOIN ReservaPLSQL R ON C.ID_CLIENTE = R.ID_CLIENTE JOIN SucursalPLSQL S ON R.ID_SUCURSAL = S.ID_SUCURSAL JOIN AlquilerPLSQL AL ON AL.ID_RESERVA = AL.ID_RESERVA JOIN AutoPLSQL A ON AL.ID_AUTO = A.ID_AUTO
WHERE s.nombre = 'Sucursal Central';`

* **`CREATE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';`** :

La vista llamada **vista_autos_alquilados_cliente_fecha**, está diseñada para mostrar la marca y el modelo de los autos que han sido alquilados por un cliente específico en una fecha determinada (en este caso, el cliente con id_cliente = 1 y la fecha de inicio 2023-09-27). Realiza una unión entre las tablas AutoPLSQL y AlquilerPLSQL utilizando el campo id_auto para relacionar los autos con los alquileres.

* **`CREATE VIEW vista_alquileres_mas_7dias AS SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;`** :

La vista llamada **vista_alquileres_mas_7dias**, muestra todos los registros de la tabla AlquilerPLSQL donde la diferencia entre la fecha de finalización (fecha_fin) y la fecha de inicio (fecha_inicio) es mayor que 7 días.

* **`CREATE VIEW vista_clientes_mas_alquileres AS SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC;`** :

La vista llamada **vista_clientes_mas_alquileres**, está diseñada para mostrar los nombres de los clientes junto con el número de alquileres que han realizado. Realiza una unión entre las tablas ClientePLSQL y AlquilerPLSQL utilizando el campo id_cliente para relacionar a los clientes con los alquileres que han realizado. La vista cuenta la cantidad de alquileres realizados por cada cliente utilizando la función COUNT(*) y la agrupa por el nombre del cliente (GROUP BY c.nombre). Luego, ordena los resultados en orden descendente según el número de alquileres (ORDER BY numero_alquileres DESC).

* **`CREATE VIEW vista_autos_mas_alquileres AS SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC;`** :

La vista llamada **vista_autos_mas_alquileres**, está diseñada para mostrar la marca y el modelo de los autos junto con el número de alquileres que han tenido. Realiza una unión entre las tablas AutoPLSQL y AlquilerPLSQL utilizando el campo id_auto para relacionar los autos con los alquileres correspondientes. La vista cuenta la cantidad de alquileres que ha tenido cada combinación de marca y modelo de auto utilizando la función COUNT(*) y agrupa los resultados por la marca y modelo del auto (GROUP BY a.marca, a.modelo). Luego, ordena los resultados en orden descendente según el número de alquileres (ORDER BY numero_alquileres DESC).

* **`CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC;`** :

La vista llamada **vista_sucursales_mas_alquileres**, está diseñada para mostrar el nombre de las sucursales junto con el número de alquileres que han tenido. Realiza una unión entre las tablas SucursalPLSQL, ReservaPLSQL y AlquilerPLSQL, utilizando sus relaciones (id_sucursal y id_reserva) para relacionar las sucursales con los alquileres correspondientes. La vista cuenta la cantidad de alquileres que ha tenido cada sucursal utilizando la función COUNT(*) y agrupa los resultados por el nombre de la sucursal (GROUP BY s.nombre). Luego, ordena los resultados en orden descendente según el número de alquileres (ORDER BY numero_alquileres DESC). Pero, de la forma que está escrita la consulta no es correcta ya que falta la union entre lla tabla sucursal y el alquiler que se realiza a través de la tabla reserva, para que la consulta funcione correctamente se debe escribir de la siguiente forma: `CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN ReservaPLSQL r ON s.id_sucursal = r.id_sucursal JOIN AlquilerPLSQL al ON r.id_reserva = al.id_reserva GROUP BY s.nombre ORDER BY numero_alquileres DESC;`

* **`CREATE VIEW vista_meses_mas_alquileres AS SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; `** :

La vista llamada **vista_meses_mas_alquileres**, está diseñada para mostrar los meses junto con el número de alquileres que han tenido lugar en cada mes. 
La vista utiliza la función EXTRACT(MONTH FROM fecha_inicio) para extraer el mes a partir de la fecha de inicio de cada alquiler. Luego, cuenta la cantidad de alquileres que han tenido lugar en cada mes utilizando la función COUNT(*). Los resultados se agrupan por mes (usando GROUP BY EXTRACT(MONTH FROM fecha_inicio)) para mostrar la cantidad de alquileres por mes. Finalmente, los resultados se ordenan en orden descendente según el número de alquileres (ORDER BY numero_alquileres DESC).

* **`CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC;`** :

Esta vista genera un error se debe a un problema con la función EXTRACT y DAYOFWEEK en Oracle SQL. Oracle SQL no proporciona una función DAYOFWEEK directamente, lo que está causando el error. En Oracle SQL, puedes usar la función TO_CHAR junto con el formato 'D' para extraer el día de la semana. Si la escribimos de la siguiente forma la vista funciona `CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT TO_NUMBER(TO_CHAR(fecha_inicio, 'D')) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY TO_NUMBER(TO_CHAR(fecha_inicio, 'D')) ORDER BY numero_alquileres DESC;
` La vista llamada **vista_dias_semana_mas_alquileres**, tiene como objetivo mostrar los días de la semana junto con el número de alquileres que han tenido lugar en cada día. La vista utiliza la función TO_CHAR para extraer el número del día de la semana a partir de la fecha de inicio de cada alquiler y lo convierte en un número. Luego, cuenta la cantidad de alquileres que han tenido lugar en cada día de la semana utilizando la función COUNT(*).
Los resultados se agrupan por el número del día de la semana (usando GROUP BY TO_NUMBER(TO_CHAR(fecha_inicio, 'D'))) para mostrar la cantidad de alquileres por día de la semana. Finalmente, los resultados se ordenan en orden descendente según el número de alquileres (ORDER BY numero_alquileres DESC).

* **`CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC; `** :

La vista llamada **vista_alquileres_mas_caros** está diseñada para mostrar todos los registros de la tabla AlquilerPLSQL, ordenados en orden descendente según una columna que representa el precio de los alquileres. Sin embargo, si la tabla AlquilerPLSQL no contiene una columna de precio, esta vista no realizará ninguna acción y generará un error, ya que no se puede ordenar por una columna que no existe en la tabla.

* **`CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;`** :

La vista llamada **vista_alquileres_mas_baratos** está diseñada para mostrar todos los registros de la tabla AlquilerPLSQL, ordenados en orden ascendente según una columna que representa el precio de los alquileres. Sin embargo, si la tabla AlquilerPLSQL no contiene una columna de precio, esta vista no realizará ninguna acción y generará un error, ya que no se puede ordenar por una columna que no existe en la tabla.




