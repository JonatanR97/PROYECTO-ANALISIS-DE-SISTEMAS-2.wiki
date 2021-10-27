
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
1. •	Abstracción. Las capas permiten cambios que se realicen en un nivel abstracto. Usted puede incrementar o disminuir el nivel de abstracción usado 
       en cada capa de la “pila” jerárquica.
1. •	Aislamiento. El estilo de arquitectura de capas permite asilar los cambios en tecnologías a ciertas capas para reducir el impacto en el sistema total.
1. •	Rendimiento. Distribuir las capas entre múltiples sistemas (físicos) puede incrementar la escalabilidad, la tolerancia a fallos y el rendimiento.
1. •	Mejoras en Pruebas. La capacidad de realizar pruebas se beneficia de tener unas interfaces bien definidas para cada capa, así como de la 
        habilidad para cambiar a diferentes implementaciones de las interfaces de cada capa.
1. •	Independencia. El estilo de arquitectura basado en capas el requerimiento de considerar el hardware y los problemas de instalación, así como las 
        dependencias de interfaces externas.

## Información:
1. 	De las ventas se requiere poder ver las ventas realizadas y ejecutar una nueva venta
1. 	En un apartado de productos se solicita registrador un nuevo producto y poder ver los registros de los productos (también en este apartado se 
        pueda eliminar, actualizar y editar)
1. 	Se requiere registrar nuevos clientes, también poder ver los clientes que ya fueron registrados (en este apartado se debe poder editar y eliminar 
        los clientes)
1. 	Se solicita poder registrar proveedores, también que se pueda observar los proveedores que se encuentran en el sistema (se debe de poder editar y 
        eliminar)
1. 	Se debe de poder registrar usuarios, y de ello se debe poder ver los usuarios que se registraron (De ellos se debe de poder editar y eliminar 
        usuarios)

## Logística de presentación
Aquí se muestro la presentación logística del software a desarrollar, es decir todas las formas, del sistema o menús de dialogo, con los cuales interactúa el usuario. 
Los servicios de presentación proporcionan la interfaz necesaria para presentar información y reunir datos. 
Los servicios de presentación son identificados con la interfaz de usuario, residen en un programa ejecutable localizado en la estación de trabajo del usuario. Aun así, existen oportunidades para identificar servicios que residen en componentes separados.

## Diseño UI
El Diseño que se aplicará en el sistema será UI ya que las interfaces de la aplicación web, se estará ocupando css, y Bootstrap, para darle mejor vista a la aplicación y que el diseño de interfaz sea más dinámico y creativo para el usuario, y que se vea profesional.

![](https://www.seoptimer.com/es/blog/wp-content/uploads/2020/06/uiux.png)

Muestras del Diseño implementado en el sistema.

*********************** FOTOS DEL DISEÑO DEL SISTEMA*******************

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
![](data:image/png;base64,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)

La capa de servicios de presentación es responsable de:
1. •	Obtener información de usuario.

1. •	Enviar la información del usuario a los servicios de negocios para su procesamiento 

1. •	Recibir los resultados del procesamiento de los servicios de negocios

1. •	Presentar estos resultados al usuario

**********************DIAGRAMAS DE FLUJO AQUI**************************

## Modelo Vista Controlador: 
Es un patrón de arquitectura de software que separa los datos de una aplicación, la interfaz de usuario y la lógica de control en tres componentes distintos:
1. •	Modelo: datos.
1. •	Vista: muestra la información del modelo al usuario.
1. •	Controlador: gestiona las entradas del usuario e implementa la lógica de la
1. •	aplicación.

![](https://i.ibb.co/5vt1TGc/Whats-App-Image-2021-10-26-at-8-49-59-PM.jpg)

![](https://i.ibb.co/5vt1TGc/Whats-App-Image-2021-10-26-at-8-49-59-PM.jpg)

![](https://i.ibb.co/ZfzvQzg/Whats-App-Image-2021-10-26-at-8-53-54-PM.jpg)


## Logística de Negocio
Presentación distribuida
Se distribuye la interfaz entre el cliente y la plataforma servidora.
La aplicación y los datos están ambos en el servidor. Similar a la arquitectura tradicional de un Host y Terminales. El PC se aprovecha solo para mejorar la interfaz gráfica del usuario.
### Ventajas
1. •	Revitaliza los sistemas antiguos.
1. •	Bajo costo de desarrollo.
1. •	No hay cambios en los sistemas existentes.

### Desventajas
1. 	El sistema sigue en el Host.
1. 	No se aprovecha la GUI y/o LAN.
1. 	La interfaz del usuario se mantiene en muchas plataformas. 

## Presentación remota
1. •	La interfaz para el usuario está completamente en el cliente.
1. •	La aplicación y los datos están en el servidor.

### Ventajas
1. •	La interfaz del usuario aprovecha bien la GUI y la LAN.
1. •	La aplicación aprovecha el Host.
1. •	Adecuado para algunos tipos de aplicaciones de apoyo a la toma de decisiones.

### Desventajas
1. •	Las aplicaciones pueden ser complejas de desarrollar.
1. •	Los programas de la aplicación siguen en el Host.
1. •	El alto volumen de tráfico en la red puede hacer difícil la operación de aplicaciones muy pesadas.

![](https://i.ibb.co/pbYzf3Q/Imagen1.png)

## Capa de negocios
Esta es la encargada de procesar y validar las reglas del negocio, actúa como un servidor para la capa de presentación y traslada las solicitudes de esta a la capa de datos actuando como cliente de esta. Así mismo también funciona de la misma manera de la forma inversa.

![](https://i.ibb.co/84NDNsr/Imagen2.png)

## Lógica distribuida
1. •	La interfaz está en el usuario.
1. •	La base de datos está en el servidor. 
1. •	La lógica de la aplicación está distribuida entre el usuario y el servidor.

### Ventajas
1. •	Arquitectura más simple que puede manejar todo tipo de aplicaciones.
1. •	Los programas del sistema pueden distribuirse al nodo más apropiado.
1. •	Pueden utilizarse con sistemas existentes.

### Desventajas
1. •	Es difícil de diseñar.
1. •	Difícil prueba y mantenimiento si los programas del cliente y el servidor están hechos en distintos lenguajes de programación.


![](https://i.ibb.co/QkwHg03/Imagen3.png)

## Capa de datos: Back end

Esta capa incluye bases de datos y programas que maneja la lectura y escritura sobre las mismas. En esta capa es donde se deben definir los métodos de acceso y políticas de seguridad utilizadas sobre los datos.

### El nivel de servicios de datos es responsable de:
1. •	Almacenar los datos 
1. •	Recuperar los datos
1. •	Mantener los datos
1. •	La integridad de los datos

### Administración de datos remota
1. •	En el cliente residen tanto la interfaz como los procesos de la aplicación.
1. •	Las bases de datos están en el servidor.
1. •	Es lo que comúnmente imaginamos como aplicación cliente servidor

### Ventajas
1. •	Configuración típica de la herramienta GUI 4GL.
1. •	Muy adecuada para las aplicaciones de apoyo a las decisiones del usuario final.
1. •	Fácil de desarrollar ya que los programas de aplicación no están distribuidos.
1. •	Se descargan los programas del Host. 

### Desventajas
1. 	No maneja aplicaciones pesadas eficientemente.
1. 	La totalidad de los datos viaja por la red, ya que no hay procesamiento que realice el Host.

## Base de datos distribuida
1. 	La interfaz, los procesos de la aplicación, y parte de los datos de la base de datos están en el cliente.
1. 	El resto de los datos están en el servidor.

### Ventajas
1. 	Configuración soportada por herramientas GUI 4GL.
1. 	Adecuada para las aplicaciones de apoyo al usuario final.
1. 	Apoya acceso a datos almacenados en ambientes heterogéneos.
1. 	Ubicación de los datos es transparente para la aplicación.


### Desventajas
1. 	No maneja aplicaciones grandes eficientemente.
1. 	El acceso a la base de datos distribuida es dependiente del proveedor del software administrador de bases de datos.

*********************MODELO ENTIDAD DE RELACION ****************************

## Diseño interfaz web

****************************DISEÑO DEL SISTEMA*********************************

Donde cada bloque representa específicamente:

****************************rEPRESENTACION DEL SISTEMA******************

# ESTRUCTURA DE MICROSERVICIOS
## Estructura del sistema 
Es un software donde se llevará el registro de las ventas emitiendo de esa manera las facturas correspondientes, 
A continuación, estructura de lo base de nuestro software:

![](https://i.ibb.co/7G3Fgtd/Imagen4.png)

## Estructura de sistema aplicándole arquitectura de microservicios:
Cuando hablamos de microservicios decimos que es una aproximación para el desarrollo de software que consiste en construir una aplicación como un conjunto de pequeños servicios, los cuales se ejecutan en su propio proceso y se comunican con mecanismos ligeros.
Es decir a la hora que de tener los servidores montados en un solo lugar se nos cae un servidor el sistema web queda paralizado, entonces ahí es donde entra la arquitectura de multiservicios aplicando y distribuyendo cada servidor y cada funcionalidad por aparte y siempre por medio de la base de datos aplicando cambios como registro, modificaciones, actualizaciones y eliminaciones, de esa manera si está distribuido cada cosa con su servidor por aparate se evita que a la hora de caer un servidor por ejemplo pagos, los demás servidores siguen trabajando normal, y los desarrolladores se enfocan solo donde está el problema, por eso en este análisis se toma en cuenta la importancia de los microservicios para nuestro software ya que de esa manera construimos una aplicación en conjuntos pequeños los cuales se ejecutan en sus propios procesos y se comunican con mecanismos ligeros por medio de todo los datos que se estarán almacenando en la base de datos.

A continuación, miramos la estructura del sistema ya aplicándole la arquitectura de microservicios:

![](https://i.ibb.co/km6PypD/Imagen5.png)

Aquí podemos observar que nuestra sistema cuenta con varios servidores y cada uno de los servidores manejando diferentes procesos y siempre almacenándolos en nuestra base de datos y de esa manera estar comunicados, por ejemplo el usuario a través del servidor del área de ventas el puede entrar al inventario de bodega para realizar una Venta,  de esa manera también se lleva el registro en la base de dato de todo los movimientos que se hace y se maneja registros de las facturas emitidas, control de inventario, control de clientes, inventario en bodega.

# Estrategias de pruebas de software


