Welcome to the BASE-DE-DATOS-2 wiki!


VARIABLE
Una variable es una expresión de almacenamiento y la mínima unidad de almacenamiento posible, incluso en una base de datos. Una variable es asociada a un tipo de dato, al igual que sucede con los campos. Sin embargo, entre estos dos hay una diferencia fundamental y es que las variables no se encuentran estructuradas, mientras que los campos sí.

            Los tipos de datos que pueden tomar las variables son los mismos que los de un campo, sin embargo, es más común encontrar una mayor especificidad en una variable en cuanto al tipo de dato numérico (si es un int o un float por ejemplo).

            En general, en el capo de la informática, las variables son asociadas con la programación dado que son la mínima unidad de almacenamiento en esa área y en un principio, una variable en específico será el elemento a trabajar en códigos que no estén en una programación orientada a objetos. En la POO una variable definirá un atributo, por ejemplo.

            Propiedades

Son la mínima unidad de almacenamiento posible.
No se encuentran estructuradas.
Las variables se encuentran asociadas a un tipo de datos al igual que los campos.
            Características

Mediante su uso, se puede realizar cualquier tipo de acción en un software.
Según el tipo de dato de la variable, ocupará más o menos espacio en la memoria del sistema.
No solo se asocian al mundo de la computación sino al de muchas otras áreas que hacen uso de las matemáticas (y de la computación).
            Entorno

            Las variables Se pueden conseguir en cualquier campo relativo a la matemática, no solamente en la informática, muchas veces estas se ven en estudios estadísticos de áreas que no tienen nada que ver con ciencias informáticas propiamente.

            Ejemplo

            La declaración de una variable en cualquier lenguaje informático. Por ejemplo: int a = 10; .


CAMPO
En la informática, un campo es una unidad de almacenamiento. El mayor uso de campo se da en el entorno de las de datos, donde un campo es la expresión o unidad mínima a la que puede accederse en una base de datos.

            Los campos están hechos para diferentes tipos de datos en específico. Es decir, a cada campo es asociado un tipo de dato en específico. Y cada uno de estos puede ser limitado a admitir cada uno de estos tipos de datos en virtud de las necesidades del usuario o de la funcionalidad del programa.

            Propiedades

Cada campo pertenece a un tipo de dato en específico.
Los campos pueden ser:
Texto (alfanuméricos).
Número
Fecha y Hora
TimeStamp
Moneda
Auto numeración (autoincrementales)
Booleano (del tipo sí/no o verdadero/falso)
Hipervínculo
Calculado (resultado de expresiones aplicadas a varios campos)
Imágenes
Videos
Sonidos
Objetos (como los objetos OLE de la ofimática)
Características

Cuando se unen varios campos se obtiene un registro.
Permiten el almacenamiento de información.
Se ven limitados a admitir solamente el tipo de dato para el cual están hechos.
            Entorno

            El entorno de los campos son los softwares donde es necesario almacenar información en pequeñas unidades de almacenamiento.

            Ejemplo

Una celda de Excel.


REGISTRO
Un registro es la unión de varios campos. Este es conocido en también con una fila en el entorno de las bases de datos. Otro nombre dado y que aplica a áreas como la matemática es el de “tupla”. Una “tupla”, al igual que un registro, es la unión de n-elementos, en este caso, cada uno de esos elementos es conocido como campo. Este es un objeto que tiene una estructura, al igual que un campo.

            Por regla general, cada registro debe tener una numeración única. Muchos DBMS se basa en el uso del tipo de dato (campo) de “autonumeración”, de forma tal que cada registro quede identificado de manera única.

            Es común que cada uno de estos registros tenga información que se relacione. Es decir, los capos que lo componen, generalmente guardan algún tipo de relación entre ellos. Así puedes, cada registro repite los mismos tipos de campos con valores que pueden ser diferentes o iguales para cada uno pero que debe ser único gracias al campo autonumerado que suele ser un identificador único por registro.

            Propiedades

Su estructura básica se basa en la unión de varios campos.
Cada registro posee un identificador que debe ser único.
Los DBMS por sí solos suelen números de forma única cada registro.
Cada registro contiene un identificador del tipo “llave primaria”.
El uso de “Llave foráneas” se ve representado en los registros.
            Características

Las bases de datos pueden ser relacionadas gracias al uso de identificadores únicos en cada registro.
Los registros permiten dar una mejor estructura a las bases de datos.
Hacen uso de las llamadas “tuplas” de la matemática.
            Entorno

            El entorno más común de los registros son las bases de datos, donde estos se basan de la unión de varios campos a los cuales les fue ingresada información.

            Ejemplo

            Un ejemplo muy común de registro es cuando se rellenan los campos que pertenecen a una misma tabla. Por ejemplo, un formulario de solicitud de datos o de encuesta guarda los resultados en un registro de respuesta que evidentemente se relaciona.

 

 


TABLA
Las tablas son estructuras compuestas de campos y registros que recopilan información. El conjunto de tablas con información se denomina base de datos y generalmente para recopilar información que llenen la tabla, se hace uso de un software para que la información pueda ser ingresada a ellas. Las tablas son parte del modelado y estructurado de los datos que serán almacenados en la DB.

            Una tabla tiene un formato de filas y columnas, correspondientes a los campos y los registros. Esta es una estructura fácil de relacionar e interpretar. Las tablas permiten estructura y organizar la información almacenada en la base de datos, y es el tipo de estructura que permite que los datos sean consultados para un determinado fin que pueda tener un software.

            Principalmente, en papel, hay dos tipos de tablas fundamentales: Las persistentes y las temporales. Las persistentes deben ser eliminadas manualmente y sus registros también pueden ser modificados y eliminados manualmente. Mientras que las temporales eliminan la tabla, y en consecuencia los registros, de forma automática según el hecho dado a esta tabla temporal.

            Propiedades

Su estructura se basa en la combinación de campos y registros (columnas y filas).
Las tablas pueden estar relacionadas entre sí.
Las tablas pueden ser persistentes (permanecen en memoria) o temporales.
            Características

Al combinar varias tablas se obtiene una base de datos.
Las relaciones de las tablas permiten establecer un modelo relacional para una base de datos.
Entorno

            El entorno de las tablas es el de cualquier software que se base en el almacenamiento de datos para realizar una determinada acción. Dicha acción puede ser el almacenamiento propiamente dicho. Pero también tienen uso en softwares como Excel donde las tablas aparte de almacenar datos suelen hacer cálculos con dichos datos.

Ejemplo       

El ejemplo más común de las tablas lo vemos en Excel, donde se tienen campos y registros que pueden ser modificados. En una tabla de Excel cada composición de campos y registros es conocido como una celda y muchas celdas componen una hoja de Excel, dicha hoja es una tabla. 

 


BASE DE DATOS
Una base de datos es un conjunto de datos que pertenecen a un mismo contexto y que se encuentran estructurados. Estos datos en conjunto tienen un significado implícito formando información (datos organizados) pero que sueltos o particulares y sin contexto no significan nada. Así pues, una base de datos almacena ciertos tipos de datos que de alguna manera son hechos reales que pueden ser representados de forma que puedan ser almacenados.

            Las bases de datos suelen tener datos que deben ser protegidos, cuando hablamos de datos como los datos personales de una persona o la información de la cuenta bancaria de un cliente de un banco. Para que esto suceda, algunos países tienen leyes que amparan dichos datos.

Las bases de datos están compuestas de tablas y a su vez, estas de columnas y filas (también conocidas como campos y registros) y a su vez lo almacenado en cada una de estas debe tener un tipo de datos en específico, no son solo espacios para almacenar lo que sea.

            Para poder realizar una base de datos es necesario un DBMS que permite desarrollar, en algunos casos, tanto el modelado de la base de datos como esta propiamente. De forma tal que se pueda crear, administrar, modificar y manipular según la necesidad que se presente a la hora de que esta sea creada.

            Principalmente existen dos tipos de base de datos:

Estáticas: Son aquella de solo consulta y lectura de la información. La información que contienen no puede ser modificada. Por lo general estas contienen datos históricos.
Dinámicas: Son aquellas en las cuales los datos suelen cambiar a lo largo del tiempo. En estas suelen haber cambios, consultas, ediciones, etc..
Propiedades

Se basan en el modelado de Base de Datos hecho por el arquitecto de Base de Datos.
Su estructura básica se basa en el modelo relacional, constituido de tablas y relaciones.
Se crean a partir de un DBMS.
Almacenan básicamente cualquier tipo de dato.
Características

Permiten almacenar y administrar grandes cantidades de datos.
Protegen y mantienen la integridad de los datos.
Se vinculan con otros softwares en virtud de crear sistemas.
Son uno de los campos que se utilizan en básicamente cualquier área de la informática.
Entorno

Las bases de datos tienen su entorno en el mundo de la computación, en cualquier sistema que necesiten del almacenamiento y manejo de la información. Estos sistemas pueden ser de cualquier campo que los necesite.

Ejemplo

La base de datos por excelencia utilizada hoy en día por los ingenieros civiles a nivel nacional, conocida como “Lulowin”.

VALIDACIÓN
La Validación de datos en un proceso que permite revisar los datos que se integran a una base de datos, en virtud de que estos sean entregados de forma limpia, segura, precisa y consistente. Esta verificación es automática y asegura que los datos que fueron entregados sean razonables y factibles.

            Es importante destacar que la validación no verifica si el dato ingresado es correcto necesariamente, pero si asegura que el dato ingresado tenga sentido lógico y que esté de acuerdo a los parámetros sobre los cuales fue construida la base de datos.

Propiedades

Son específicas de un campo.
Aplican para cualquier tipo de dato.
La validación puede ser:
Del tipo de dato introducido
Obligatorio
Identificador Único
Verificación de Rango
Formato
Elección Restringida
Integridad Referencial (Base de datos relacional)
Características

Permiten mantener la integridad de los datos ingresados.
Permiten restringir los datos ingresados.
En Access la validación puede ser:
Regla de Validación de Campo
Regla de Validación de Registro
Validación de formulario
Entorno

Las bases de datos, a la hora de ingresar los datos o de definir lo datos que podrían sen ingresados a dicha base de datos en cualquier DBMS que permita definir una validación para un campo en específico.

Ejemplo

Las restricciones de edad, donde un usuario a registrarse no puede ser menor de edad.

MÁSCARA
Las máscaras en una base de datos, también conocida como máscaras de entrada definen el formato de una entrada de datos válidos. Estas son importantes cuando es necesario o importante el valor de entrada de un dato y que además este sea uniforme. Estas proporcionan control a valor que debe introducirse en un campo

En Access una máscara consta de 3 secciones, de las cuales una sola es obligatoria y las demás opcionales. La primera sección está compuesta de una cadena de caracteres que indica literalmente el formato de lo que se requiere ver introducido en la máscara. La segunda sección es opcional, si su valor es 0 la cadena de la primera opción se almacena con los datos, si es una 1 solo se almacenará el dato introducido. La tercera sección define el carácter de marcador de posición, este indica los “espacios en blanco” como un espacio.

Propiedades

Se encuentran definidas por la misma base de datos.
Otorgan un formato definido a ciertos tipos de datos.
Permiten controlar los datos de entrada.
Características

Protegen la integridad de los datos en cuestión.
Ayudan al usuario a saber cuál es el formato o el tipo de dato que deben ingresar.
Entorno

El entorno de las máscaras son las entradas de dato para algún sistema, pueden ser en bases de datos, registros, etc…

Ejemplo

Un ejemplo de máscara se puede observar cuando en un formulario se pide llenar un campo como una fecha, donde suele salir la entrada de la fecha con un formato dd/mm/aaaa o --/---/---- el cual indica cada valor a introducir.

NORMALIZACIÓN
Las reglas de Normalización están encaminadas a eliminar redundancias e inconsistencias de dependencia en el diseño de las tablas. La normalización evita queries o consultas innecesarias en futuro cuando la base de datos se encuentre en uso.

Propiedades

La normalización elimina los datos redundantes.
Permite establecer relaciones entre tablas.
Características

La normalización consta de cinco niveles, los cuales son:
            Primer nivel de Normalización

Eliminar repeticiones en cada tabla.
Para grupos de datos relacionados, crear tablas.
Cada tabla debe lleva un identificador del tipo llave primaria.
 Segundo nivel de Normalización

Para grupos de datos que aplican a múltiples registros, crear tablas separadas.
Para establecer relaciones entre tablas, se debe hacer uso de una llave foránea. 
            Tercer nivel de Normalización

Eliminar aquellos campos que no dependan de la clave.
Ninguna columna (campo) puede depender de una que no tenga clave. 
            Cuarto Nivel de Normalización

En las relaciones varios-con-varios, entidades independientes no pueden ser almacenadas en la misma tabla.
            Quinto Nivel de Normalización

La tabla original debe ser reconstruida desde las tablas resultantes en las cuales ha sido troceada. 
Entorno

El entorno de la normalización son las bases de datos. Más específicamente, los modelados de bases de datos. 


MODELO DE BASE DE DATOS
Un modelado de base de datos o modelo de datos es un mecanismo que se utiliza para representar y manipular la estructura lógica de la base de datos. Un modelado de base de datos incluye además las relaciones y los tipos de datos que se utilizarán en el modelo. Para realizar estos diseños se utilizan reglas y conceptos de modelos más específicos que los arquitectos de base de datos utilizan en función de las necesidades de la base de datos.

            Entre alguno de los modelos de base de datos se tienen:

Modelo jerárquico
Modelo entidad-relación
Modelo relacional
Y como estos existen muchos otros, cada uno con sus propias virtudes y enfocados a realizar alguna tarea en específico. Por ejemplo, el modelo entidad-relación muestra las entidades en una base de datos. Además, es importante recalcar que no todas las bases de datos son compatibles con todos los modelos existentes. Muchos DBMS se encuentran desarrollados para un tipo de base en particular.

Por lo general es necesario más de un tipo de modelado para desarrollar un modelo que realmente sea implementable a la creación de una base de datos. En esta misma línea de ideas, cabe destacar que el modelado de la base de datos (y de los datos) es uno de los primeros pasos en la creación de esta dado que es sobre lo desarrollado en los diferentes modelados es que se logra tener una visión clara de cómo será desarrollada la base de datos.

Propiedades

Definen a la base de datos, sus relaciones y datos a almacenar.
Se tratan como un esbozo en papel de lo que quiere hacer el administrador de la base de datos.
Características

Algunos DBMS incluyen un modelador de base de datos, desde el cual se puede modificar la base de datos propiamente de manera mucho más sencilla.
Permiten definir el tipo de base de datos que se quiere realizar.
Entorno

El entorno de los modelados de las bases de datos son los DBMS.

Ejemplo

Un modelado de base de datos en Access al establecer las tablas y las relaciones del modelo en el propio entorno de dicho software.

RELACIONES ENTRE TABLAS
Relacionar tablas es un proceso que se realiza en virtud de eliminar la redundancia en una base de datos. Usualmente la manera de eliminar redundancia en una base de datos es el de desglosar una gran tabla en tablas más pequeñas cada una para grupos de datos relacionados y en general aquellos que pertenecen a un mismo registro. Una vez que las tablas han sido desglosadas estas pueden tener campos que se encargan de hacer una referencia a otra tabla, esta es una relación entre tablas.

Propiedades

Una de las propiedades principales de las relaciones entre tablas es que pueden ser de 3 tipos diferentes. Esto sucede en cualquier DBMS y en cualquier modelado de datos. Estas son:
Relación uno a varios: Por ejemplo, un registro de clientes en el que cada cliente puede hacer varios pedidos, en la tabla Clientes el cliente estará registrado una vez y con su ID se logran varios pedidos en la tabla Pedidos.
Relación varios a varios: Por ejemplo, se tienen dos tablas, una de productos y otra de pedidos en la que un pedido puede pedir varios productos y un producto puede estar en varios pedidos.
Relación uno a uno: Esta es la más inusual, podría ser utilizada para dividir el contenido de una tabla por razones de seguridad (es decir, en virtud de la seguridad) o por querer añadir información que solo aplica a ese subconjunto de la tabla.
Solo puede haber una relación entre dos tablas.
Cada tabla puede estar relacionada con varias otras tablas, pero solo una vez, como dicho anteriormente.
Características

Gracias a las relaciones entre tablas, es posible normalizarlas.
Permiten crear un modelos relacionales.
Entorno

Bases de datos y modelados de bases de datos.

Ejemplo

Un tipo de relación uno a muchos es cuando un cliente puede comprar muchos artículos, pero cada artículo solo puede adquirido por un comprador.


SISTEMA OPERATIVO
Un sistema operativo es un conjunto de softwares que gestionan el hardware y permiten a este ejecutar otros softwares y que controlan los procesos más básicos de cualquier máquina. De hecho, los sistemas operativos tienen una función amplia pero limitada, por ejemplo, el sistema de búsqueda de archivos es un software que comunica al usuario con el sistema operativos más no es parte del mismo sino una aplicación sobre él.

            Siendo este quien gestiona el hardware, también relaciona las diferentes partes del mismo, en virtud de ofrecer al usuario de la máquina la experiencia requerida. Hay sistemas operativos en cualquier dispositivo electrónico para que así, el software pueda realizar una determinada tarea.

            Existen diferentes tipos de sistemas operativos: Los de código abierto (GNU) que permiten al usuario realizar modificaciones sobre el código e incluso lanzar sus propias versiones o adecuar el sistema operativo de acuerdo a sus necesidades y los Propietario cuyo código no deja ser visto y no puede ser modificado además de tener la necesidad de pagar por su uso. Generalmente se elige el sistema operativo en función de la necesidad del usuario y aunque generalmente cada sistema operativo está diseñado para fines diferentes, gracias a la amplia variedad de softwares existentes en la realidad casi cualquier sistema operativo puede ser utilizado para cualquier fin (aunque no sea ideal).

            Propiedades

Está conformado por softwares que dan órdenes al hardware.
Funge como intermediario entre lo físico y tangible de un dispositivo (hardware) y el usuario a través del software.
Pueden ser de código libre o propietario.
Características

Permiten al usuario gestionar el hardware.
Relaciona cada componente de hardware para trabajar en conjunto como un solo dispositivo.
Actualmente reciben soporte y actualizaciones de manera constante.
            Entorno

            Los S.O. se encuentran en cualquier dispositivo que necesite ser controlado. Cualquiera que necesite darle órdenes al hardware a través de una instrucción (generalmente dada por el usuario).

            Ejemplo

            Entre lo S.O. Propietarios se encuentra Windows, Mac iOS, Cisco IOS, etc… y entre los libres Ubuntu, Fedora, Linux Mint, Linux Kali, etc…

            Logos

 

Figura 1. Evolución de los logos de Windows a lo largo de más 3 décadas.

Resultado de imagen de logo de gnu linux 

Figura 2. Logo de GNU/LINUX.

Resultado de imagen de diferentes logos de linux 

Figura 3. Algunas de las muchas distribuciones de Linux.


SISTEMAS
Un sistema es un conjunto de elementos que se relacionan entre sí para lograr un determinado fin. Un sistema no tiene por qué estar relacionado con la computación necesariamente. En cualquier área del saber pueden existir sistemas. Gracias a la matemática discreta y a la lógica es posible establecer sistemas como un problema relativo a la computación, dado que, según áreas como la lógica, cualquier problema de la realidad puede ser representado como un problema matemático. Este problema puede ser definido como un conjunto y sus elementos según la matemática discreta.

            Propiedades

            Entre las propiedades de un sistema, podemos mencionar las siguientes:

Cada elemento de un sistema debe estar relacionado con al menos otro elemento de ese mismo conjunto.
Todos los elementos deben lograr un mismo fin en común. No tiene sentido que un elemento de un sistema como el “Sistema Nervioso” sea un Libro, por ejemplo.
Cada elemento de un sistema, sea un sistema material o un sistema conceptual, debe poder ser representado matemática y lógicamente.
Características

La interrelación de cada uno de los elementos del sistema permite lograr un determinado fin.
Los sistemas pueden estar referidos a una materia física propiamente, como lo sería el sistema circulatorio del cuerpo humano. O pueden referirse a una representación más abstracta de un área del saber, como lo sería el conjunto de números naturales.  Aquellos referidos a una materia real son conocidos como: Sistemas Materiales. Los otros son Sistemas conceptuales.
Los sistemas no se encuentran limitados a ningún área del saber. Cada una de ellas puede formar sus propios sistemas.
Gracias a los avances en matemática y lógica, absolutamente cualquier sistema puede tener una representación como un problema matemático.
-En teoría, cada sistema es parte de un sistema aún mayor.
Cada sistema tiene sus propias funciones, estas pueden ser analogías a las funciones o métodos de una clase en computación.
Entorno

Un sistema puede tener absolutamente cualquier entorno, puesto que los sistemas pueden referirse a cualquier área del saber no hay un límite propiamente dicho para que estos puedan existir.

Ejemplo

Un sistema operativo es un ejemplo de un sistema. Este es un conjunto de software que permiten relacionar al usuario con el hardware, permitiendo que este pueda realizar diferentes tareas. De esta forma, gestiona los recursos del hardware a través del software. 


DATOS
Un dato es una representación gráfica/simbólica del valor de una variable. Este valor puede ser un número, una letra, etc… y puede representar una variable cuantitativa o cualitativa. Son los datos aquello que es manipulado por el computador para realizar los diferentes procesos que son dictados en los programas que se encargan de hacer algún trabajo con ellos. Un dato no representa una información propiamente dicha, esto se debe a que los datos por si solos pueden no representar algo en particular. Es decir, los datos se convierten en información cuando estos son analizados en conjunto bajo algún enfoque conveniente para su interpretación.

Entre los tipos de datos podemos mencionar: Booleanos, byte, char, int, long, float/double, string, array.

Cada tipo de dato ocupa una cantidad de espacio específico en un computador cuando este es almacenado. Es decir, al declarar una variable con un tipo de datos este debe corresponderse y al almacenarse ocupará la cantidad correcta de cada uno de estos.

Propiedades

Los datos tienen un tipo determinado sobre el cual son definidos en su creación. Es decir, si como dato se quiere un número entero entonces esta cualidad será propia del dato.
Otorgan un valor a las variables, registros, etc…
Los datos pueden ser cualitativos o cuantitativos. No todos indican valores numéricos.
Características

Permiten que las variables o los campos puedan tomar un tipo de valor definido. Gracias a los datos es posible declarar una variable o un campo de un tipo determinado de dato.
Gracias a los datos es posible la creación de información.
Entorno

El entorno de los datos es muy amplio, en general cualquier campo que se valga de la matemática como recurso utiliza datos para sus cálculos.

Ejemplo

El valor declarado de una variable. Por ejemplo, en la declaración int x = 2; 2 es un dato, es decir un número entero (2).
INFORMACIÓN
En su perspectiva más sencilla, la información es un conjunto de datos. En virtud de poder ser llamado información, este conjunto de datos debe estar organizado de alguna manera y dicha organización debe otorgarle algún sentido.  

            Propiedades

Los datos de la información deben estar organizados.
La información da sentido a la realidad.
Permite definir cualquier aspecto de cualquier área.
Características

La información debe poder ser comprendida, en virtud de que esto pasé se organizan los datos que lo componen.
Es la base de todo conocimiento, desarrollo, invento, sistema. No se puede desarrollar un sistema sin tener información sobre el mismo.
La información no es propia de un área del saber, pues, al igual que los sistemas, esta puede pertenecer a absolutamente cualquier área.
Debe ser expuesta para comprobar su existencia y veracidad.
Entorno

El entorno de la información es cualquier pieza que otorgue un conocimiento con sentido. Por lo tanto, su entorno es cualquier área de la realidad que pueda ser definida y organizada en virtud de otorgarle un sentido.

Ejemplo

Un ejemplo de información sería una definición de un diccionario sobre un determinado tema. Así pues, no sería información saber que existe la palabra “Arrebol”, pero si es información saber que “Arrebol se define como arrebol al color rojizo de las nubes”.

DIFERENCIAS ENTRE PC, DESKTOP Y WORKSTATION
Estos son términos acuñados a lo largo de la historia de la informática para clasificar a las computadoras según el trabajo que realizaban y los usuarios, fines y lugares para los que estaban diseñados.

            Es importante destacar que hoy en día las computadoras tienen tanto poder de procesamiento que distinguir entre una y otras es casi una cuestión de forma y especificidad más no de poder.

            En virtud de abordar estos conceptos, al realizar este trabajo se consideró que lo mejor era colocarlos como 3 conceptos sencillamente. Reducidos para mantener su simplicidad y su entendimiento puesto a primera vista pueden parecer un tanto confusos de diferenciar.

PC

            La PC es la computadora persona, de uso en casa. No son realmente cómodas en forma y ocupan una cantidad de espacio considerable. Suelen ser de tamaño mini tower o tower, que corresponde al tamaño mini itx/atx/full atx de las tarjetas madre. Las PC son las de uso en casa y en la cantidad de conocimiento para utilizarlas en sus funciones más básicas (como navegar en internet) no suele ser muy elevado. Estos son los antiguamente llamados “clones”, por lo general.

           

DESKTOP

            Un desktop en una PC que está diseñada para ir explícitamente sobre una mesa. Es casi completamente modular, y busca ocupar la menor cantidad de espacio posible. Tienen una arquitectura para ser ubicadas de forma vertical y horizontal y por lo general suelen ir con el monitor encima. Ocupan una cantidad pequeña de espacio además de que suelen ser parte de una línea de productos de una empresa como Hp, Dell, etc...

           

 WORKSTATION

            Es una computadora con fines de trabajo, principalmente. Esto implica que tienen una gran cantidad de poder de procesamiento y por lo general están construidas para un fin especifico. Los mejores ejemplos de estas son las computadoras hechas para trabajos de diseño: Modulares, ocupan poco espacio con pantallas grandes y con una cantidad de poder de procesamiento gráfico muy altas.

APPLIANCE
Un appliance es un computador (incluido el software) que es diseñado y creado para cumplir con una función en específico. Es decir, es una máquina preconfigurada antes de ser entregada al cliente para que cumpla con una función en específico solamente. Para lograr esto el producto debe tener integrado hardware y software además de poder ofrecer al cliente un servicio de soporto posterior a la entrega.

Por lo general el software de estos productos no suele ser compatible con ningún otro software lo cual reduce en buena medida holgura para el cliente a la hora de necesitar hacer algún cambio o alguna nueva implementación. Por lo tanto, suele suceder que un appliance cumple una sola función que no cambiará con el tiempo.

Propiedades

Son creados para cumplir tareas específicas.
Permiten restringir el uso de un dispositivo.
No pueden ser mejorados a futuro.
Las compañías creadoras usualmente deben ofrecer un buen soporte debido a lo restrictivo del appliance en sí.
Existen appliances de:
Almacenamiento
Red
Respaldo
Firewall y seguridad de la red
Anti-Spam
Características

Permiten restringir el uso que le dan los usuarios al dispositivo.
Al estar restringidos en uso, estos dispositivos son más sencillo de administrar y controlar.
Los appliances no son compatibles con diferentes softwares, en efecto, su propio software es parte del dispositivo y viene incluido con la compra.
Entorno

El entorno de las appliance es de la necesidad de un equipo dedicado a una determinada tarea, por lo general, muchos entornos de la vida real necesitan equipos que se encarguen de esto.

Ejemplo

Un ejemplo común de los appliance son las consolas de videojuegos.

OTRO CONJUNTO DE CONCEPTOS DEBES SELECCIONAR

  
Variables: Las variables son un tipo de datos que estos pueden tomar varios valores estos se clasifican de la siguiente manera; texto, imagen, vídeo, imagen, sonidos, etc. También estas son espacios de las memorias que estas se encuentran reservado en memorias y su función es almacenar valores diferentes durante la ejecución de algún programa y estos son más que todos utilizados en programación para dar una función específica en un programa. Estas son la mínima expresión de almacenamiento o la mínima unidad de base de datos.

 

Sistemas Blade: Es un proceso de datos que están diseñados para específicamente ahorra espacio reducir el consumo de energía y simplificar la explotación, estos están compuestos de un chasis o de una carcasa que estos pueden albergar múltiples servidores. Estos servidores cuentan con grandes ventajas a lado de los servidores normales uno de ellos es hablando de tema de espacio donde podrían estar 16 servidores normales con Blade solo serían necesario de 4, También se pueden quitar y poner servidores sin la necesidad de detener los demás servidores.

Ejemplo: En este caso para una empresa sería más útil poner servidores Blade al lado de los servidores comunes, ya que, estos brindan menos consumo de energía, diseñados para aprovechar espacios, cuentan con circuitos integrados, etc.

  

 Appliance: Es una pila de aplicaciones que este contienen sistemas operativos, aplicaciones con funciones específicas, entre otros; en este caso en vez de pedir a un cliente que instale el software appliance se encarga de que todas las aplicaciones ya estén instaladas. Ya con esto el proveedor configura distribuye el software en appliance a cada cliente, esto cuentan con grandes características una de ellas es que cuando el proveedor que le quiere vender al cliente su software este deberá instalarlo y configura con las especiaciones del proveedor.

 

Workstation: Estas son computadoras de alta gama y que cuentan con un hardware altamente potente y están diseñadas para el procesamiento de demanda y de mayor potencia, se especializan más que todo en las tareas científicas que estas exigen un gran calculo y también depende de gráficos para así procesar las tareas más rápidas. Una característica a lado de las computadoras comunes es que la Workstation tiene mayor rendimiento, en memoria, gráficos, entre otros; existen varias computadoras de Workstation y se clasifican de la siguiente manera: 1) Supercomputadora, 2) Mainframe, 3) Computadora de escritorio 4) Computadoras móviles y portátiles.

Ejemplo: Una computadora común está diseñado para ser ciertas tareas de uso común y las Workstation están diseñadas para hacer tareas complejas y que estas cuenten con mucho proceso de cálculo y demás.

Campo:  Es una unidad de almacenamiento de un dato particular y estas tienen como función clasificar informaciones de forma ordenada, estas se pueden visualizar en Excel o en una hoja de cálculo. Estos son más que todos utilizados para realizar cálculos dentro de Excel o almacenar un conjunto de datos (Nombre, cedula, número de teléfono, etc.) Una característica es que existen más 15 tipos formatos para un campo y que los campos se pueden imaginar como si fueran columnas.

Ejemplo: Cuando nosotros hacemos la tabla de “Autos” nuestros campos podrían ser: modelo de auto, tipo de auto, color de auto, serial de auto, etc.

 

 

Registro:  Son un grupo de campos que estos representan un objeto de datos únicos que están estructurados en una tabla, en base de datos estos se utilizan de forma de columnas y filas, cada una representan un conjunto de datos. Unas características de esto es que nos sirve para el almacenamiento de datos y cuando se requieran de una búsqueda se encuentre todo el registro relacionado a eso y también estos tan vinculadas para consignar determinadas informaciones a un soporte.

Ejemplo: Al nosotros crear una tabla de teléfono con algunos campos será necesario de rellenar los registros para el almacenamiento de datos y cuando se requieran de estos ya estén registrados.

 Desktop: Es un ordenador de sobre mesa o equipo de mesa horizontal que están más optimizados para hacer tareas de más sencillas las que un usuario normal y que están fabricadas para hacer instaladas en una ubicación fija, a diferencias de las laptops es que estas pueden ser trasladas a cualquier lugar y las desktops tiene un lugar fijo. Una característica es que las desktops son utilizadas comúnmente en las oficinas y también estas tienen que contar estos componentes para su funcionamiento: Teclado, mouse y monitor. 

Tabla: Es el modelado de datos donde se guardan los datos registrados en un programa, se puede decir que las tablas son vista general de una hoja calculo y esto compone lo siguiente: campo y registro. Existen varios tipos de tablas los cuales son los siguientes: Base, vista, instantáneo y temporales y también con las tablas se organizan arreglos de columnas y filas.

Image result for tabla base de datos definicion 

Ejemplo: Supongamos que tengamos unas tablas que contengan los empleados de la UNE, en este caso se pueden estructurar con filas o con columnas los datos de: nombre, apellido, cédulas, número de teléfono, etc. 

Validación: Es un proceso de datos que cuya función es asegurar que los datos que se entregan estén limpios y claro a los programas, también garantizan que los datos funcionen y cumplan con los requisitorios requeridos. Una característica de esto es sin esto no es esencial que un programa corra correctamente o cuente con algún error y existen varios tipos de validación lo cuales: validación de código, tipos de datos, rango de datos, entre otros.

Image result for validacion base de datos definicion 

Ejemplo: Al tener nosotros un formulario de registro, el usuario al completar todos los campos de registro habrá un botón de validación confirmando que todos los datos estén correctos u otros campos de registro se pueden aplicar validaciones. 

Normalización de base de datos: Este es un proceso en base datos que este organiza todos los datos y aplicar ciertas reglas a las relaciones obtenidas y esto tiene como objetivo lo siguiente: minimizar la redundancia de datos, disminuir problemas de actualizaciones y proteger la integridad de datos. Una característica es que la normalización de base de datos uno de sus objetivos es simplificar las dependencias entre las columnas de una tabla.

Image result for tabla base de datos definicion 

 

Modelado de base de datos: Son una manera de estructurar y ordenar los datos para que estos puedan ser utilizados en base de datos, es este caso lo que hace el modelado de datos es dar una estética de paquete más limpio y más presentable al momento de presentarlo en una base de datos y también es utilizado para ver las relaciones con diferentes tablas. Unas características es que se usa mucho este método para la combinación de sistemas de gestión de datos y también 3 tipos de modelos de datos los cuales son: modelos de datos conceptuales, modelos de datos lógicos y modelos de datos físicos.

Ejemplo: Se tiene 2 tablas de datos una de ellas tiene “Datos de empleados” y el otro “cargo cliente” este caso para relacionar una con la otra lo que hace es en la primera tabla “Código cargo” y en la segunda “id_cargo” se relacionan entre si y luego de eso se puede visualizar la relación y unos cuadros bien estructurados.

Image result for modelado de base de datos definicion 

 Sistemas: Son una agrupación de elementos que estos se relacionan entre sí y que funcionan como un todo, los elementos que componen pueden ser variados, esto puede ser sistema solar, sistema operativo, entre otros; existen varios sistemas lo cuales estos tienen definiciones muy diferentes, en computación existen los “sistemas informáticos” lo cuales estos estos un conjunto de datos ordenados conforme a una serie de instrucciones o algoritmos.

Image result for sistemas de base de datos definicion  

 Sistemas operativos: Los sistemas operativos son los programas que esto están encargados de administrar los recursos de sistemas informático y permitiendo la comunicación entre el computador y el usuario. Los sistemas operativos gestionan el intercambio de memoria entre múltiples aplicaciones para su funcionamiento, los sistemas operativos están encargados de controlar todos los periféricos de una computadora. Existen varios tipos de sistemas operativos lo cuales se definirán a continuación:

Mac: Estos son un sistema operativo creado de Apple, representan el 9,5 % del mercado, ya que, su sistema operativo es más caro que el de Microsoft y sus computadoras son mucho más caras y cuentan con sistemas operativos dedicados a servidores.

 

 

Windows: Es un sistema operativo creado por Windows en los años 80, en la mayor computadoras de mundo cuentan con sistemas operativos Windows convirtiéndolo en el sistema operativo más vendido del mundo, también te ofrecen diferentes versiones que se adapten mejor a tu computadora y cuentan con sistemas operativos dedicados a servidores.

 

Linux: Es un sistema operativo de código abierto, lo que significa que este sistema operativo puede ser modificado por cualquier y distribuirlo alrededor del mundo en cambio Windows y Mac ellos solo pueden modificar el sistema operativo, una gran ventaja de este sistema operativo es que es totalmente gratis. Actualmente Linux cuenta con el 2% del mercado de sistemas operativos y son muy utilizados para servidores.

 

 

 Relaciones entre tablas: Son las asociaciones que existen entre tablas, es más que todo utilizado para visualizar la relación que tiene la tabla con la otra y que se vea visualmente agradable para el cliente. Existen varios tipos de relaciones de tablas los cuales son:

Unívoca: En este caso la tabla solo puede tener un solo registro en cada lado de la relación y estas relaciones están impuestas por las empresariales y que este no fluye con la naturalidad de los datos.

 Uno a varios: Estas tablas solo tienen claves primarias que solo contienen un solo registre que no se relaciona con ninguno o varios registros de la tabla relacionada.

Varios o varios: La relación de la tabla con este tipo puede ser relacionadas con varios registros en la otra tabla, para esto se requieren de una tercera tabla que se debe denominar como enlace o asociación.

Image result for relaciones entre tablas de base de datos definicion 

 Datos e Información:

 

Datos	Información
Estos son hechos que describen sucesos y entidades, en este caso describir una información más concreta sobre al hecho, elementos, etc.; que estos permitan a la hora de estudiar estos ser analizados y conocer más el tema que se está buscando. En el caso de informática un dato es una cifra o palabra que este suministra dentro de la computadora como entrada.	Son un grupo de datos que estos ya están supervisados y ordenados que cuyo objetivo es crear un mensaje basado en algún fenómeno para un determinado público o un público general, para nosotros elaborar cierto documento de trabajo sobre un tema específico es necesario unas series de información como se comentó anteriormente.
-Los procesamientos de los datos es lo que proporciona la información.-Los datos pueden consistir en números, estadística, resultados, o algunas proporciones descriptivas.	-Una vez procesados los datos, se agrupan y se crea un documento con el fin de documentar un hecho.-Estos tienen un resultado de relevancia, contexto o propósito.
Ejemplo: Recolectamos los datos de un usuario llamado “Juan” en ellos recolectara lo siguiente: edad 28, salario 2.400$, apellido Gonzales y cedula 9.557.213	Ejemplo: Una vez visto el ejemplo anterior ahora lo que la información es recolectar los datos y luego ordenarlos de la siguiente manera:Nombre: JuanEdad: 28Salario: 2.400$Apellido: GonzalesCedula: 9.557.213
[1] Servidores: Esto son una aplicación que tiene con función atender a las peticiones del cliente y este que, devuelta una respuesta, puede ejecutar una o varias funciones. Estas son utilizadas más que todo en computación para cumplir varias funciones como lo puede ser: almacenar datos, establecer función de páginas webs, entre otras….

[2] Mainframe: Estos son unos grandes ordenadores que son capaces de procesamientos de datos muy complejos, este cuenta con una alta velocidad de ejecución de tareas y es más que todo utilizados en grandes empresas.

[3] Consignar: Se puede definir como cumplir las obligaciones para cubrir una determinada obligación .

[4] Esencial: Esto se puede definir como que es algo muy importante y necesario, de tal forma que sin eso no se cumplir una determinada función

 

