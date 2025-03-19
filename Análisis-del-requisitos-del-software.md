## Análisis de requisitos del Software
Para cubrir el requisito descrito en el [apartado anterior](Introducción) se va a desarrollar un servicio web que se encargará de gestionar los elementos audiovisuales, tanto de exponerlos a Internet como de gestionar los elementos que ofrece el servicio.

## Requisitos

Tras realizar el análisis pertinente he sacado una serie de requisitos que he clasificado en requisitos funcionales y no funcionales que deberá cumplir el servicio web para poder ofrecer un servicio mínimo. Estos son:

### Requisitos funcionales

Los requisitos funcionales son los que afecta directamente al usuario, por ejemplo la capacidad de descargar un elemento, o subir un elemento, iniciar sesión. Son requisitos donde el usuario tiene una interacción directa con el software por lo que se clasificarán diferente a los no funcionales.

#### Sistema de usuarios 
Para tener un mínimo de control sobre quién sube los elementos audiovisuales se deberá de tener un sistema de usuarios donde obligue a darse de alta en él para poder subir los elementos únicamente, para obtenerlos puede hacerlo sin tener cuenta ninguna.

De los usuarios por ahora necesitamos guardar el correo electrónico, el nombre de usuario, la contraseña, si tiene permitido subir elementos, si ha validado la cuenta y una imagen de usuario.

La validación de cuentas se realizará por correo electrónico pero no es algo que sea necesario para el funcionamiento básico del servicio por lo que no es prioritario y se realizará si sobra tiempo.

Los usuarios podrán modificar su perfil excepto su nombre de usuario (ya que es único en todo el sistema) y dos usuarios distintos no podrán utilizar el mismo correo electrónico.

#### Búsqueda de elementos audiovisuales
Para ayudar al usuario a encontrar entre todos los elementos que el servicio ofrecerá se incorporará una funcionalidad de búsqueda que permita encontrar los elementos de la forma más sencilla.

Se podrá realizar la búsqueda por palabras claves y por autor de los elementos. Es decir, podremos buscar a un usuario en específico y ver los elementos que ha subido este.

La búsqueda también deberá permitir filtrar los elementos para mostrar al usuario algo más específico, entre los parámetros para filtrar está:
* Tipo de elemento: Se podrá filtrar los elementos para que muestre por ejemplo únicamente imágenes.


#### Descargar elementos audiovisuales

Para descargar los elementos se proporcionará al usuario dos métodos para ellos:
* Descargar un elemento específico cada vez que lo necesite, como se haría toda la vida.
* Crear un paquete temporal de elementos donde una vez lo tiene preparado, permita descargar de una sola vez todos los que busca

#### Gestionar los elementos audiovisuales

El objetivo de esto es ofrecer a los usuarios del servicio una forma sencilla de gestionar los elementos que estos suban a la biblioteca, permitiendo subir los elementos, borrarlos y ocultarlos.

#### Interfaz web para gestión de recursos

Se ofrecerá al usuario una interfaz web que permita realizar todo los requisitos anteriores de la forma mas sencilla e intuitiva.

Las pantallas que ofrecerá la interfaz web son las siguientes: 
* Pantalla inicial.
* Pantalla de resultados de búsqueda.
* Pantalla de detalles del elemento específico.
* Pantalla de inicio / registro de usuario.
* Pantalla de perfil del usuario.
* Pantalla de subida de elementos audiovisuales.
* Pantalla de gestión de elementos audiovisuales.

En el apartado de Diseño de interfaz se mostrará el como se ven las pantallas, incluyendo la disposición base de los elementos.

### Requisitos no funcionales

Los requisitos no funcionales es lo contrario a los funcionales, son requisitos del software donde el usuario no tiene interacción directa con el servicio, por ejemplo las copias de seguridad de los elementos, donde guarda los elementos, la clasificación interna de estos (tipo de elementos).

#### Diferenciar entre los diferentes elementos audiovisuales

#### Empaquetar la aplicación en un contenedor

#### Guardar los elementos en la red

#### Copias de seguridad de los elementos

#### API para su implementación en software externo

### Tecnologías usadas