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









