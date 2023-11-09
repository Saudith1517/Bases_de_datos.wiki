# Cuaderno PL/SQL

## **EJERCICIOS PRIMER CICLO (1-30):**

### 1. **Consultas Básicas:**

- Mostrar todos los clientes en la tabla "Cliente".
>  SELECT * FROM ClientePLSQL;

Muestra todos los clientes de la tabla "ClientePLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/864a8798-0ed5-40e9-80a9-a0923c1c6db7)

***

- Mostrar todos los autos en la tabla "Auto".
>  SELECT * FROM AutoPLSQL;

Muestra todos los autos de la tabla "AutoPLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/33aa321b-1268-4164-a1ec-1ffa158bb579)

***

- Mostrar todos los alquileres en la tabla "Alquiler".
>  SELECT * FROM AlquilerPLSQL;

Muestra todos los alquileres de la tabla "AlquilerPLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/3a7351e7-3f70-4ba7-8482-07720b4a5b52)

***

- Mostrar todas las sucursales en la tabla "Sucursal".
>  SELECT * FROM SucursalPLSQL;

Muestra todas las sucursales de la tabla "SucursalPLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/be5ea25a-8e26-447a-8d96-fbab446c42b2)

***

- Mostrar todas las reservas en la tabla "Reserva".
>  SELECT * FROM ReservaPLSQL;

Muestra todas la resevar de la tabla "ReservaPLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/36b8ca48-b0f5-442c-a32f-ed06bd5f6963)

### 2. **Filtros y Ordenamiento:**

- Mostrar los clientes que se llaman "Juan".
> SELECT * FROM ClientePLSQL WHERE NOMBRE LIKE 'Juan%'; 

Muestra todos los clientes que se llaman "Juan" en la tabla "ClientePLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/1615e3fa-d522-40bb-8b80-e22f7abbaa61)

***

- Mostrar los autos de marca "Toyota".
>  SELECT * FROM AutoPLSQL WHERE MARCA = 'Toyota%';

Muestra todos los autos que son de marca "Toyota" en la tabla "AutoPLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/71cc1927-20f0-4aaf-b1af-744545fefa5c)

***

- Mostrar los alquileres que ocurrieron después de una fecha específica.
>  SELECT * FROM AlquilerPLSQL WHERE fecha_inicio > TO_DATE('2023-05-15', 'YYYY-MM-DD');

Muestra los alquileres que ocurrieron depués de la fecha "2023-05-15" en este caso.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/9b7c0bae-7a07-4f15-960a-099b30d314cd)

***

- Mostrar las sucursales ubicadas en "Madrid".
> SELECT * FROM SucursalPLSQL WHERE CIUDAD = 'Madrid';

Muestra todas las sucursales de la tabla "SucursalPLSQL" que estan en "Madrid".
 
![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/0462667c-9913-40d4-8ce4-8ec8e68c3aec)

***

- Mostrar las reservas realizadas por un cliente específico.
> SELECT sa.* FROM ClientePLSQL s INNER JOIN ReservaPLSQL sa ON s.id_cliente = sa.id_cliente WHERE s.id_cliente = '631';

Muestra todas las resevas realizadas por el cliente que tiene id = "631" en este caso.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/1c6fd302-423b-4f85-939d-46c2f453b441)

### 3. **Join y Relaciones:**

- Mostrar los alquileres con los nombres de los clientes y las marcas de los autos.
>  SELECT c.nombre, a.marca FROM ClientePLSQL c INNER JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente INNER JOIN AutoPLSQL a ON al.id_auto = a.id_auto;

Muestra todos los alquileres con los respectivos nombres de los cliente y las marcas de los autos.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/708d3798-67f4-4a54-8da4-5bf8e52d6990)

***

- Mostrar los clientes que han realizado reservas en una sucursal específica.
> SELECT c.nombre, c.id_cliente FROM ClientePLSQL c INNER JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente WHERE r.id_sucursal = '588';

Muestra todos los clientes que han realizado reservas en la sucursal con id = "588" en este caso.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/cb658a69-8b77-408a-a8d2-fc26f8bed378)

***

- Mostrar los autos que han sido alquilados junto con los nombres de los clientes.
> SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c INNER JOIN AlquilerPLSQL al ON c.id_cliente = al.id_cliente INNER JOIN AutoPLSQL a ON al.id_auto = a.id_auto;

Muestra todos los autos que han sido alquilados con su respecivo cliente.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/46a2f1a5-97b3-4d7c-af9d-227509a1e3fe)

***

- Mostrar los detalles de las reservas con los nombres de los clientes y las ciudades de las sucursales.
> SELECT c.nombre, s.ciudad, r.* FROM ClientePLSQL c INNER JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente INNER JOIN SucursalPLSQL s ON r.id_sucursal = s.id_sucursal;

Muestra todas las reservas con los respectivos nombres del cliente y la ciudad de la sucursal.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/fb49e4dd-d963-417b-acff-2753dcf7f005)

***

- Mostrar los clientes que no han realizado ninguna reserva.
> SELECT c.* FROM ClientePLSQL c LEFT JOIN ReservaPLSQL r ON c.id_cliente = r.id_cliente WHERE r.id_reserva IS NULL OR r.id_reserva = '';

Muestra los clientes que no han hecho ninguna reserva.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/a8281dd6-db65-455b-a2eb-57ad6a5c7caa)

### 4. **Agregación y Agrupamiento:**

- Contar cuántos autos hay de cada marca en la tabla "Auto".
> SELECT marca, COUNT( * ) AS cantidad FROM AutoPLSQL GROUP BY marca; 

Muestra las marcas de la tabla "AutoPLSQL" con su respectiva cantidad de autos.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/a2839b46-f2ea-4aad-9277-af3dea5dc95a)

***

- Calcular la duración promedio de los alquileres.
> SELECT ROUND(AVG(fecha_fin-fecha_inicio),2) AS tiempo_promedio FROM AlquilerPLSQL; 

Muestra el promedio de duración de los alquileres.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/0ff9af17-5e4b-4f76-bf94-db41a9c0e2e1)

***

- Mostrar el número total de reservas realizadas en cada sucursal.
> SELECT r.id_sucursal, COUNT( * ) AS total_reservas FROM ReservaPLSQL r GROUP BY r.id_sucursal;

Muestra las sucursales con su respectivo número total de reservas.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/4a8daf3e-0e8f-4f69-8f21-64124ba2bb64)

***

- Encontrar el cliente que ha realizado la mayor cantidad de alquileres.
> SELECT c.id_cliente, nombre, COUNT(al.id_alquiler) AS cantidad_alquileres FROM ClientePLSQL c INNER JOIN AlquilerPLSQL al ON al.id_cliente = c.id_cliente GROUP BY c.id_cliente, nombre HAVING COUNT(al.id_alquiler) = ( SELECT MAX(cantidad_alquileres) FROM ( SELECT COUNT(id_alquiler) AS cantidad_alquileres FROM ClientePLSQL INNER JOIN AlquilerPLSQL ON AlquilerPLSQL.id_cliente = ClientePLSQL.id_cliente GROUP BY ClientePLSQL.id_cliente ) subquery );

Muestra el cliente que tiene la mayor cantidad de alquileres.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/458c5810-73cb-49c1-a6f2-c238ad42d60a)

***

- Calcular el promedio de años de los autos en la tabla "Auto".
> SELECT ROUND(AVG(ano)) AS promedio_anos FROM AutoPLSQL;

Muestra el promedio de años de los autos de la tabla "AutoPLSQL".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/ac0108c8-437d-4510-93b6-040e3a073cda)

### 5. **Subconsultas:**

- Mostrar los clientes que han realizado al menos una reserva.
> SELECT c.id_cliente, c.nombre FROM ClientePLSQL c WHERE EXISTS ( SELECT 1 FROM ReservaPLSQL r WHERE c.id_cliente = r.id_cliente );

Muestra todos los clientes que han hecho al menos una reserva.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/9ce6a40d-ef75-4729-a03e-f95916cc67cf)

***

- Mostrar los autos que no han sido alquilados aún.
> SELECT a.id_auto, a.marca, a.modelo FROM AutoPLSQL a LEFT JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_auto IS NULL;

Muestra todos los autos que no han sido alquilados.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/3d4ed5d7-38a5-465d-a7ea-813979d5edad)

***

- Encontrar los clientes que han alquilado el mismo auto más de una vez.
> SELECT c.id_cliente, nombre, direccion, telefono, al.id_auto FROM clienteplsql c INNER JOIN alquilerplsql al ON c.id_cliente = al.id_cliente INNER JOIN autoplsql au ON au.id_auto = al.id_auto WHERE al.id_auto = 2;

Muestra todos los clientes que han alquilado el mismo auto más de una vez.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/3695aa28-bf1e-4ecd-bc91-d6ec68a1cfc7)

***

- Mostrar los clientes que han realizado alquileres en la misma ciudad en la que viven.
> .

***

- Encontrar los autos que han sido alquilados en la misma sucursal donde se realizó una reserva.
> SELECT DISTINCT au.id_auto, au.marca, au.ano, su.id_sucursal FROM AutoPLSQL au INNER JOIN AlquilerPLSQL al ON au.id_auto = al.id_auto INNER JOIN ReservaPLSQL r ON al.id_reserva = r.id_reserva AND al.id_cliente = r.id_cliente INNER JOIN SucursalPLSQL su ON r.id_sucursal = su.id_sucursal WHERE su.id_sucursal = 59;

Muestra todos los autos que fueron alquilados en la misma sucursal de la reserva.

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/58c00cac-2cc6-458b-9c15-72c8e4c7e86e)

### 6. **Actualizaciones y Eliminaciones:**

- Actualizar la dirección de un cliente específico.
> UPDATE ClientePLSQL SET direccion = 'Calle 22 sur #315-17' WHERE id_cliente = '643';

Al cliente con id = "643" le actualiza la dirreción a "Calle 22 sur #315-17".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/91086856-e920-4971-9029-9413dfa3eb49)

***

- Eliminar un auto de la tabla "Auto".
> DELETE FROM AutoPLSQL WHERE id_auto = '17';

De la tabla "AutoPLSQL" elimina el auto con el id = "17".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/6e941aa7-ac43-466f-a8d0-3bf1de0ef5d6)

***

- Marcar una reserva como completada actualizando la fecha de fin.
> UPDATE ReservaPLSQL SET fecha_reserva = SYSDATE WHERE id_reserva = 775;

Actualiza la fecha de fin de la reserva con id = "775".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/fc73fbbd-a8ae-4660-80f7-2917a091e49d)

***

- Eliminar todas las reservas realizadas por un cliente específico.
> DELETE FROM ReservaPLSQL WHERE id_cliente = '15';

Elimina todas las reservas  realizadas por el cliente con id = "15".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/5493c687-0892-4ef5-bd0c-8085dadc724d)

***

- Actualizar el año de un auto en la tabla "Auto".
> UPDATE AutoPLSQL SET ano = '2023' WHERE id_auto = '715';

De la tabla "AutoPLSQL" al auto con id = "715" le actualiza el año a "2023".

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/722106fa-ef91-4cae-a94f-c58750f294bc)

## **EJERCICIOS SEGUNDO CICLO (31-80):**

- SELECT * FROM ClientePLSQL; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/47fcc34f-99ca-496d-869a-5e8645cf719a)

Muestra toda la tabla "ClientePLSQL".

***

- SELECT * FROM AutoPLSQL; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/c9b0961c-b3fb-4ad1-b824-3a96a5ff9222)

Muestra toda la tabla "AutoPLSQL".

***

- SELECT * FROM AlquilerPLSQL; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/321e2f59-0755-4817-9448-e78aeeb3a888)

Muestra toda la tala "AlquilerPLSQL".

***

- SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/8ba46e8f-c3d0-40ab-b314-17efdaea5e32)

Muestra error ya que la tabla "AlquilerPLSQL" no tiene las columnas "marca" y "modelo".

***

- SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/64a00aee-5533-4464-a5ed-461f08863c48)

Muestra la marca, modelo y año de todos los autos que han sido alquilados al menos una vez.

***

- SELECT * FROM AlquilerPLSQL WHERE id_cliente = 1; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/3e78c28c-4968-46ce-829c-21d88a0cac47)

Muestra todo lo relacionado con los alquileres hechos por el cliente con id = "1".

***

- SELECT * FROM AlquilerPLSQL WHERE id_auto = 1; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/82f59a96-36d8-460a-9e13-5eb0993b5347)

Muestra todo lo relacionado con los alquileres del auto con id = "1".

***

- SELECT * FROM AlquilerPLSQL WHERE id_sucursal = 1; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/3c761545-c040-4751-b968-ad0cd0f6db68)

Muestra error ya que la tabla "AlquilerPLSQL" no tiene la columna "id_sucursal".

***

- SELECT * FROM AlquilerPLSQL WHERE fecha_inicio = '2023-09-27'; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/f7bedf2f-2e83-4fed-9679-2904f7efb16c)

Muestra error ya que el formato de fecha en la tabla "AlquilerPLSQL" no es el mismo que el de la consulta.

***

- SELECT COUNT( * ) FROM AlquilerPLSQL;

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/2d4b74d2-a3ca-45ed-b1cb-bcf8e143faa1)

Muestra el total de alquileres de la tabla "AlquilerPLSQL".

***

- SELECT c.nombre FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central';

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/2ecb8566-a421-4f10-a8db-c608b228f3f9)

Muestra error ya que la tabla "AlquilerPLSQL" no tiene la columna "id_sucursal".

***

- SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27';

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/a158355b-66c3-437a-a67e-c31bf7fce28c)

Muestra la marca y el modelo de los autos que fueron alquilados por el cliente con id = "1" y la fecha de inicio = "2023-09-27".

***

- SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7;

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/68ce239d-44a8-411a-b57d-fe4f2b9a9e45)

Muestra todo lo relacionado con los alquileres, cuya duración fue mayor a 7.

***

- SELECT c.nombre, COUNT(*) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1;

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/78e01fda-4793-4cbd-a48e-7f91fbf90fdb)

Muestra error ya que en SQL Oracle, LIMIT no existe.

***

- SELECT a.marca, a.modelo, COUNT(*) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1;

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/4ffef74c-607a-476e-87b9-9341142c8e76)

Muestra error ya que en SQL Oracle, LIMIT no existe.

***

- SELECT s.nombre, COUNT(*) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1;

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/94c4a989-b7e7-48ef-8b1c-554e3f876a0b)

Muestra error ya que en SQL Oracle, LIMIT no existe y la tabla "AlquilerPLSQL" no tiene la columna "id_sucursal".

***

- SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/388234c6-bf72-43dd-8459-402ed7af9833)

Muestra error ya que en SQL Oracle, LIMIT no existe.

***

- SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT(*) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1;


- SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1;


- SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1;


- SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%'; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/d1a699b9-bc92-4438-8b5c-31a8bb80193e)

- SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000; 
- SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; 
- SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente WHERE c.direccion LIKE '%Bogotá%'; 
- SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_reserva = 1; 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/3b9e48aa-12ec-451e-9cb6-adc837820ca4)

- SELECT * FROM AlquilerPLSQL WHERE id_cliente IN (1, 2, 3); 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/0334da22-0049-44af-bb37-9ccc5fc93825)

- SELECT * FROM AlquilerPLSQL WHERE id_auto IN (1, 2, 3); 

![image](https://github.com/Saudith1517/Bases_de_datos/assets/98557865/001d56ae-3645-493e-a4d0-b127939011e4)

- SELECT * FROM AlquilerPLSQL WHERE id_sucursal IN (1, 2, 3); 
- SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_cliente IN (1, 2, 3); 
- SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_auto IN (1, 2, 3); 
- SELECT * FROM AlquilerPLSQL WHERE fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30' AND id_sucursal IN (1, 2, 3);
- SELECT c.nombre, COUNT( * ) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC LIMIT 1; 
- SELECT a.marca, a.modelo, COUNT( * ) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC LIMIT 1; 
- SELECT s.nombre, COUNT( * ) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC LIMIT 1; 
- SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT( * ) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; 
- SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT( * ) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC LIMIT 1; 
- SELECT * FROM AlquilerPLSQL ORDER BY precio DESC LIMIT 1; 
- SELECT * FROM AlquilerPLSQL ORDER BY precio ASC LIMIT 1; 
- SELECT * FROM ClientePLSQL WHERE nombre LIKE '%Juan%' AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30'; 
- SELECT a.marca, a.modelo, a.ano FROM AutoPLSQL a WHERE precio < 10000 AND fecha_inicio BETWEEN '2023-09-01' AND '2023-09-30';

## **EJERCICIOS TERCER CICLO (81-90):**

- CREATE VIEW vista_clientes_alquilados_sucursal AS SELECT c.nombre, a.marca, a.modelo FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente JOIN SucursalPLSQL s ON a.id_sucursal = s.id_sucursal WHERE s.nombre = 'Sucursal Central'; 
- CREATE VIEW vista_autos_alquilados_cliente_fecha AS SELECT a.marca, a.modelo FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto WHERE al.id_cliente = 1 AND al.fecha_inicio = '2023-09-27'; 
- CREATE VIEW vista_alquileres_mas_7dias AS SELECT * FROM AlquilerPLSQL WHERE fecha_fin - fecha_inicio > 7; CREATE VIEW vista_clientes_mas_alquileres AS SELECT c.nombre, COUNT( * ) AS numero_alquileres FROM ClientePLSQL c JOIN AlquilerPLSQL a ON c.id_cliente = a.id_cliente GROUP BY c.nombre ORDER BY numero_alquileres DESC; 
- CREATE VIEW vista_autos_mas_alquileres AS SELECT a.marca, a.modelo, COUNT( * ) AS numero_alquileres FROM AutoPLSQL a JOIN AlquilerPLSQL al ON a.id_auto = al.id_auto GROUP BY a.marca, a.modelo ORDER BY numero_alquileres DESC; CREATE VIEW vista_sucursales_mas_alquileres AS SELECT s.nombre, COUNT( * ) AS numero_alquileres FROM SucursalPLSQL s JOIN AlquilerPLSQL al ON s.id_sucursal = al.id_sucursal GROUP BY s.nombre ORDER BY numero_alquileres DESC; 
- CREATE VIEW vista_meses_mas_alquileres AS SELECT EXTRACT(MONTH FROM fecha_inicio) AS mes, COUNT( * ) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(MONTH FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
- CREATE VIEW vista_dias_semana_mas_alquileres AS SELECT EXTRACT(DAYOFWEEK FROM fecha_inicio) AS dia_semana, COUNT( * ) AS numero_alquileres FROM AlquilerPLSQL GROUP BY EXTRACT(DAYOFWEEK FROM fecha_inicio) ORDER BY numero_alquileres DESC; 
- CREATE VIEW vista_alquileres_mas_caros AS SELECT * FROM AlquilerPLSQL ORDER BY precio DESC; 
- CREATE VIEW vista_alquileres_mas_baratos AS SELECT * FROM AlquilerPLSQL ORDER BY precio ASC;

## **EJERCICIOS CUARTO CICLO (91-100):**

- CREATE TRIGGER trg_insert_auto
BEFORE INSERT ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles + 1
  WHERE id_auto = NEW.id_auto;
END;

- CREATE TRIGGER trg_delete_auto
BEFORE DELETE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  UPDATE AutoPLSQL
    SET numero_disponibles = numero_disponibles - 1
  WHERE id_auto = OLD.id_auto;
END;

- CREATE TRIGGER trg_update_auto
BEFORE UPDATE ON AutoPLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de autos disponibles
  IF NEW.numero_disponibles != OLD.numero_disponibles THEN
    UPDATE AutoPLSQL
      SET numero_disponibles = NEW.numero_disponibles
      WHERE id_auto = NEW.id_auto;
  END IF;
END;

- CREATE TRIGGER trg_insert_cliente
BEFORE INSERT ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes + 1;
END;

- CREATE TRIGGER trg_delete_cliente
BEFORE DELETE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  UPDATE ClientePLSQL
    SET numero_clientes = numero_clientes - 1;
END;

- CREATE TRIGGER trg_update_cliente
BEFORE UPDATE ON ClientePLSQL
FOR EACH ROW
BEGIN
  -- Actualizar el número de clientes
  IF NEW.numero_alquileres != OLD.numero_alquileres THEN
    UPDATE ClientePLSQL
      SET numero_alquileres = NEW.numero_alquileres
      WHERE id_cliente = NEW.id_cliente;
  END IF;
END;


- CREATE PROCEDURE proc_calcular_precio_alquiler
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
END;

- CREATE PROCEDURE proc_listar_alquileres_cliente
(
  IN id_cliente INT
)
AS
BEGIN
  -- Listar los alquileres del cliente
  SELECT *
  FROM AlquilerPLSQL
  WHERE id_cliente = id_cliente;
END;

- CREATE PROCEDURE proc_listar_autos_sucursal
(
  IN id_sucursal INT
)
AS
BEGIN
  -- Listar los autos de la sucursal
  SELECT *
  FROM AutoPLSQL
  WHERE id_sucursal = id_sucursal;
END;

- CREATE PROCEDURE proc_agregar_auto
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
END;

- CREATE PROCEDURE proc_eliminar_auto
(
  IN id_auto INT
)
AS
BEGIN
  -- Eliminar un auto
  DELETE FROM AutoPLSQL
  WHERE id_auto = id_auto;
END;
