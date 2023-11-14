# **EJERCICIOS TERCER CICLO (91-100):**

* **`CREATE TRIGGER trg_insert_auto
BEFORE INSERT ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles + 1
  WHERE id_auto = NEW.id_auto;
END;
`** : 

Este disparador, llamado **"TRG_INSERT_AUTO"** , se activa antes de realizar una inserción en la tabla "AutoPLSQL." El propósito principal de este disparador es actualizar el contador de autos disponibles en la tabla "AutoPLSQL" al realizar una inserción. Sin embargo, el disparador contiene un error relacionado con la actualización de la columna "numero_disponibles" ya que esta columna no se encuentra dentro de la tabla "AutoPLSQL".

* **`CREATE TRIGGER trg_delete_auto
BEFORE DELETE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles - 1
  WHERE id_auto = OLD.id_auto;
END;
`** : 

Este disparador, llamado **"trg_delete_auto"** , se ejecuta antes de realizar una operación de eliminación (DELETE) en la tabla "AutoPLSQL." Su función es actualizar el número de autos disponibles en la tabla. Sin embargo, el disparador contiene un error relacionado con la actualización de la columna "numero_disponibles" ya que esta columna no se encuentra dentro de la tabla "AutoPLSQL".

* **`CREATE TRIGGER trg_update_auto
BEFORE UPDATE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  IF NEW.numero_disponibles != OLD.numero_disponibles THEN
    UPDATE AutoPLSQL
      SET numero_disponibles = NEW.numero_disponibles
      WHERE id_auto = NEW.id_auto;
  END IF;
END;`** : 

El disparador, llamado **"trg_update_auto"** se ejecuta antes de realizar una operación de actualización (UPDATE) en la tabla "AutoPLSQL." Su función es actualizar el número de autos disponibles en la tabla, pero solo cuando el valor de "numero_disponibles" ha cambiado en la fila que se está actualizando. Sin embargo, el disparador contiene un error relacionado con la actualización de la columna "numero_disponibles" ya que esta columna no se encuentra dentro de la tabla "AutoPLSQL".

* **`CREATE TRIGGER trg_insert_cliente
BEFORE INSERT ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes + 1;
END;`** :  

El disparador, llamado **"trg_insert_cliente"** se ejecuta antes de realizar una operación de inserción (INSERT) en la tabla "ClientePLSQL." Su función es actualizar el número de clientes en la tabla cada vez que se inserta una nueva fila. Sin embargo, el disparador contiene un error relacionado con la actualización de la columna "numero_clientes" ya que esta columna no se encuentra dentro de la tabla "ClientePLSQL".

* **`CREATE TRIGGER trg_delete_cliente
BEFORE DELETE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes - 1;
END;`** : 

El disparador, llamado **"trg_delete_cliente"** se ejecuta antes de realizar una operación de eliminación (DELETE) en la tabla "ClientePLSQL." Su función es actualizar el número de clientes en la tabla cada vez que se elimina una fila. Sin embargo, el disparador contiene un error relacionado con la actualización de la columna "numero_clientes" ya que esta columna no se encuentra dentro de la tabla "ClientePLSQL".

* **`CREATE TRIGGER trg_update_cliente
BEFORE UPDATE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  IF NEW.numero_alquileres != OLD.numero_alquileres THEN
    UPDATE ClientePLSQL
      SET numero_alquileres = NEW.numero_alquileres
      WHERE id_cliente = NEW.id_cliente;
  END IF;
END;`** : 

El disparador, llamado **"trg_update_cliente"** se ejecuta antes de realizar una operación de actualización (UPDATE) en la tabla "ClientePLSQL." Su función es actualizar el número de alquileres de un cliente en la tabla cuando se modifica este valor en una fila. Sin embargo, el disparador contiene un error relacionado con la actualización de la columna "numero_alquileres" ya que esta columna no se encuentra dentro de la tabla "ClientePLSQL".  

* **`CREATE PROCEDURE proc_calcular_precio_alquiler
(
  IN id_alquiler INT,
  IN id_auto INT,
  IN fecha_inicio DATE,
  IN fecha_fin DATE
)
AS
BEGIN
  -- Calcular el precio del alquiler
  DECLARE
    precio_base NUMERIC(10, 2);
    dias_alquiler INT;
  BEGIN
    precio_base := (SELECT precio FROM AutoPLSQL WHERE id_auto = id_auto);
    dias_alquiler := (fecha_fin - fecha_inicio) + 1;
    SET NEW.precio = precio_base * dias_alquiler;
  END;
END;`** :

El procedimiento almacenado **"proc_calcular_precio_alquiler"** calcula el precio de un alquiler de automóvil en función de la fecha de inicio, la fecha de finalización y el precio base del automóvil. Sin embargo, se presenta un error ya que la sintaxis utilizada en el procedimiento parece estar orientada a SQL Server en lugar de Oracle PL/SQL. Además, la consulta intenta utilizar la columna "precio" en las tablas "AlquilerPLSQL" y "AutoPLSQL", pero estas tablas no tienen una columna llamada "precio."  

* **`CREATE PROCEDURE proc_listar_alquileres_cliente
(
  IN id_cliente INT
)
AS
BEGIN
  -- Listar los alquileres del cliente
  SELECT *
  FROM AlquilerPLSQL
  WHERE id_cliente = id_cliente;
END;`** :

El procedimiento almacenado **"proc_listar_alquileres_cliente"** tiene la función de proporcionar una lista de los alquileres realizados por un cliente en particular dentro de la base de datos. Sin embargo, se presenta un error ya que la sintaxis utilizada en el procedimiento parece estar orientada a SQL Server en lugar de Oracle PL/SQL.

* **`CREATE PROCEDURE proc_listar_autos_sucursal
(
  IN id_sucursal INT
)
AS
BEGIN
  -- Listar los autos de la sucursal
  SELECT *
  FROM AutoPLSQL
  WHERE id_sucursal = id_sucursal;
END;`** :

El procedimiento almacenado **"proc_listar_autos_sucursal"** está diseñado para listar los automóviles que pertenecen a una sucursal específica en la base de datos utilizando el ID de sucursal como dato de entrada. Sin embargo, se presenta un error ya que la sintaxis utilizada en el procedimiento parece estar orientada a SQL Server en lugar de Oracle PL/SQL y otro error que existe es que la columna "id_sucursal" no existe en la tabla "AutoPLSQL". 

* **`CREATE PROCEDURE proc_agregar_auto
(
  IN marca VARCHAR(255),
  IN modelo VARCHAR(255),
  IN ano INT,
  IN numero_disponibles INT
)
AS
BEGIN
  -- Insertar un nuevo auto
  INSERT INTO AutoPLSQL (marca, modelo, ano, numero_disponibles)
  VALUES (marca, modelo, ano, numero_disponibles);
END;`** : 

El procedimiento almacenado **"proc_agregar_auto"** se utiliza para ingresar un nuevo automóvil en la base de datos. Para hacerlo, debes proporcionar la marca, modelo, año y la cantidad de unidades disponibles de este automóvil como parámetros de entrada. Sin embargo, se presenta un error ya que la sintaxis utilizada en el procedimiento parece estar orientada a SQL Server en lugar de Oracle PL/SQL.

* **`CREATE PROCEDURE proc_eliminar_auto
(
  IN id_auto INT
)
AS
BEGIN
  -- Eliminar un auto
  DELETE FROM AutoPLSQL
  WHERE id_auto = id_auto;
END;`** :

El procedimiento almacenado **"proc_eliminar_auto"** se utiliza para eliminar un automóvil de la base de datos. Para hacerlo, debes proporcionar el ID del automóvil que deseas eliminar como parámetro de entrada. Sin embargo, se presenta un error ya que la sintaxis utilizada en el procedimiento parece estar orientada a SQL Server en lugar de Oracle PL/SQL.









