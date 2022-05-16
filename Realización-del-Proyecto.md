                                                        // FRONT END \\
												
1. CREAR PROYECTO 

	   -Terminal de Visual Studio Code (adentro de carpeta que se va a utilizar)
		* ng new cliente

2. Poner el boostrap

	        - Terminal de Visual Studio Code (adentro de carpeta que se va a utilizar)
			*npm install bootstrap@5.2.0-beta1

		- ver packaje.json
			* dependencias tiene el boostrap y si tiene arroba adelante son dependencias propias de angular
			* y dependencias de terceros
			
		- ver angular.json (opcional)
			* styles tenemos un array 
			* agregar "node_modules/bootstrap/dist/css/bootstrap.min.css"
			
3. Crear carpetas

		- components: 
		- services: utilizamos para tres cosas: 
			* Hacer peticiones http hacia un backend
			* Reutilizar codigo
			* Comunicacion de datos entre componentes
		- models: Contener el unico modelo del proyecto
		
		- crear componentes: ng g c components/crear-producto
		- crear servicios: ng g s services/producto
			*borrar el archivo de prueba spec.ts

		- variables producto.ts : _id?  guion bajo lo tiene el mondo db y  ? es parametro opcional
			*contructor para que se pueda inicializar las variables.

4. Rutas

		-app-routing.module.ts
			* Se crea las rutas de los componentes creados anteriormente.
		-  redirectTo, pathMatch : redirecciona la pagina si una ruta no existe.
			* full: comparamos toda la url

5. Listar productos

		-uiGradients
			* Fondos en style.css el global para todo
			* listar-producto.component.html : generar titulo, tabla, boton y estilos

6. FontAwesome y Google Fonts

		- https://cdnjs.com/libraries/font-awesome : copiar la url de la version mas reciente, pegar en index.html (global)
		- https://fonts.google.com/specimen/Montserrat: Tipo de letra (titulo) diferente utilizando Google Fonts: index.html y style.css (global)

7. Crear productos

		-Boton nuevo (listar-producto.component.html)
			* routerLink: /  (ruta absoluta)
		- crear-producto.component.html
			* Formulario

8. Formulario Reactivo de Angular

		- Reactive Forms:  en el modulo raiz (app.module.ts) importar ReactiveFormsModule 
		- crear-producto.component.ts :  FormBuilder (grupo de controles) , inyectamos en el constructor, se hizo el formulario y las validaciones.
		- enlazar con el formulario (property binding)
		- enlazar variables (formControlName)

9. Validaciones

		- *ngIf y touched : campo si está vacio y hacer foco en el campo.
		- boton disabled : cuando se llena todos los campos se habilita.

10. Routing y Toastr

		- crear-producto.component.ts (metodo agregar): crear constante PRODUCTO, para guardar en cada una de las variables lo que obtenemos del formulario
			* constructor añadir: private router
			* (metodo agregar) : añadir navigate (boton aceptar)
		- https://www.npmjs.com/package/ngx-toastr
			* Instalar libreria: parar el proyecto e ingresar en el terminal de Visual Studio Code(npm install ngx-toastr --save)
			* agregar estilo en angular.json: "node_modules/ngx-toastr/toastr.css"
			* agregar al modulo raiz app.module.ts y en imports: 
				* import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
				* import { ToastrModule } from 'ngx-toastr';
				


                                                                  // BackEnd \\
1. Crear e intalación de packetes

		- nueva carpeta (servidor), ingresar.
		- Terminal Visual Studio Code:
			*npm init
			* instalar dependencia de desarollo y packete nodemon (npm install -D nodemon)
			* instalar packetes, framework(express-servidor), mongoose (acceder facilmente a la base de datos) y dotenv (manejar archivos de entorno)
				*npm install express mongoose dotenv
		
2. Configuración nodemon

		- packaje.json: ingresar en scripts ("dev": "nodemon .")
			*crear un index.js con un consol.log y comprobar en el terminal con (npm run dev)

3. Configuración de servidor

		- index.js:
			*crear servidor, constante.
			*instancia app sea por el puerto 4000
			*ruta: peticion get a la url, rut fuction recibe una request y un response.

4. Configuración MongoDB Atlas y MongoDB Compass

		- https://www.mongodb.com/
			* Logearse con su correo preferencial.
			* Database Access (crear usuario)
			* Database (choose a connection method), seleccionar Connect using MongoDB Compass 
		- Descargar MongoDB Compass
			* https://www.mongodb.com/try/download/compass
			* extraer .zip y abrir .exe
			* copiar coneccion de string del MongoDB Atlas a MongoDB Compass, tener en cuenta la contraseña y borrar base de datos creada aleatoriamente
			* si sale error es por el clusters, solución: 
				* ingresar a network access: ingresar una ip 0.0.0.0/0, si es para producción debe ser mas seguro.
			* crear database 

5. Conección a la Base de Datos desde NodeJS

		- crear un .env (sugiere instalar una extension en Visual Studio Code) es : DotENV
		- copiar la cadena de conexion (base creada y usuario)
		- libreria dotenv (variables de entorno) y acceder con path al archivo .env
		- async (metodo asincrono, puede tardar un poco)
		- try, catch: dontENV (procces.env.(url de la ruta))
		- index.js : crear constante para requerir el archivo que se crea para la conexion a la base con el metodo.

6. Configuración de Rutas

		-  para que sea mejor mantenible y recargable el index.js
		- se crea un carpeta y el producto.js
			* se crea el post 
			* para ser el uso se le exporta
		- se necesita la herramienta POSTMAN
			* realizar prueba de POST

7. Controlador Producto

		- crear carpeta, archivo .js con un array function
		- añadir en constante producto.js

8. Enviar datos a la API

		- POSTMAN (body), realizar prueba ingresando datos (undefined)
		- se crea un json para habilitar que se pueda ingresar json a nuestra applicación

9. Definicion del modelo Mongoose

		- modelar y crear el esquema de la base de datos
		- los modelos normalmente se le coloca con letra mayúscula al principio
		- Schema recibe como parametro un objeto  
		- Validaciones de las variables creadas, se añade la fecha de creación

10. Crear producto en DB

		- productoController.js : exportar crearProducto recibe (resquest y response)
		- se agrega un try, catch que reciba el body
		- se realiza las pruebas en POSTMAN para verificar el POST de creación del producto

11. Obtener todos los productos

		- producto.js : crear get (ruta) 
		- productoController.js: exportar obtenerProductos es asincrono porque se hace peticiones a la DB
			* try, catch con .json hacia el cliente con los productos creados anteriormente.
		- se realiza las pruebas en POSTMAN para verificar el GET de obtener el producto

12. Actulizar producto

		- producto.js : crear put (ruta) 
		- peticion a la DB, findById me encuentra el id especificado
		- findOneAndUpdate: se necesita el id (el que se recibe de tal manera), las variables reemplazadas y new de nuevo

13. Obtener un producto

		- producto.js : crear get (ruta) 
		
14. Eliminar  producto

		- producto.js : crear delete (ruta) 
		- findOneAndDelete: metodo utilizado para eliminar y se necesita el parametro del id	
		- y el mensaje (msg) 
 
                                                          // INTEGRACION DE FRONT END Y BACK END \\

1. Obtener listado de los productos

		- importar: HttpClientModule en app.module.ts	
		- producto.service: hacer las peticiones http
				*crear metodo getProductos: Observable (se utiliza para ser peticiones asincronas) y añadir return
		- listar-productos.component.ts : metodo obtenerProductos, devuelve un observable y se debe suscribir
				*metodo del Init: cuando se inicializa el producto se debe llamar al metodo creado.
		
		- si existe error navegador en consola CORS, es porque el backend se encuentra en otro dominio solución:
			*terminal de Visual Studio Code (npm install cors), en el backend	index.js
				* agregar app cors y constante
				

1. Listar todos los productos

		- Crear array listProductos y se igual al data.
		- Crear en tr el ngFor con el array listProductos
		- Crear la interpolación de las variables
		- Crear en tr el ngIf con listProductos, para cuando no tenga productos se muestre mensaje no existe.

2. Eliminar productos

		- crear metodo eliminarProducto en producto.service.ts  tipo delete
		- listar-producto.component.ts : crear metodo (funciona en click) 
		
3. Guardar productos

		- crear metodo guardarProducto en producto.service.ts  tipo post
		-	crear-producto.component.ts	: se crea el guardarProducto con this

4. Editar producto

		- crear metodo obtenerProducto en producto.service.ts  tipo get
		- crear-producto.component.ts	: crear una variable titulo para que me cambie cuando sea editar o crear 
			* crear-producto.component.html : interpolación y uppercase (todo con mayúscula)
		- Para obtener el id, inyectar en el constructor aRouter (ActivatedRoute)
		- crear-producto.component.ts	: crear una variable id con ( | null )
			* se crea el this.id y el aRouter creado anteriormente
		- crear metodo esEditar y se ejecuta cuando se inicialize el componente Init
		
		- crear metodo editarProducto en producto.service.ts  tipo put

	


