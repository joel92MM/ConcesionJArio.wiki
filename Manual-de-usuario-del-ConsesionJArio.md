
<img src="https://user-images.githubusercontent.com/73592097/118056597-256db800-b382-11eb-9b35-09df852ae999.png">
<br>

## Introducción
<p align="justify">Con éste manual se pretende explicar el funcionamiento de los distintos menús que tiene la aplicación, con sus respectivas opciones, de nuestro concesionario, de manera que todo tipo de usuario puedan llegar a comprender la aplicación.</p>

## Indíce
- <a href="#principal">Menú Principal.</a>
- <a href="#ventas">Menú Ventas.</a>
- <a href="#clientes">Menú Clientes.</a>
- <a href="#empleados">Menú Empleados.</a>
- <a href="#vehiculos">Menú Vehiculos.</a>


<br>

## <a name="principal">Menu Principal</a>

<p align="center">
<img src="https://user-images.githubusercontent.com/73592097/118892673-28742580-b8f9-11eb-8efd-408e5cefdf0b.png
"></p>
<br>

<p align="justify">Nos encontramos con el menú principal, que
contiene dos opciones, (acceso gerentes y acceso empleados) para gestionar el concesionario y la última opción para salir del 
programa. Para saber más de las opciones pulse en cada título. </p>

1. <ins>**Acceso Gerentes**</ins> nos lleva al <a href="#gerente">Menú de Gerentes</a>.
2. <ins>**Acceso Empleados**</ins> nos lleva al <a href="#empleados">Menú de Empleados</a>.
3. <ins>**Salir**</ins> termina la ejecución del programa.

<br>

## <a name="gerente">Menu Gerentes</a>

<p align="center">
   <img src="https://user-images.githubusercontent.com/73592097/118893948-3165f680-b8fb-11eb-8fd5-ae0cf77d29c2.png">
</p>
<br>

<p align="justify">En el menú de gerentes, podemos hacer todas las gestiones del concesionario, da acceso a todos los datos que hay en el concesionario, donde podremos gestionar toda la información, veamos las opciones a elegir:</p>

1. <ins>**Realizar ventas**</ins> nos lleva al  <a href="#ventas">Menú de ventas</a>.
2. <ins>**Gestionar clientes**</ins> nos lleva al <a href="#clientes">Menú de clientes</a>.
3. <ins>**Gestionar empleados**</ins> nos lleva al <a href="#empleados">Menú de empleados</a>.
4. <ins>**Gestionar vehiculos**</ins> nos lleva al <a href="#vehiculos">Menú de vehiculos</a>.
5. <ins>**Salir**</ins> termina la ejecución del programa.

<br>

## <a name="empleados">Menu Empleado</a>

<p align="center">
   <img src="https://user-images.githubusercontent.com/73592097/118894508-498a4580-b8fc-11eb-85a8-50c30a83a854.png">
</p>
<br>

<p align="justify">En el menú de empleados, podemos hacer las gestiones de realizar ventas y gestionar los vehiculos del concesionario, veamos las opciones a elegir:</p>

1. <ins>**Realizar ventas**</ins> nos lleva al  <a href="#ventas">Menú de ventas</a>.
2. <ins>**Gestionar vehiculos**</ins> nos lleva al <a href="#vehiculos">Menú de vehiculos</a>.
3. <ins>**Salir**</ins> termina la ejecución del programa.

<br>

## <a name="ventas">Menu Ventas</a>

<br>
<p align="center">
<img src="https://raw.githubusercontent.com/anfari/Proyecto-concesionario/main/Imagenes/MenuVentas.JPG
"></p>

<br>
El menú de ventas nos permitirá gestionar ventas de vehículos, este menú tiene cuatro opciones, vamos a ver a continuación para que sirve cada una de ellas:
<br>

1. <ins>**Vender vehículo:**</ins> Esta opción permite realizar la venta de un vehículo, introduciendo los datos del empleado, comprador y vehículo a vender.

    Los datos que se pedirán son:
    * Dni del empleado que realiza la venta (8 números y 1 letra: 11111111A).
    > En caso de insertar otro dato que no sea el DNI del empleado, daría error.
    * Dni del cliente que realiza la compra (8 números y 1 letra: 11111111A).
    > En caso de insertar otro dato que no sea el DNI del cliente, daría error.
    * Número de bastidor del vehículo (17 dígitos alfanuméricos).
    > En caso de insertar otro dato que no sea el número de bastidor, daría error.

2. <ins>**Vehículos vendidos**</ins> Esta opción permite consultar una lista de los vehículos vendidos en el concesionario ordenados por cantidad de ventas.

3. <ins>**Listado de vehículos:**</ins> Esta opción permite consultar una lista de todos los vehículos disponibles en el concesionario.

4. <ins>**Salir:**</ins> Esta opción permite volver al menú principal.

<br>

## <a name="clientes">Menú Clientes</a>
<br>

<p align="center">
<img src="https://raw.githubusercontent.com/anfari/Proyecto-concesionario/main/Imagenes/MenuClientes.JPG
"></p>

<br>
El menú de clientes nos permitirá gestionar a los clientes del concesionario, este menú tiene seis opciones, vamos a ver a continuación para que sirve cada una de ellas:
<br>

1. <ins>**Insertar nuevo cliente:**</ins> Esta opción permite insertar un cliente nuevo, introduciendo los datos que se piden, lo almacena en la base de datos.

    Los datos que se pedirán son:
    * Código de empleado (10 dígitos).
    * Dni (8 números y 1 letra: 11111111A).
    * Nombre (Solo letras).
    * Apellidos (Solo letras).
    * Fecha de nacimiento en formato día/mes/año (01/01/2000).
    * Teléfono (Solo dígitos)
    * País (País de residencia).
    * Provincia (Provincia de residencia).
    * Ciudad (Ciudad de residencia).
    * Calle (Calle en la que reside).
    * Número (Número de puerta).
    * Código Postal (Código postal de su vivienda).


2. <ins>**Modificar cliente:**</ins> Esta opción permite modificar un cliente existente, con nuevos datos que se piden, y lo actualiza en la base de datos.

    Los datos que se pedirán son los mismos que en insertar cliente.

3. <ins>**Eliminar cliente:**</ins> Esta opción permite eliminar un cliente de la base de datos introduciendo su DNI.

    Los datos que se pedirán son:
    * Dni (8 números y 1 letra: 11111111A).

4. <ins>**Listado de clientes:**</ins> Esta opción permite obtener un listado de todos los clientes del concesionario.

5. <ins>**Buscar cliente:**</ins> Esta opción permite consultar los datos de un cliente concreto introduciendo su DNI.

    Los datos que se pedirán son: 
    * DNI (8 números y 1 letra: 11111111A).

6. <ins>**Salir:**</ins> Esta opción permite volver al menú principal.

<br>

## <a name="empleados">Menú Empleados</a>

<br>

<p align="center">
<img src="https://raw.githubusercontent.com/anfari/Proyecto-concesionario/main/Imagenes/MenuEmpleados.JPG
"></p>

<br>
El menú de empleados nos permitirá gestionar a los empleados del concesionario, este menú tiene seis opciones, vamos a ver a continuación para que sirve cada una de ellas:
<br>

1. <ins>**Insertar empleado:**</ins> Esta opción permite insertar un empleado nuevo, introduciendo los datos que se piden, lo almacena en la base de datos.


    Los datos que se pedirán son:
    * Código de cliente (10 dígitos).
    * Dni (8 números y 1 letra: 11111111A).
    * Nombre (Solo letras).
    * Apellidos (Solo letras).
    * Fecha de nacimiento en formato día/mes/año (01/01/2000).
    * Teléfono (Solo dígitos)
    * País (País de residencia).
    * Provincia (Provincia de residencia).
    * Ciudad (Ciudad de residencia).
    * Calle (Calle en la que reside).
    * Número (Número de puerta).
    * Código Postal (Código postal de su vivienda).
    * Rango (Puesto al que estará asignado Ej: Gerente).
    * Contraseña (Contraseña que utilizará para identificarse).

2. <ins>**Modificar empleado:**</ins> Esta opción permite modificar un empleado ya existente, con nuevos datos que se piden, y lo actualiza en la base de datos.

    Los datos que se pedirán son los mismos que en insertar empleado.
    

3. <ins>**Eliminar empleado:**</ins> Esta opción permite eliminar un empleado de la base de datos introduciendo su DNI.

    Los datos que se pedirán son:
    * DNI (8 números y 1 letra: 11111111A).

4. <ins>**Listado de empleado:**</ins> Esta opción permite obtener un listado de todos los empleados del concesionario.

5. <ins>**Obtener datos empleado:**</ins> Esta opción permite consultar los datos de un empleado concreto introduciendo su DNI.

6. <ins>**Salir:**</ins> Esta opción permite volver al menú principal.


## <a name="vehiculos">Menu Vehiculos</a>

<br>
<p align="center">
<img src="https://raw.githubusercontent.com/anfari/Proyecto-concesionario/main/Imagenes/MenuVehiculos.JPG
"></p>

<br>
Llegamos a la primera opcion de el menú de gestión de vehiculos, este menú, tiene cinco opciones, vamos a ver a continuación para que sirve cada una de ellas:
<br>

1. <ins>**Insertar vehículo nuevo:**</ins> Esta opción permite insertar un vehículo nuevo, con los datos que se piden, y lo almacena en la base de datos.

    Los datos que se pedirán son:
    * Número de bastidor del vehículo (17 dígitos alfanuméricos).
    * Matrícula (Si se tiene).
    * Marca (Marca del vehículo).
    * Modelo (Modelo del vehículo).
    * Color (Código de color del vehículo).
    * Cilindrada (3 dígitos y dos letras "cc" Ej:1200cc).
    * Motor (Tipo de motor; Gasolina, Diesel, Eléctrico).
    * Potencia (Solo dígitos, cantidad de caballos del vehículo).
    * Extras (Extras que tiene el vehículo instalado si los tiene).
    * Precio (Precio del vehículo sin tasas).
    * Tipo (Tipo de vehículo; Coche, Moto, etc.).

2. <ins>**Modificar vehículo:**</ins> Esta opción permite modificar un vehículo ya existente, con nuevos datos que se piden, y lo actualiza en la base de datos.

    Los datos que se pedirán son los mismos que en insertar vehículo.

3. <ins>**Eliminar vehículo:**</ins> Esta opción permite eliminar un vehículo de la base de datos introduciendo sus datos.

    Los datos que se pedirán son:
    * Número de bastidor del vehículo (17 dígitos alfanuméricos).

4. <ins>**Listado de vehículos:**</ins> Esta opción permite obtener un listado de los vehículos del concesionario.
5. <ins>**Salir:**</ins> Esta opción permite volver al menú principal.
