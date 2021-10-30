
***

# Plan de Desarrollo de Software
## Introducción
El proyecto en general tiene como fin desarrollar un sistema de web.

Teniendo en cuenta que la realidad organizacional podría ser mejorada considerablemente, el objetivo es dar solución a aquellas tareas de mayor importancia y que soportan una gran cantidad de datos a ser controlados y de esta manera agilizar los procesos dentro de la institución. 

Es por ello por lo que se ha considerado un diseño modular y en base a una metodología iterativa-incremental para implementar las tareas de administración y difusión de información de los campeonatos de la institución, pensando en que a futuro este sistema pueda continuar creciendo hasta abarcar a todas las funciones de la asociación nacional de futbol de la liga nacional.

## Propósito
Crear un sistema que pueda controlar automáticamente las operaciones para una buena gestión de inventario y el excelente manejo de control, ya que será de gran ayuda para que los usuarios puedan gestionar digitalmente el entorno del sistema. 

## Alcance
El sistema debe incluir lo siguiente:
1. 	De las ventas se requiere poder ver las ventas realizadas y ejecutar una nueva venta
1. 	En un apartado de productos se solicita registrador un nuevo producto y poder ver los registros de los productos (también en este apartado se 
        pueda eliminar, actualizar y editar)
1. 	Se requiere registrar nuevos clientes, también poder ver los clientes que ya fueron registrados (en este apartado se debe poder editar y eliminar 
        los clientes)
1. 	Se solicita poder registrar proveedores, también que se pueda observar los proveedores que se encuentran en el sistema (se debe de poder editar y 
        eliminar)
1. 	Se debe de poder registrar usuarios, y de ello se debe poder ver los usuarios que se registraron (De ellos se debe de poder editar y eliminar 
        usuarios)

## Resumen
En estos tiempos la información se maneja de una forma rápida y confiable, por lo cual tener herramientas que ofrezcan estas dos cualidades se hacen más indispensables, es por esto que los sistemas web son cada día más necesarios para empresarios, comerciantes y para el público en general.
Como un aporte más presentamos una un sistema para gestión de inventario que le permita al público en general realizar sus pedidos desde su hogar o desde cualquier parte de la ciudad capital o cualquiera de los diferentes departamentos del país, teniendo como única exigencia que los usuarios se encuentren registrados en la base de datos para datos de las compras he información.

# VISTA GENERAL DEL PROYECTO
## Objetivo 
Desarrollar un sistema que satisfaga las necesidades al usuario y en el que podamos realizar un seguimiento de la correcta gestión de inventario con el fin de crear orden y facilitar la gestión de los usuarios que serán los encargados de ser beneficiados con dicho sistema.

## Suposiciones y restricciones
### Suposiciones:
1. 	Capacitar a los administradores para el manejo correcto del sistema y que su uso sea lo más descifrable para el buen manejo del sistema.
1. 	La información almacenada del sistema será totalmente resguardada por el sistema para poder esquivar el rapto de información y la huida de datos.
1. 	El sistema será proceso eficiente en la gestión para la liga nacional.

 
### Restricciones:
1. 	Solo los administradores pueden realizar cambios.
1. 	Solo los administradores pueden acceder a la información de la base de datos.
 
## ENTREGABLES DEL PROYECTO
### Fase 1
1. 	Calendarios de trabajo
1. 	Manual de usuario
1. 	Documento del software
1. 	Presupuesto al Usuario
### Fase 2
1. 	Recopilación de información.

### Fase 3
1. 	Presentación de los nuevos avances del software.
1. 	Desarrollo de la base de datos.
1. 	Verificación del sistema en el caso de que se presente fallas y modificaciones.

## Evolución del plan del software
El plan del desarrollo del sistema se revisará semanalmente testeando y verificando la integridad de la base de datos y ver si el software necesita cambios y modificaciones.
Se verifica la integridad del proyecto para poder refinar detalles del ya mencionado programa.


## Tecnologías
En esta sección se definen brevemente las tecnologías a utilizar durante el proceso de desarrollo del proyecto.
### PHP: 
Es la sigla que representa Hypertext Pre-Processor. Es un lenguaje gratuito y multiplataforma para programar script del lado del servidor, que se incrustan en el código
![](https://i1.wp.com/unaaldia.hispasec.com/wp-content/uploads/2019/09/Captura-de-pantalla-de-2019-09-07-04-06-35.png?fit=983%2C633&ssl=1)

### HTML: 
Es la sigla que representa HyperText Markup Language. Es un lenguaje de marcado que permite la elaboración de páginas webs.

![](https://www.agentur-kreativdenker.de/wp-content/uploads/2020/10/Was-ist-HTML-5.jpg)

### JavaScript: 
Es un lenguaje de programación interpretado, se utiliza principalmente en el cliente, implementado como parte de un navegador web permitiendo mejoras en la interfaz de usuario y páginas web dinámicas.
![](https://www.cursosgis.com/wp-content/uploads/1-52.jpg)

### CSS: 
Es la sigla que representa Cascading Style Sheet. Es un lenguaje de hojas de estilos creado para controlar el aspecto o presentación de los documentos electrónicos definidos con HTML y XHTML. CSS es la mejor forma de separar los contenidos, su presentación y es imprescindible para crear páginas web complejas.
![](https://wwwhatsnew.com/wp-content/uploads/2021/01/aprender-css.jpg)


## Herramientas
En esta sección se definen brevemente las herramientas a utilizar durante el proceso de desarrollo del proyecto.

### Visual Studio Code:
Es un editor de código fuente desarrollado por Microsoft para Windows, Linux y macOS. Incluye soporte para la depuración, control integrado de Git, resaltado de sintaxis, finalización inteligente de código, fragmentos y refactorización de código.
![](https://www.softzone.es/app/uploads-softzone.es/2021/04/Programacion-Visual-Studio.jpg)

### MySQL Workbench:
Es un software gratuito distribuido por Oracle Corporation.
Permite la gestión e implementación de un servidor local de base de datos MySQL que servirá para la fase de pruebas.
![](https://i.ytimg.com/vi/-GnKwwc4KSA/maxresdefault.jpg)

### MySQL: 
Es sistema de gestión de base de datos relacional gratuito que es distribuido y mantenido por Oracle.
![](https://espaciotecnologico.co/wp-content/uploads/2021/08/comandos-utiles-de-mysql-server.jpg)

### PhpMyAdmin:
Es una plataforma gratuita y multiplataforma para la gestión de base de datos MySQL. Será utilizado para la implementación de base de datos remota.
![](https://www.coriaweb.hosting/wp-content/uploads/2016/06/logo-og.png)

### Bootstrap:
Es una biblioteca multiplataforma o conjunto de herramientas de código abierto para diseño de sitios y aplicaciones web.
![](http://miracomohacerlo.com/wp-content/uploads/2021/02/bootstrap-illustration.jpg)

## DIGRAMAS (UML)
![](https://i.ibb.co/7gtDwTD/Imagen2.png)
![](https://i.ibb.co/FwpQ109/Imagen3.png)

### Actores primarios:
1. 	Administrador, Vendedor
1. 	Registrarse Venta
1. 	Registro Productos
1. 	Facturación
1. 	Resultados

![](https://i.ibb.co/5RXCRtF/Imagen4.png)
![](https://i.ibb.co/YZpBhZF/Imagen5.png)

![](https://i.ibb.co/Kb6TyQj/Whats-App-Image-2021-10-29-at-3-10-09-PM.jpg)
![](https://i.ibb.co/zQ4mwdk/Whats-App-Image-2021-10-29-at-3-11-23-PM.jpg)

![](https://i.ibb.co/xFjBvDg/Imagen6.png)
![](https://i.ibb.co/qFRtst3/Imagen7.png)
![](https://i.ibb.co/HDXcS2c/Imagen8.png)
![](https://i.ibb.co/f4cCBpJ/Imagen9.png)
![](https://i.ibb.co/MNB7LDp/Imagen10.png)



## Modelo Vista Controlador: 
Es un patrón de arquitectura de software que separa los datos de una aplicación, la interfaz de usuario y la lógica de control en tres componentes distintos:
1. •	Modelo: datos.
1. •	Vista: muestra la información del modelo al usuario.
1. •	Controlador: gestiona las entradas del usuario e implementa la lógica de la
1. •	aplicación.

![](https://i.ibb.co/5vt1TGc/Whats-App-Image-2021-10-26-at-8-49-59-PM.jpg)

![](https://i.ibb.co/fHv8DCj/Imagen6.png)

![](https://i.ibb.co/ZfzvQzg/Whats-App-Image-2021-10-26-at-8-53-54-PM.jpg)

### Sistemas de Información
Es el conjunto formal de procesos que, operando sobre una colección de datos estructurada de acuerdo con las necesidades de una empresa, recopila, elabora y distribuye la información necesaria para la operación de dicha empresa y para las actividades de dirección y control correspondientes, apoyando, al menos en parte, los procesos de toma de decisiones necesarios para desempeñar las funciones de negocio de la empresa de acuerdo con su estrategia.
![](https://i.ibb.co/4fYnc91/Imagen7.png)

### El nivel de servicios de datos es responsable de:
1. •	Almacenar los datos 
1. •	Recuperar los datos
1. •	Mantener los datos
1. •	La integridad de los datos

### Administración de datos remota
1. •	En el cliente residen tanto la interfaz como los procesos de la aplicación.
1. •	Las bases de datos están en el servidor.
1. •	Es lo que comúnmente imaginamos como aplicación cliente servidor

## PLANTILLAS
En esta sección se verifico y se miro opciones para ver cual plantilla se acoplaba mejor estéticamente a nuestro sistema y que era lo que seria llamativo para el usuario.

![](https://i.ibb.co/N7Dx4s7/Imagen12.png)
![](https://i.ibb.co/M9V7zYq/Imagen13.png)
![](https://i.ibb.co/rHPgbq5/Imagen14.jpg)
![](https://i.ibb.co/qkCb5ff/Imagen11.png)

La prueba de software es un elemento crítico para la garantía del correcto funcionamiento del software.
Objetivos:
1. •	Detectar defectos en el software.
1. •	Verificar la integración adecuada de los componentes.
1. •	Verificar que todos los requisitos se han implementado correctamente.
1. •	Identificar y asegurar que los defectos encontrados se han corregido antes de entregar el software al cliente.
1. •	Diseñar casos de prueba que sistemáticamente saquen a la luz diferentes clases de errores, haciéndolo con la menor cantidad de tiempo y esfuerzo.
