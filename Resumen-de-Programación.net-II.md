                                                RESUMEN DE LOS TEMAS PROGRAMACIÓN II
Nombre: Annya Marcela Chiriboga Carrión
Fecha entrega: 13/06/2019    
Ciclo: 4to análisis de sistemas

                                              1.- DataGridView.

Con el DataGridView control, puede mostrar y editar datos tabulares desde muchos tipos diferentes de orígenes de datos.
Enlazar datos a la DataGridView control es sencillo e intuitivo y en muchos casos es tan sencillo como la configuración de la DataSource propiedad. Al enlazar a un origen de datos que contiene varias listas o tablas, establecer el DataMember propiedad en una cadena que especifica la lista o tabla para enlazar.

El DataGridView control admite el modelo de enlace de datos de Windows Forms estándar, por lo que se enlazará a las instancias de las clases descritas en la lista siguiente:

      •	Cualquier clase que implementa el IList interfaz, incluidas las matrices unidimensionales.
      •	Cualquier clase que implementa el IListSource interfaz, como el DataTable y DataSet clases.
      •	Cualquier clase que implementa el IBindingList interfaz, como la BindingList<T> clase.
      •	Cualquier clase que implementa el IBindingListView interfaz, como la BindingSource clase.
El DataGridView control admite el enlace de datos a las propiedades públicas de los objetos devueltos por estas interfaces o a la colección de propiedades devuelto por una ICustomTypeDescriptor interfaz, si se implementa en los objetos devueltos.

Normalmente, se enlazará a un BindingSource componente y enlace el BindingSource componente a otro origen de datos o rellenarlo con objetos de negocios. El BindingSource componente es el origen de datos preferido porque puede enlazar a una amplia variedad de orígenes de datos y puede resolver automáticamente muchos problemas de enlace de datos.Para obtener más información, consulte componente BindingSource.

El DataGridView control también puede usarse en independiente modo con ningún almacén de datos subyacente. Para obtener un ejemplo de código que usa un independiente DataGridView control, vea Tutorial: Crear una independiente de Windows Forms DataGridView Control

El DataGridView control es altamente configurable y extensible, y proporciona muchas propiedades, métodos y eventos para personalizar su apariencia y comportamiento. Si desea que la aplicación de Windows Forms para mostrar datos tabulares, considere el uso de la DataGridView control antes que otras (por ejemplo, DataGrid). Si va a mostrar una cuadrícula pequeña de valores de solo lectura, o si va a habilitar un usuario editar una tabla con millones de registros, la DataGridView control le proporcionará una solución de bajo consumo de memoria, fácilmente programable.

                                                   2.- Cuadros de Dialogo.

Las aplicaciones independientes tienen normalmente una ventana principal que muestra los datos principales en el que la aplicación funciona y expone la funcionalidad para procesar los datos a través de interfaz de usuario (UI) mecanismos, como las barras de menús, barras de herramientas y barras de estado. Una aplicación no trivial también puede mostrar ventanas adicionales para realizar lo siguiente:

    •	Mostrar información específica a los usuarios.
    •	Recopilar información de los usuarios.
    •	Mostrar y recopilar información.

Estos tipos de ventanas se conocen como cuadros de diálogo, y hay dos tipos: modales y no modales.
Un modal cuadro de diálogo se muestra una función cuando la función necesita datos adicionales de un usuario para continuar. 
Como la función depende del cuadro de diálogo modal para recopilar datos, el cuadro de diálogo modal también impide que un usuario active otras ventanas de la aplicación mientras permanece abierto. En la mayoría de los casos, un cuadro de diálogo modal permite que un usuario indique cuando ha terminado con el cuadro de diálogo modal presionando un Aceptar o cancelar botón.

Al presionar el Aceptar botón indica que el usuario ha especificado los datos y quiere que la función continúe procesando esos datos. Al presionar el cancelar botón indica que un usuario desea detener la ejecución de la función .Los ejemplos más comunes de cuadros de diálogo modales se muestran para abrir, guardar e imprimir datos.

Un no modal cuadro de diálogo, por otro lado, no impide que un usuario active otras ventanas mientras está abierto. Por ejemplo, si un usuario quiere buscar las repeticiones de una palabra determinada en un documento, a menudo una ventana principal abrirá un cuadro de diálogo para solicitar al usuario la palabra que está buscando. En cambio, como buscar una palabra no impide que un usuario edite el documento, el cuadro de diálogo no necesita ser modal. Un cuadro de diálogo no modal proporciona al menos un cerrar botón para cerrar el cuadro de diálogo y puede proporcionar botones adicionales para ejecutar funciones específicas, como un Buscar siguiente botón para buscar la siguiente palabra que coincide con los criterios de búsqueda de una búsqueda de palabras.

Windows Presentation Foundation (WPF) le permite crear varios tipos de cuadros de diálogo, incluidos los cuadros de mensaje, cuadros de diálogo comunes y cuadros de diálogo personalizados. Este tema describe cada uno y el ejemplo de cuadro de diálogo proporciona ejemplos relacionados.

Cuadros de mensaje
Un cuadro de mensaje es un cuadro de diálogo que puede usarse para mostrar información textual y permitir a los usuarios tomar decisiones con los botones. En la siguiente figura se muestra un cuadro de mensaje que muestra información de texto, realiza una pregunta y proporciona tres botones al usuario para responderla.

                                                        3.- Base de Datos

Se llama base de datos, o también banco de datos, a un conjunto de información perteneciente a un mismo contexto, ordenada de modo sistemático para su posterior recuperación, análisis y/o transmisión. Existen actualmente muchas formas de bases de datos, que van desde una biblioteca hasta los vastos conjuntos de datos de usuarios de una empresa de telecomunicaciones.

Las bases de datos son el producto de la necesidad humana de almacenar la información, es decir, de preservarla contra el tiempo y el deterioro, para poder acudir a ella posteriormente. En ese sentido, la aparición de la electrónica y la computación brindó el elemento digital indispensable para almacenar enormes cantidades de datos en espacios físicos limitados, gracias a su conversión en señales eléctricas o magnéticas.

El manejo de las bases de datos se lleva mediante sistemas de gestión (llamados DBMS por sus siglas en inglés: Database Management Systems o Sistemas de Gestión de Bases de Datos), actualmente digitales y automatizados, que permiten el almacenamiento ordenado y la rápida recuperación de la información. En esta tecnología se halla el principio mismo de la informática.

En la conformación de una base de datos se pueden seguir diferentes modelos y paradigmas, cada uno dotado de características, ventajas y dificultades, haciendo énfasis en su estructura organizada, su jerarquía, su capacidad de transmisión o de interrelación, etc. Esto se conoce como modelos de base de datos y permite el diseño y la implementación de algoritmos y otros mecanismos lógicos de gestión, según sea el caso específico.

Existen diferentes clasificaciones de las bases de datos, atendiendo a características puntuales:

Según su variabilidad. Conforme a los procesos de recuperación y preservación de los datos, podemos hablar de:
      •	Bases de datos estáticas. Típicas de la inteligencia empresarial y otras áreas de análisis histórico, son bases de 
        datos de sólo lectura, de las cuales se puede extraer información, pero no modificar la ya existente.
      •	Bases de datos dinámicas. Aparte de las operaciones básicas de consulta, estas bases de datos manejan procesos de 
        actualización, reorganización, añadidura y borrado de información.
        Según su contenido. De acuerdo a la naturaleza de la información contenida, pueden ser:
      •	Bibliográficas. Contienen diverso material de lectura (libros, revistas, etc.) ordenado a partir de información 
        clave como son los datos del autor, del editor, del año de aparición, del área temática o del título del libro, 
        entre otras muchas posibilidades.
      •	De texto completo. Se manejan con textos históricos o documentales, cuya preservación debe ser a todo nivel y se 
        consideran fuentes primarias.
      •	Directorios. Listados enormes de datos personalizados o de direcciones de correo electrónico, números telefónicos, 
         etc. Las empresas de servicios manejan enormes directorios clientes, por ejemplo.
      •	Especializadas. Bases de datos de información hiper_especializada o técnica, pensadas a partir de las necesidades 
        puntuales de un público determinado que consume dicha información.

                                         4.-  Sistema Gestor de Base de Datos (SGBD)

Un Sistema de Gestión de Bases de Datos (SGBD1) consiste en una colección de datos interrelacionados y un conjunto de programas para acceder a los mismos. Esta definición es prácticamente idéntica a la que se dio anteriormente de Sistema de Información, de hecho normalmente en el núcleo de un SI se sitúa un SGBD. 

El caso de lo SIG es un poco diferente ya que en principio las bases de datos espaciales no son adecuadas para su manejo con SGBD tradicionales. Sin embargo, a lo largo del desarrollo de las tecnologías ligadas a los SIG desde los setenta hasta la actualidad, una de las tendencias más claras es el papel, cada vez más importante, que tiene el uso de SGBD para la gestión de datos temáticos como apoyo al SIG.

En principio se utilizaron para almacenar los atributos temáticos asociados a un conjunto de entidades espaciales almacenadas en formato vectorial, hoy en día se están empezando a utilizar además para el almacenamiento de la información geométrica (conjunto de coordenadas) de las entidades espaciales. Aunque se han hecho algunos intentos para almacenar información en formato raster en un SGBD, esta opción no resulta eficiente.

Un SGBD permite el almacenamiento, manipulación y consulta de datos pertenecientes a una base de datos organizada en uno o varios ficheros. En el modelo más extendido (base de datos relacional) la base de datos consiste, de cara al usuario, en un conjunto de tablas entre las que se establecen relaciones. A pesar de sus semejanzas (ambos manejan conjuntos de tablas) existen una serie de diferencias fundamentales entre un SGBD y un programa de hoja de cálculo, la principal es que un SGBD permite: El método de almacenamiento y el programa que gestiona los datos (servidor) son independientes del programa desde el que se lanzan las consultas (cliente).
        
En lugar de primarse la visualización de toda la información, el objetivo fundamental es permitir consultas complejas, cuya resolución está optimizada, expresadas mediante un lenguaje formal. El almacenamiento de los datos se hace de forma eficiente aunque oculta para el usuario y normalmente tiene, al contrario de lo que ocurre con las hojas de cálculo, poco que ver con la estructura con la que los datos se presentan al usuario. El acceso concurrente de múltiples usuarios autorizados a los datos, realizando operaciones de actualización y consulta de los mismos garantizando la ausencia de problemas de seguridad (debidos a accesos no autorizados) o integridad (pérdida de datos por el intento de varios usuarios de acceder al mismo fichero al mismo tiempo.

                                                        5. Arquitectura

Mostramos los tres principales niveles que presentan las bases de datos.
Los usuarios no tienen por qué conocer como están organizados y almacenados los datos. 

Por este motivo una base de datos debe presentar los datos de forma que el usuario pueda interpretarlos y modificarlos. Evidentemente esto no lo podemos aplicar a un informático que necesite saber dónde se encuentran físicamente los datos para poder tratarlos. 

Podemos destacar tres niveles principales según la visión y la función que realice el usuario sobre la base de datos: 

    •   Nivel Interno: es el nivel más cercano al almacenamiento físico de los datos. Permite escribirlos tal y como están 
        almacenados en el ordenador. En este nivel se diseñan los archivos que contienen la información, la ubicación de 
        los mismos y su organización, es decir se crean los archivos de configuración.

    •   Nivel conceptual: En este nivel se representan los datos que se van a utilizar sin tener en cuenta aspectos como 
        lo que representamos en el nivel interno.

    •   Nivel externo: es el más cercano al usuario. En este nivel se describen los datos o parte de los datos que más 
        interesan a los usuarios.

Estos tres niveles de visión de usuarios los proporcionan los sistemas gestores de base de datos (ya veremos más adelante que significa esto). 

Una base de datos específica tiene un único nivel interno y un único nivel conceptual pero puede tener varios niveles externos. 

                                                 6. Arquitectura Cliente Servidor

Esta arquitectura consiste básicamente en un cliente que realiza peticiones a otro programa (el servidor) que le da respuesta. Aunque esta idea se puede aplicar a programas que se ejecutan sobre una sola computadora es más ventajosa en un sistema operativo multiusuario distribuido a través de una red de computadoras. La interacción cliente-servidor es el soporte de la mayor parte de la comunicación por redes. Ayuda a comprender las bases sobre las que están construidos los algoritmos distribuidos.

Bibliografía
Alvarez, S. (15 de Junio de 2007). desarrollaweb.com. Obtenido de https://desarrolloweb.com/articulos/arquitectura-base-de-datos.html

Anonimo. (02 de Julio de 2012). sistema gestion de base de datos. Obtenido de https://www.um.es/geograf/sigmur/sigpdf/temario_9.pdf

Anonimo. (17 de Abril de 2017). EcuRed. Obtenido de https://www.ecured.cu/Arquitectura_Cliente_Servidor

Microsoft. (20 de Marzo de 2015). Microsoft Docs. Obtenido de https://docs.microsoft.com/es-es/dotnet/framework/wpf/app-development/dialog-boxes-overview

Microsoft. (22 de Mayo de 2017). Microsoft Docs. Obtenido de https://docs.microsoft.com/es-es/dotnet/framework/winforms/controls/datagridview-control-overview-windows-forms
Raffino, M. E. (10 de Enero de 2019). Concepto.de. Obtenido de https://concepto.de/base-de-datos/


