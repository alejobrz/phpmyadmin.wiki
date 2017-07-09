Welcome to the phpmyadmin wiki!

<? Php
	// Ejemplo de conexión a base de datos MySQL con PHP.
	//
	// Ejemplo realizado por Oscar Abad Folgueira: http://www.oscarabadfolgueira.com y https://www.dinapyme.com
	
	// Datos de la base de datos
	$ Usuario  =  " root " ;
	$ Password  =  " " ;
	$ Servidor  =  " localhost " ;
	$ Basededatos  =  " alumnos " ;
	
	// creación de la conexión a la base de datos con mysql_connect ()
	$  Conexion =  mysqli_connect ( $ servidor , $ usuario , " " ) o  die ( " No se ha podido conectar al servidor de Base de datos " );
	
	// Selección de una base de datos
	$  Db =  mysqli_select_db ( $ conexion , $ basededatos ) o  die ( " Upps! Pues va a ser que no se ha podido conectar a la base de datos " );
	// establecer y realizar consulta. Guardamos en variable.
	$ Consulta  =  " SELECT  *  FROM alumnos " ;
	$ Resultado  =  mysqli_query ( $ conexion , $ consulta ) o  die ( " Algo ha en la consulta a la base de datos " );
	
	// Motrar el resultado del registro de la base de datos
	// Encabezado de la tabla
	Echo  " <table borde = '2'> " ;
	Echo  " <tr> " ;
	Echo  " <th> Nombre </ th> " ;
	Echo  " <th> Edad </ th> " ;
	Echo  " </ tr> " ;
	
	// Bucle while que recorre cada registro y muestra cada campo en la tabla.
	Mientras que ( $ columna  =  mysqli_fetch_array ( $ resultado ))
	{
		Echo  " <tr> " ;
		Echo  " <td> "  .  $ Columna [ ' nombre ' ] .  " </ Td> <td> "  .  $ Columna [ ' edad ' ] .  " </ Td> " ;
		Echo  " </ tr> " ;
	}
	
	Echo  " </ table> " ; // Fin de la tabla
	// cerrar conexión de base de datos
	Mysqli_close ( $ conexion );
? >
