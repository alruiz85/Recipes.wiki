Welcome to the Recipes wiki!

Recipes es un buscador de recetas para Android que utiliza que la API pública de RecipePuppy.
[Link](http://www.recipepuppy.com/about/api/)

Este proyecto utiliza una arquitectura limpia (clean architecture), en la que el código se divide en tres capas:
* Presentation: Aquí se encuentran las vistas y todo lo relacionado con su funcionamiento. Este código utiliza el patrón de diseño MVP.
* Domain: Funciona de nexo entre la capa de presentación y la de data. Aquí se encuentra el modelo de la aplicación y los interactors.
* Data: Aquí se obtienen todos los datos que necesita la aplicación para funcionar.

Las principales ventajas de utilizar esta arquitectura es que nuestro código se vuelve mas testeable, flexible y escalable. Además la capa de presentación es capaz de abstraerse y mostrar información independiente de su fuente (base de datos local, remota, internet...)

