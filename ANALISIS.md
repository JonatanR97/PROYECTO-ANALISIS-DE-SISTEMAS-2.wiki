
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
![](https://i.ibb.co/kV7pxvr/2021-10-28-6.png)
![](https://i.ibb.co/PjSLJdX/2021-10-28-7.png)
![](https://i.ibb.co/Ksntbdm/2021-10-28-8.png)
![](https://i.ibb.co/cvpr5T7/2021-10-28-10.png)
![](https://i.ibb.co/VTZWmhV/2021-10-28-11.png)
![](https://i.ibb.co/PQczHKG/2021-10-28-15.png)
![](https://i.ibb.co/9WnHJ0b/2021-10-28-13.png)
![](https://i.ibb.co/RPdfM6M/2021-10-28-14.png)
![](https://i.ibb.co/CVgRbSv/2021-10-28-16.png)
![](https://i.ibb.co/c1nw1Sk/2021-10-28-17.png)
![](https://i.ibb.co/w7Hpbmc/2021-10-28-18.png)
![](https://i.ibb.co/Dbw5688/2021-10-28-19.png)
![](https://i.ibb.co/Rz3jN3B/2021-10-28-20.png)
![](https://i.ibb.co/k8wkcNs/2021-10-28-21.png)
![](https://i.ibb.co/tQPt27P/2021-10-28-23.png)
![](https://i.ibb.co/Bn11Qwg/2021-10-28-24.png)
![](https://i.ibb.co/KVg8zB8/2021-10-28-25.png)
![](https://i.ibb.co/Cvhhv3p/2021-10-28-26.png)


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

### Apache Jmeter: 
JMeter es una herramienta de testing cuyas funcionalidades se pueden resumir en tres:
1. •	Diseñar un testplan, esto es, generar un fichero. jmx
1. •	Ejecutar un testplan
1. •	Ver de distintas formas los resultados de la ejecución de un testplan (vía listeners)
Para diseñar un testplan, JMeter dispone de una interfaz GUI a modo de diseñador, en la que el tester puede ir agregando componentes de manera visual, y ejecutar los componentes agregados, viendo el resultado. Una vez finalizado el diseño del testplan, la herramienta permite grabar este como un fichero. jmx.

![](https://www.programaenlinea.net/wp-content/uploads/2020/07/jmeter.png)
![](https://www.arquitecturajava.com/wp-content/uploads/00118.gif)


La capa de servicios de presentación es responsable de:
1. •	Obtener información de usuario.

1. •	Enviar la información del usuario a los servicios de negocios para su procesamiento 

1. •	Recibir los resultados del procesamiento de los servicios de negocios

1. •	Presentar estos resultados al usuario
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

## PLANTILLAS
En esta sección se verifico y se miro opciones para ver cual plantilla se acoplaba mejor estéticamente a nuestro sistema y que era lo que seria llamativo para el usuario.

![](https://i.ibb.co/N7Dx4s7/Imagen12.png)
![](https://i.ibb.co/M9V7zYq/Imagen13.png)
![](https://i.ibb.co/rHPgbq5/Imagen14.jpg)
![](https://i.ibb.co/qkCb5ff/Imagen11.png)

## OBJETIVOS

La prueba de software es un elemento crítico para la garantía del correcto funcionamiento del software.
Objetivos:
1. •	Detectar defectos en el software.
1. •	Verificar la integración adecuada de los componentes.
1. •	Verificar que todos los requisitos se han implementado correctamente.
1. •	Identificar y asegurar que los defectos encontrados se han corregido antes de entregar el software al cliente.
1. •	Diseñar casos de prueba que sistemáticamente saquen a la luz diferentes clases de errores, haciéndolo con la menor cantidad de tiempo y esfuerzo.

## VISION GENERAL

### PRUEBAS DE UNIDAD
1. •	Se centra los esfuerzos en la unidad más pequeña del diseño de software: el componente o modulo.
1. •	Se enfocan en la lógica de procesamiento interno y de las estructuras de datos dentro de la frontera de un componente.
1. •	Se realiza en paralelo para múltiples componentes.
### Las 3 A’s del unit testing
1. Para llevar a cabo buenas pruebas unitarias, deben estar estructuradas siguiendo las tres A’s del Unit Testing. Se trata de un concepto fundamental respecto a este tipo de pruebas, que describe un proceso compuesto de tres pasos.
1. 	Arrange (organizar). Es el primer paso de las pruebas unitarias. En esta parte se definen los requisitos que debe cumplir el código.
1. 	Act (actuar). Es el paso intermedio de las pruebas, el momento de ejecutar el test que dará lugar a los resultados que deberás analizar.
1. 	Assert (afirmar). En el último paso, es el momento de comprobar si los resultados obtenidos son los que se esperaban. Si es así, se valida y se 
        sigue adelante. Si no, se corrige el error hasta que desaparezca.
![](https://cdn-bjcjl.nitrocdn.com/HQYXfZvlijlYvwqzOZEqIWtqVqwJebrr/assets/static/optimized/rev-d69c93a/wp-content/uploads/2019/08/Unit-testing-3-A.png)

[ESTE LINK LO DIRECCIONA A LA ACTIVIDAD ESPECIFICA](https://github.com/JonatanR97/PROYECTO-ANALISIS-DE-SISTEMAS-2/wiki/PRUEBAS-AL-SISTEMA#pruebas-de-unidad)

### PRUEBA DE VALIDACION
1. •	La validación del software se logra a través de una serie de pruebas que demuestran conformidad con los requerimientos.
1. •	Un plan de prueba subraya las clases de pruebas que se van a realizar y un procedimiento de prueba define casos de prueba específicos que se 
        diseñan para garantizar que: se satisfacen todos los requerimientos de funcionamiento, se logran todas las características de comportamiento, 
        todo el contenido es preciso y se presenta de manera adecuada, se logran todos los requerimientos de rendimiento, la documentación es correcta y 
        se satisfacen la facilidad de uso y otros requerimientos.

[ESTE LINK LO DIRECCIONA A LA ACTIVIDAD ESPECIFICA](https://github.com/JonatanR97/PROYECTO-ANALISIS-DE-SISTEMAS-2/wiki/PRUEBAS-AL-SISTEMA#pruebas-de-validaci%C3%93n)

### PRUEBA DE SISTEMA
1. Es una serie de diferentes pruebas cuyo propósito principal es ejercitar por completo el sistema basado en computadora.
1. Aunque cada prueba tenga un propósito diferente, todo él funciona para verificar que los elementos del sistema se hayan integrado de manera adecuada y que se realicen las funciones asignadas.

[ESTE LINK LO DIRECCIONA A LA ACTIVIDAD ESPECIFICA](https://github.com/JonatanR97/PROYECTO-ANALISIS-DE-SISTEMAS-2/wiki/PRUEBAS-AL-SISTEMA#pruebas-de-sistema)

## CICLO COMPLETO DE PRUEBAS
![](https://i.ibb.co/gDNNcDD/Imagen15.png)

# RECOMENDACIONES
1. 	Cada caso de prueba debe definir el resultado de salida esperado.
1. 	El programador debe evitar probar sus propios programas, ya que desea (consciente o inconscientemente) demostrar que funcionan sin problemas.
1. 	Se debe inspeccionar a conciencia el resultado de cada prueba, así, poder descubrir posibles síntomas de defectos.
1. 	Al generar casos de prueba, se deben incluir tanto datos de entrada válidos y esperados como no válidos e inesperados.
1. 	Las pruebas deben centrarse en dos objetivos (es habitual olvidar el segundo):
* •	Probar si el software no hace lo que debe hacer
* •	Probar si el software hace lo que debe hacer, es decir,
* •	provoca efectos secundarios adversos

1. 	Se deben evitar los casos desechables, es decir, los no documentados ni diseñados con cuidado.
1. 	No deben hacerse planes de prueba suponiendo que, prácticamente, no hay defectos en los programas y, por lo tanto, dedicando pocos recursos a las              
        pruebas.
1. 	La experiencia parece indicar que donde hay un defecto hay otros, es decir, la probabilidad de descubrir nuevos defectos en una parte del 
        software es proporcional al número de defectos ya descubierto.
1. 	Las pruebas son una tarea tanto o más creativa que el desarrollo de software. Siempre se han considerado las pruebas como una tarea destructiva y 
        rutinaria
# CONCLUSION

En Conclusión, un proyecto de desarrollo de un Sistema de Información comprende varios componentes o pasos llevados a cabo durante la etapa del análisis, el cual ayuda a traducir las necesidades del cliente en un modelo de Sistema que utiliza uno más de los componentes: Software, hardware, personas, base de datos, documentación y procedimientos.
En una organización o Empresa, el análisis y Diseño de Sistemas, es el proceso de estudiar su Situación con la finalidad de observar cómo trabaja y decidir si es necesario realizar una mejora; el encargado de llevar a cabo estas tareas es el analista de sistemas.
Antes de comenzar con el desarrollo de cualquier proyecto, se conduce un estudio de Sistemas para detectar todos los detalles de la situación actual de la empresa. La información reunida con este estudio sirve como base para crear varias estrategias de Diseño. Los administradores deciden que estrategias seguir.
Los Gerentes, empleados y otros usuarios finales que se familiarizan cada vez más con el uso de computadoras están teniendo un papel muy importante en el desarrollo de sistemas.
Todas las organizaciones son Sistemas que actúan de manera reciproca con su medio ambiente recibiendo entradas y produciendo salidas. Los Sistemas que pueden estar formados por otros Sistemas de denominan subsistemas y funcionan para alcanzar los fines de su Implantación.
Es por eso por lo que existen varios modelos o métodos para la realización del análisis y diseño de un sistema, lo primero del trabajo fue revisar que es el Análisis y el diseño y posteriormente el autor Kendall, presenta varios modelos que podemos utilizar para la realización y elaboración de un proceso y trabajo exhaustivo y dar solución o respuesta al problema que se ha generado desde la perspectiva del programador y analista.

[ESTE LINK LO DIRECCIONA A DONDE ESTAN LOS ARCHIVOS PARA SU CORRESPONDIENTE DESCARGA](https://github.com/JonatanR97/PROYECTO-ANALISIS-DE-SISTEMAS-2/issues/2#issuecomment-955083531)

***






