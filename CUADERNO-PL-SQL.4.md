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

Este disparador, llamado **"TRG_INSERT_AUTO"** , se activa antes de realizar una inserción en la tabla "AutoPLSQL." El propósito principal de este disparador es actualizar el contador de autos disponibles en la tabla "AutoPLSQL" al realizar una inserción. Sin embargo, el disparador contiene un error relacionado con la actualización de la variable "numero_disponibles" ya que esta variable no se encuentra dentro de la tabla "AutoPLSQL".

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