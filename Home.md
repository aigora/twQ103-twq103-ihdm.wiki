
#                         **BIBLIOTECA ONLINE**

Hoy en día se puede observar como todo está siendo digitalizado y automatizado para prescindir de la ayuda humana en muchos ámbitos de la vida cotidiana. En este caso hemos automatizado el uso de una biblioteca. Hemos creado este programa para que al usarlo sea muy intuitivo y así hacerlo accesible a todos los públicos. 
## MODO DE USO

* Cuando se inicia el programa lo primero que nos encontramos es el menú principal.Para poder acceder a nuestros servicios es necesario un registro o un inicio de sesión previo.
 A continuación un imagen representativa:

![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/images/MENU1.jpg)


* Después de haber iniciado sesión nos encontramos un segundo menú en el que tenemos dos opciones:

![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/images/MENU2.jpg)


     1. **Libros**: En este apartado podemos acceder a listados de libros disponibles para el préstamo. Estos libros están organizados por género literario. Cuando se selecciona un género literario se imprime por pantalla un listado de libros a seleccionar por el usuario. 

![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/images/MENU3.jpg)


     2. **Información general**: En este otro tenemos acceso a información útil para el usuario como la localización y cómo llegar a nuestra biblioteca física.

Se puede ver como funciona el programa mediante el siguiente diagrama de flujo:

![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/Diagrama_de_Flujo.png)

Se puede observar que hemos usado ficheros para la parte de inicio de sesión y de registro. También hemos recurrido a los ficheros para poder leerlos de manera sencilla cuando queremos imprimir por pantalla algún listado de libros. En el caso de estos últimos ficheros hemos usado una estructura para no tener que estar repitiendo el código para cada género literario. A continuación una parte del código:

```
int libros(char nombre[], struct Libro tipoLibro[]);
```
```
	while(fscanf(fichero2, "%s\t%s", tipoLibro[i].nombreLibro, tipoLibro[i].nombreAutor)!=EOF){//->
		printf("\t%d\t%s\t%s\n", i, tipoLibro[i].nombreLibro, tipoLibro[i].nombreAutor);
		i++;
	}
```
### Objetivos

* En los apartados de inicio de sesión y registro hemos puesto un mínimo y un máximo de caracteres.    
* En el caso de introducir un usuario previamente registrado se solicitará introducir otro nuevo.

![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/images/Error.jpg)


* Los usuarios registrados se van guardando en un fichero para a posteriori poder leerlo y comprobar si la información introducida es correcta. A continuación una demostración:


![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/images/USER1.jpg)

![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/images/USER2.jpg)

* Cuando se selecciona un libro se genera un ticket con el título del libro y otras especificaciones:

![](https://github.com/aigora/twQ103-twq103-ihdm/blob/master/images/TICKET.jpg)

* En el caso de no querer hacer uso de ninguno de nuestros servicios o de haber finalizado se puede salir fácilmente del programa regresando al menú principal.

 



