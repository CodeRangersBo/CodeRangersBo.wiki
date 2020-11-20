## Introducción
Los casos de uso son la descripción de las actividades que deberá realizar alguien o algo para llevar a cabo algún proceso dentro de un sistema. En el contexto de nuestra aplicación web, un diagrama de caso de uso no ayudará a representar las interacciones que los usuarios desarrollarán dentro de la misma. Por lo que no servirá para especificar la comunicación y el comportamiento de nuestra aplicación mediante su interacción con los usuarios y los trabajadores mismos de nuestra empresa. Se graficarán gracias a relaciones que son conexiones entre los elementos mencionados anteriormente que conforman el sistema.
## 2.1 Registro
- Para el registro se necesitará un encargado de alguna empresa para realizarlo y poder ingresar datos como ser: mail de la empresa, numero de teléfono, nombre, y dirección. Si el encargado realiza correctamente el registro, entonces todos los datos son almacenados correctamente en la base de datos. 
![registro](https://user-images.githubusercontent.com/48989232/99756909-a7141580-2ac4-11eb-9667-3cc9080a12e1.png)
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
## 2.6 Ingreso al historial global (Solo auditor)
- Para tener información clara de como realizar las propuestas, se tiene que debe mostrar un informe de cuáles propuestas fueron rechazadas y cuáles aprobadas. Debe haber acceso a todas la propuestas mencionadas a través de un informe.
![aproaudi](https://user-images.githubusercontent.com/48989232/99756678-10dfef80-2ac4-11eb-8b3f-3fb88bec5e24.png)
## 2.7 Caso de Uso General