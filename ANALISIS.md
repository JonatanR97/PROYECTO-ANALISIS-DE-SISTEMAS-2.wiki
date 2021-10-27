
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
1. 	Especificaciones de los diagramas.
### Fase 3
1. 	Presentación de los nuevos avances del software.
1. 	Desarrollo de la base de datos.
1. 	Verificación del sistema en el caso de que se presente fallas y modificaciones.

## Evolución del plan del software
El plan del desarrollo del sistema se revisará semanalmente testeando y verificando la integridad de la base de datos y ver si el software necesita cambios y modificaciones.
Se verifica la integridad del proyecto para poder refinar detalles del ya mencionado programa.

# ARQUITECTURA EN CAPAS (2, 3 Y N)
Los principales beneficios del estilo de arquitectura basado en capas son:
1. •	Abstracción. Las capas permiten cambios que se realicen en un nivel abstracto. Usted puede incrementar o disminuir el nivel de abstracción usado en cada capa de la “pila” jerárquica.
1. •	Aislamiento. El estilo de arquitectura de capas permite asilar los cambios en tecnologías a ciertas capas para reducir el impacto en el sistema total.
1. •	Rendimiento. Distribuir las capas entre múltiples sistemas (físicos) puede incrementar la escalabilidad, la tolerancia a fallos y el rendimiento.
1. •	Mejoras en Pruebas. La capacidad de realizar pruebas se beneficia de tener unas interfaces bien definidas para cada capa, así como de la habilidad para cambiar a diferentes implementaciones de las interfaces de cada capa.
1. •	Independencia. El estilo de arquitectura basado en capas el requerimiento de considerar el hardware y los problemas de instalación, así como las dependencias de interfaces externas.

## Información:
1. 	De las ventas se requiere poder ver las ventas realizadas y ejecutar una nueva venta
1. 	En un apartado de productos se solicita registrador un nuevo producto y poder ver los registros de los productos (también en este apartado se pueda eliminar, actualizar y editar)
1. 	Se requiere registrar nuevos clientes, también poder ver los clientes que ya fueron registrados (en este apartado se debe poder editar y eliminar los clientes)
1. 	Se solicita poder registrar proveedores, también que se pueda observar los proveedores que se encuentran en el sistema (se debe de poder editar y eliminar)
1. 	Se debe de poder registrar usuarios, y de ello se debe poder ver los usuarios que se registraron (De ellos se debe de poder editar y eliminar usuarios)

## Logística de presentación
Aquí se muestro la presentación logística del software a desarrollar, es decir todas las formas, del sistema o menús de dialogo, con los cuales interactúa el usuario. 
Los servicios de presentación proporcionan la interfaz necesaria para presentar información y reunir datos. 
Los servicios de presentación son identificados con la interfaz de usuario, residen en un programa ejecutable localizado en la estación de trabajo del usuario. Aun así, existen oportunidades para identificar servicios que residen en componentes separados.

## Diseño UI
El Diseño que se aplicará en el sistema será UI ya que las interfaces de la aplicación web, se estará ocupando css, y Bootstrap, para darle mejor vista a la aplicación y que el diseño de interfaz sea más dinámico y creativo para el usuario, y que se vea profesional.

![](https://www.seoptimer.com/es/blog/wp-content/uploads/2020/06/uiux.png)