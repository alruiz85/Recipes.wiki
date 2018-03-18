Recipes es un buscador de recetas para Android que utiliza la API pública de RecipePuppy.
[Link](http://www.recipepuppy.com/about/api/)

## Arquitectura

Este proyecto utiliza una arquitectura clean, en la que el código se divide en tres capas:
* Presentation: Aquí se encuentran las vistas y todo lo relacionado con su funcionamiento. Este código utiliza el patrón de diseño MVP.
* Domain: Funciona de nexo entre la capa de presentación y la de data. Aquí se encuentra el modelo de la aplicación y los interactors.
* Data: Aquí se obtienen todos los datos que necesita la aplicación para funcionar.

Las principales ventajas de utilizar esta arquitectura es que nuestro código se vuelve mas testeable, flexible y escalable. Además la capa de presentación es capaz de abstraerse y mostrar información independiente de su fuente (base de datos local, remota, internet...)

## Librerías utilizadas

* Log: Timber. Pequeña librería de Log que añade algunas funciones extras.
* Dagger2: Inyección de dependencias. 
* Butterknife: Inyección de vistas.
* Retrofit: Cliente HTTP para consumo de servicios web.
* GSON: Librería para convertir JSON en su equivalente en un objeto JAVA.
* Glide: Permite la carga de imágenes de una manera eficiente, además de integrar funcionalidades de caché. 

## Funcionalidades implementadas
* Búsqueda de recetas.
* Actualización de recetas al añadir o eliminar un carácter.
* Paginación, si la búsqueda devuelve mas de una página, éstas se van a añadiendo a la lista mientras se hace scroll.

## Capturas de pantalla
![Android](http://i67.tinypic.com/syqftg.png)
