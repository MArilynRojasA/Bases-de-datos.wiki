# **EJERCICIOS SEGUNDO CICLO (31-80):**

* **`SELECT * FROM ClientePLSQL;`** : Esta consulta es para seleccionar y mostrar todos los registros de la tabla ClientePLSQL con sus respectivas variables o detalles que se han creado en dicha tabla.

* **`SELECT * FROM AutoPLSQL;`** : Esta consulta es para seleccionar y mostrar todos los registros de la tabla AutoPLSQL con sus respectivas variables o detalles que se han creado en dicha tabla.

* **`SELECT * FROM AlquilerPLSQL;`** : Esta consulta es para seleccionar y mostrar todos los registros de la tabla AlquilerPLSQL con sus respectivas variables o detalles que se han creado en dicha tabla.

* **`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente;`** : Esta consulta utiliza las tablas **"ClientePLSQL"** y **"AlquilerPLSQL"** y establece una relación entre ellas a través de la columna **"id_cliente"**, permitiendo mostrar el nombre del cliente junto con la información del auto que han alquilado. Pero existe un error en esta consulta ya que la tabla **"AlquilerPLSQL"** no tiene la información del auto alquilado como la marca y el modelo, para que la consulta funcione se debe escribir de la siguiente forma: **`SELECT c.nombre, AU.marca, AU.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN AutoPLSQL AU ON AU.ID_AUTO = A.ID_AUTO;`**

* **`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto;`** :Esta consulta combina información de las tablas **"AutoPLSQL"** y **"AlquilerPLSQL"** se utiliza el **JOIN** para combinar información de ambas tablas, la relación se establece mediante la columna **id_auto** que se encuetra en las dos tablas. Esto significa que la consulta muestra información de los autos que han sido alquilados, incluyendo la marca, el modelo y el año de fabricación de cada auto. 

* **`SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1;`** : Esta consulta selecciona todos los registros de la tabla **"AlquilerPLSQL"** en los cuales el **"id_cliente"** es igual a 1. Esto significa que la consulta muestra todos los alquileres realizados por el cliente con un **"id_cliente"** igual a 1 en la base de datos.

* **`SELECT * FROM AlquilerPLSQL WHERE id_auto = 1;`** :Esta consulta selecciona todos los registros de la tabla **"AlquilerPLSQL"** en los cuales el **"id_auto"** es igual a 1. Esto significa que la consulta muestra todos los alquileres realizados por el auto con un **"id_auto"** igual a 1 en la base de datos.

* **`SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1;`** :Esta consulta selecciona todos los registros de la tabla **"AlquilerPLSQL"** en los cuales el **"id_sucursal"** es igual a 1. Esto significa que la consulta muestra todos los alquileres realizados en la sucursal con un **"id_sucursal"** igual a 1 en la base de datos.

* **`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27';`** :Esta consulta selecciona todos los registros de la tabla "AlquilerPLSQL" en los cuales la fecha de inicio ("fecha_inicio") es igual a '2023-09-27'. Esto significa que la consulta mostrará todos los alquileres que comenzaron el 27 de septiembre de 2023 en la base de datos. Sin embargo, existe un error ya que el formato de la fecha no es la adecuada, para que la consulta funciones se pueden realizar de las siguientes 2 maneras: 
    -1. `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '27-09-23'`
    -2. `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = TO_DATE('2023-09-27', 'YYYY-MM-DD');`
 
* **`SELECT COUNT(*) FROM AlquilerPLSQL;`** :Esta consulta cuenta el número de registros en la tabla **"AlquilerPLSQL"**. Al ejecutar esta consulta, se obtiene como resultado el recuento total de registros en esa tabla. 

* **`SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';`** :Esta consulta busca identificar los nombres de los clientes que han alquilado autos en la "Sucursal Central". Para debemos realizar un **JOIN** más a la consulta anteriormente indicada ya que no existe la union entre el id_sucursal con el id_alquiler para lograrlo, se establecen conexiones entre las tablas de clientes, alquileres, reservas y sucursales, y se filtran los resultados para incluir solo aquellos relacionados con la "Sucursal Central" - forma correcta de la consulta: **`SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN ReservaPLSQL R ON A.ID_RESERVA = R.ID_RESERVA JOIN SucursalPLSQL s ON R.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central'** .
`.  

* **`SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';`** :Esta consulta muestra la marca y el modelo de los autos alquilados por el cliente con "id_cliente" igual a '1' en la fecha de inicio '27-09-2023'. Pero existe un error en esta consulta ya que la fecha no se encuentra en el formato adecuado, deben ser '27-09-23' o escribirla de la siguiente forma: fecha_inicio = TO_DATE('2022-11-27', 'YYYY-MM-DD'). un ejemplo de como podemos emplear esta consulta correctamente `SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = '23' AND al.fecha_inicio = '27-11-22'`

* **`SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;`** :Esta consulta selecciona todos los registros de la tabla **"AlquilerPLSQL"** en los cuales la diferencia entre la fecha de finalización (**"fecha_fin"**) y la fecha de inicio (**"fecha_inicio"**) es mayor que 7 días.

* **`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`** :Esta consulta está diseñada para encontrar al cliente que ha realizado la mayor cantidad de alquileres, pero existe un error y es que la cláusula **"LIMIT"** no se utiliza en Oracle para limitar la cantidad de filas devueltas. En Oracle, se puede utilizar la cláusula **"FETCH FIRST"** para lograr el mismo resultado. La consulta correcta es `SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;` 

* **`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`** :Esta consulta muestra la marca y el modelo del automóvil que ha sido alquilado con mayor frecuencia en la base de datos, junto con el número de veces que ha sido alquilado. igual que la consulta anterior el **"LINIT"** no es correcto en Oracle. 

_* **`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`** :_

* **`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`** :Esta consulta cuenta la cantidad de alquileres realizados en cada mes y muestra el mes en el que se ha realizado la mayor cantidad de alquileres, junto con el número de alquileres realizados en ese mes.

* **`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`** Se corrige esta consulta ya que **"DAYOFWEEK"**no es una función estándar en Oracle SQL. Es posible que esté diseñada para ejecutarse en un sistema de gestión de bases de datos diferente que admita esta función, como MySQL. consulta corregida: `SELECT EXTRACT(DAY FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAY FROM fecha_inicio)
ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;` Esta consulta utiliza la función EXTRACT para extraer el día del mes a partir de la fecha de inicio de los alquileres en la tabla **"AlquilerPLSQL."** Luego, la consulta cuenta la cantidad de alquileres realizados en cada día del mes y muestra el día del mes con la mayor cantidad de alquileres. 

* **`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`** :Esta consulta genera un error ya que la columna **"precio"** no es un identificador válido en la tabla **"AlquilerPLSQL"**. Esto se debe a que la tabla "AlquilerPLSQL" no contiene una columna llamada "precio".

* **`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;`** :Esta consulta genera un error ya que la columna **"precio"** no es un identificador válido en la tabla **"AlquilerPLSQL"**. Esto se debe a que la tabla "AlquilerPLSQL" no contiene una columna llamada "precio".

* **`SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%';`** :En esta consulta SQL, utilizamos la cláusula LIKE para realizar un filtrado en la tabla 'ClientePLSQL'. El operador % en el patrón %Juan% es un comodín que representa cero, uno o varios caracteres. En este contexto, significa que estamos buscando registros en los que el campo 'NOMBRE' contiene la palabra 'Juan' en cualquier posición. Esto permite encontrar clientes cuyos nombres pueden tener otros caracteres antes o después de 'Juan', y aun así serán incluidos en el resultado. El resultado generado fue tabla con 3 registros encontrados que contiene el nombre Juan (Juan Wilson, Juan Baker y Juan Ortiz) con la información de todas las variables de la gtabla ClientePLSQL.

* **`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000; `** :Esta consulta genera error ya que en la tabla **AutoPLSQL** no existe una variable que se llame **precio**. 

* **`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; `** :Esta consulta genera error ya que se está utilizando una consulta SQL con una cadena de formato que no coincide con el formato real de la fecha, una forma de emplear esta consulta correctamente es de la siguiente forma: `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '01-09-23' AND '30-09-23';`

* **`SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente WHERE c.direccion LIKE '%Bogotá%';`** :Esta consulta generar error ya que estamos haciendo referencia a las variables **marca** y **modelo** de la tabla **AlquilerPLSQL**, pero estas variables no existen en esta tabla, pertenecen a la tabla de **AutosPLSQL**, para que la consulta funcione debemos relacionar la tabla que contiene estas dos variables, una forma de realizarlo es: `SELECT c.nombre, au.marca, au.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente 
JOIN AutoPLSQL au ON au.ID_AUTO = A.ID_AUTO WHERE c.direccion LIKE '%Bogotá%';
`

* **`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_reserva = 1;`** :Esta consulta selecciona la marca, modelo y año de los autos que están siendo alquilados en la reserva con un ID igual a 1. La consulta utiliza la operación JOIN para combinar las tablas "AutoPLSQL" y "AlquilerPLSQL" basándose en la columna "id_auto" que es la clave que relaciona ambas tablas.

* **`SELECT * FROM AlquilerPLSQL WHERE id_cliente IN (1, 2, 3);`** :Esta consulta selecciona todos los registros de la tabla "AlquilerPLSQL" donde el valor en la columna "id_cliente" está contenido en el conjunto (1, 2, 3). Esto recuperará todos los registros de alquiler que están asociados a los clientes con ID 1, 2 o 3.

* **`SELECT * FROM AlquilerPLSQL WHERE id_auto IN (1, 2, 3);`** :Esta consulta selecciona todos los registros de la tabla "AlquilerPLSQL" donde el valor en la columna "id_auto" está contenido en el conjunto (1, 2, 3). Esto recuperará todos los registros de alquiler que están asociados a los autos con ID 1, 2 o 3.

* **`SELECT * FROM AlquilerPLSQL WHERE id_sucursal IN (1, 2, 3);`** :Esta consulta genera error ya que en la tabla "AlquilerPLSQL" no existe una variable que sea "id_sucursal".

* **`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_cliente IN (1, 2, 3);`** Como se ha indicado anteriormente el formato de la fecha no es el correcto, pero si realizamos la consulta en el formato correcto que sería así: `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '01-09-22' AND '01-09-23' AND id_cliente IN (1, 2, 3);` Esta consuta SQL, selecciona todos los registros de la tabla "AlquilerPLSQL" donde la columna "fecha_inicio" esté en el rango '01-09-23' al '30-09-23' y donde la columna "id_cliente" esté asociados al ID 1, 2 y 3.

* **`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_auto IN (1, 2, 3);`** :Como se ha indicado anteriormente el formato de la fecha no es el correcto, pero si realizamos la consulta en el formato correcto que sería así: `SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '01-09-23' AND '30-09-23' AND id_auto IN (1, 2, 3); ` Esta consuta SQL, selecciona todos los registros de la tabla "AlquilerPLSQL" donde la columna "fecha_inicio" esté en el rango '01-09-23' al '30-09-23' y donde la columna "id_auto" esté asociados a los autos con ID 1, 2 y 3.

* **`SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3);`** :Esta consulta genera error ya que en la tabla "AlquilerPLSQL" no se encuentra una variable con el "id_sucursal". 

* **`SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;`** :Esta consulta está diseñada para encontrar al cliente que ha realizado la mayor cantidad de alquileres, pero existe un error y es que la cláusula **"LIMIT"** no se utiliza en Oracle para limitar la cantidad de filas devueltas. En Oracle, se puede utilizar la cláusula **"FETCH FIRST"** para lograr el mismo resultado. La consulta correcta es `SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;` 

* **`SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;`** :Esta consulta muestra la marca y el modelo del automóvil que ha sido alquilado con mayor frecuencia en la base de datos, junto con el número de veces que ha sido alquilado. igual que la consulta anterior el **"LINIT"** no es correcto en Oracle. 

* **`SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;`** 

* **`SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`** :Esta consulta cuenta la cantidad de alquileres realizados en cada mes y muestra el mes en el que se ha realizado la mayor cantidad de alquileres, junto con el número de alquileres realizados en ese mes.

* **`SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;`** :Se corrige esta consulta ya que **"DAYOFWEEK"**no es una función estándar en Oracle SQL. Es posible que esté diseñada para ejecutarse en un sistema de gestión de bases de datos diferente que admita esta función, como MySQL. consulta corregida: `SELECT EXTRACT(DAY FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAY FROM fecha_inicio)
ORDER BY numero_alquileres DESC FETCH FIRST 1 ROW ONLY;` Esta consulta utiliza la función EXTRACT para extraer el día del mes a partir de la fecha de inicio de los alquileres en la tabla **"AlquilerPLSQL."** Luego, la consulta cuenta la cantidad de alquileres realizados en cada día del mes y muestra el día del mes con la mayor cantidad de alquileres.  

* **`SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;`** :Esta consulta genera un error ya que la columna **"precio"** no es un identificador válido en la tabla **"AlquilerPLSQL"**. Esto se debe a que la tabla "AlquilerPLSQL" no contiene una columna llamada "precio".
 
* **`SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;`** :Esta consulta genera un error ya que la columna **"precio"** no es un identificador válido en la tabla **"AlquilerPLSQL"**. Esto se debe a que la tabla "AlquilerPLSQL" no contiene una columna llamada "precio".

* **`SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';`** :Esta consulta genera un error ya que la columna **"fecha_inicio"** no es un identificador válido en la tabla "ClientePLSQL ". Esto se debe a que la tabla "ClientePLSQL" no contiene una columna llamanda "fecha_inicio". 

* **`SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';`** :Esta consulta genera un error ya que la columna **"precio"** no es un identificador válido en la tabla **"AutoPLSQL"**. Esto se debe a que la tabla "AutoPLSQL" no contiene una columna llamada "precio".
