Las clases, como ya sabemos, son modelos con los cuales se definen las variables y los métodos con los que se trabaja en las distintas partes o módulos del programa.
En el presente escrito se pretende mostrar las clases utilizadas para el desarrollo de este proyecto y de las cuales se crean instancias en cada uno de los módulos en donde se requiera.
***

#**Clase Conexion**#
En esta clase se definen 5 variables estáticas que son cadenas de texto, las cuales almacenan los datos de la URL para la conexión a la base de datos del sistema, una sexta variable adicional de tipo Connection es la encargada de operar las demás variables para lograr construir la URL que enlaza al sistema con la base de datos con el método estático getConnection. De igual forma está definido otro método estático llamado closeConnection para cerrar la conexión con la base de datos. En el siguiente enlace se muestra la clase [Conexion](https://ibb.co/album/qBt54D).
***

#**Clase Sentencias**#
La clase sentencias es de las más importantes, contiene una gran cantidad de constantes estáticas que son las consultas a la base de datos, los métodos definidos en esta clase son los que ejecutan dichas sentencias para operar con la base de datos, éstos también son estáticos.
Por seguridad no anexaremos captura del bloque de código en donde se definen las constantes, puesto que ahí se muestran las consultas a la base de datos, por lo tanto solo anexaremos capturas de algunos métodos definidos en esta clase, en el siguiente enlace se pueden ver algunas capturas de la clase [Sentencias](https://ibb.co/album/G4NRYN).
1. En el método autentication se verifica la identidad del usuario al iniciar sesión, retornando un valor verdadero si es que éste se autentica con los datos correctos y un valor falso en el caso contrario.
2. El método eliminar producto elimina un producto de la base de datos con base en su ID, retornando un valor verdadero si se llevó a cabo correctamente la eliminación y en caso contrario retorna un valor falso.
3. El método readProducto obtiene la información de los productos para ser mostrado en las páginas que lo requieran.
4. El método readBajoStock obtiene la información de los productos que tienen un stock bajo.
5. El método instertarProducto hace una inserción en la base de datos de un producto que se agregue desde la página donde el administrador agrega productos nuevos al inventario.
6. El método insertar compra se encarga de registrar la compra que los usuarios hacen, obteniendo la información del producto que se compró, así como la fecha y hora en la que ésta se llevó a cabo, adicionalmente añade un número de pedido.
***

#**Clase Usuario**# 
Esta es la clase que modela lo que sería un usuario del sistema, contiene las variables privadas que guardan el nombre de usuario, nombre, apellidos, dirección, teléfono, correo, contraseña y privilegio, ésta se utiliza para guardar a cualquier tipo de usuario en el sistema y tiene definidos sus respectivos métodos getters y setters, en el siguiente enlace puede acceder a las capturas de la clase [Usuario](https://ibb.co/album/LN2Nxc)
***

**Clase Producto**
Al igual que la clase usuario, esta clase define las variables privadas que almacenan la información de los productos que ofrece el sitio de compras. A continuación puede ver las capturas de pantalla de la clase [Producto](https://ibb.co/album/nqYp88)
