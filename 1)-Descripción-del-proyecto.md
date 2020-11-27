## 1) Introducción
Nuestro proyecto trata de una aplicación web que será diseñada para el ministerio de gobierno con el fin de poder crear un mecanismo o una herramienta para que las nuevas empresas puedan presentar sus planes de programas de salud mediante el llenado de formularios e informes y estas puedan ser enviadas a la base de datos para su posterior análisis. Las empresas buscarían la aprobación para poder reabrir sus sucursales, tiendas, y/o restaurantes. En el caso de ser reprobadas tendrán que volver a empezar el proceso desde cero. Al igual cada empresa podrá tener acceso a un informe con todo el detalle de los planes aprobados y los rechazados para así tener claro como realizar correctamente su propuesta.
## 2) Objetivo del Proyecto

Desarrollar e implementar una plataforma web para la presentación, evaluación y aprobación de programas de salud en el trabajo de diferentes empresas.

## 3) Requerimientos Generales
- Un registro con los siguiente fields: mail, nombre, dirección, numero, contraseña.
- Un login con los siguiente fields: mail, contraseña.
- Un home
- Una pestaña para el envío de propuestas con formularios integrados.
- Una pestaña para el historial individual que pueda filtrar entre las propuestas: enviadas, en espera y rechazadas.
- Una pestaña para el historial grupal en el que se pueda descargar un informe.
###        3.1 Back-end
- JavaScript
- Firebase
- Angular

###        3.2 Front-end
- CSS
- Bootstrap
- HTML

## 4) Usuarios

Este proyecto tendrá 2 tipos de usuarios:
* **Usuario de Empresa:** Contiene la información de la empresa que desea subir su proyecto a la plataforma para ser revisado.
* **Usuario Evaluador:** Usuario que se encarga de revisar los proyectos de las empresas y decidir si quedan aprobados o rechazados.
* **Usuario Administrador:** Se encarga de administrar la página en general.