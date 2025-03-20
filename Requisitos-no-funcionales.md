# Diferenciar entre los diferentes elementos audiovisuales
Los elementos aunque tendrán en común varias propiedades, es muy importante que los diferentes elementos tengan una clara diferencia dentro del software, con el fin de que una vez almacenados los diferentes elementos se sepan diferenciar los tipos sin tener que hacer nada complejo o que cargue mucho al sistema cuando se vayan a requerir estos.

# Empaquetar el servicio web en un contenedor
Se ha decidido que el servicio web sea empaquetada en un contenedor ligero, consiguiendo así portabilidad y la capacidad de desplegar diferentes instancias de esta de forma sencilla.

# Guardar los elementos en la red
Para almacenar los ficheros, tras barajar una serie de posibilidades, he optado usar la nube para guardar los ficheros que se van subiendo. Más específicamente he optado por las soluciones de almacenamiento de archivos, mas adelante explicaré cuál de todas las opciones disponible usaré y por qué.

# Copias de seguridad de los elementos
Como los problemas están a la orden del día, puede ocurrir que en cualquier momento por "x" o por "y" se pierda el contenido de la base de datos por lo que el servicio deberá de tener un sistema para que en caso de que ocurra esto, pueda restaurar los archivos y recuperar todos los que se pueda.

# API para su implementación en software externo
Llegados a este punto nuestro servicio web ya tiene diferentes funcionalidades pero nos olvidamos de que necesitamos acceder a estas de alguna forma.

Con el fin de que cualquier aplicación interesada en nuestro servicio pueda implementarlo dentro de esta, se proporcionará una API REST que permitirá interactuar con el servicio web.