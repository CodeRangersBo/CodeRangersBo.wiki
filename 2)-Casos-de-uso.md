## Introducción
Los casos de uso son la descripción de las actividades que deberá realizar alguien o algo para llevar a cabo algún proceso dentro de un sistema. En el contexto de nuestra aplicación web, un diagrama de caso de uso representa a un sistema o subsistema como un conjunto de interacciones que se desarrollarán entre casos de uso y entre estos y sus actores en respuesta a un evento que inicia un actor principal. Los diagramas de casos de uso sirven para especificar la comunicación y el comportamiento de un sistema mediante su interacción con los usuarios y/u otros sistemas. O lo que es igual, un diagrama que muestra la relación entre los actores y los casos de uso en un sistema. Una relación es una conexión entre los elementos del modelo, por ejemplo la especialización y la generalización son relaciones. Los diagramas de casos de uso se utilizan para ilustrar los requisitos del sistema al mostrar cómo reacciona a eventos que se producen en su ámbito o en él mismo. 
## 2.1 Registro
- Para el registro se necesitará un encargado de alguna empresa para realizarlo y poder ingresar datos como ser: mail de la empresa, numero de teléfono, nombre, y dirección. Si el encargado realiza correctamente el registro, entonces todos los datos son almacenados correctamente en la base de datos. 
![](https://user-images.githubusercontent.com/48989232/99625400-91d8b180-2a06-11eb-983f-d8e8a4a09743.png)
## 2.2 Login
- Cada empresa registrada contará con un login y un contraseña para poder realizar el login, de haber ingresado los datos correctamente, se redireccionará a la página de lo contrario se mostrará un mensaje de error.
![](https://user-images.githubusercontent.com/48989232/99625281-46260800-2a06-11eb-9d1d-d06ef93dacf6.png)
## 2.3 Envío de propuestas
- El objetivo principal de nuestra aplicación web es el de aprobar los planes de seguridad en el trabajo de todas las empresas, por lo que las empresas podrán enviar sus propuestas mediante formularios, y planillas. Una vez llenados se los enviará para su posterior análisis. 
![](https://user-images.githubusercontent.com/48989232/99625657-16c3cb00-2a07-11eb-88b9-02640e56dfb4.png)
## 2.4 Ingreso al historial individual
- Cada empresa podrá ingresar a su historial de propuestas y las podrá filtrar entre: aprobadas, en espera, rechazadas. Podrá ingresar a los datos de dicha propuesta.
![](https://user-images.githubusercontent.com/48989232/99625460-b2a10700-2a06-11eb-93ba-3f112f3d3dae.png)
## 2.5 Aprobación
- Al tratarse de una aplicación web de propuestas de seguridad en el trabajo, se necesita tener un proceso de aprobación por lo que se delegara un auditor para realizarlo. Este ultimo, tendrá acceso a todas las propuestas mediante la base de datos, posteriormente compara todas las propuestas con todos los requisitos determinados, finalmente decidirá si aprobar o rechazar cada propuesta. 
![](https://user-images.githubusercontent.com/48989232/99625070-c5ffa280-2a05-11eb-85f1-6e093a115f37.png)
## 2.6 Ingreso al historial global
- Para tener información clara de como realizar las propuestas, se tiene que debe mostrar un informe de cuáles propuestas fueron rechazadas y cuáles aprobadas. Debe haber acceso a todas la propuestas mencionadas a través de un informe.
![](https://user-images.githubusercontent.com/48989232/99625005-a5374d00-2a05-11eb-91e4-6a027a951a97.png)
## 2.7 Caso de Uso General