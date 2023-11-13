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

* **``** :
