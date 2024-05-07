# Descripción de la arquitectura

Para la ejecución de esta aplicación se implementó una arquitectura basada en servicios, donde la aplicación que interactúa con el cliente o usuario depende de 3 micro-servicios, un gestor de reservaciones, un gestor de recomendaciones para un menú y un gestor de sentimiento del usuario. Esto se puede ver mejor en el diagrama de contexto, donde se puede ver como cada uno de estos interactúan entre sí. Cada Micro-servicio se encarga de una funcionalidad específica de la aplicación de forma que no se comunican entre ellas directamente. Esto se puede ver mejor en los diagramas de contenedores, ya que, tal y como muestran solo se comunican con la aplicación central nuestra. Junto a esto, se debe destacar que al ser micro-servicios es fácil escalar el sistema. Por ejemplo si hubieran muchos feedbacks de forma que saturan al gestor de retroalimentación, se puede crear otro gestor y dividir la carga entre ellos sin afectar los otros 2 micro-servicios. Las solicitudes entre servicios son mediante HTTP y Json.

## Diagrama de contexto
El siguiente diagrama nos da una visión general del sistema y cómo interactúan sus partes. El flujo del sistema es el siguiente, el usuario ingresara a la página web del restaurante, y solicitara ya sea una reservación, recomendación de menú o nos dará retroalimentación. La página envía una solicitud al gestor correspondiente y estos generan una respuesta acorde. 
![Soa-Proyecto2-Diagrama-Contexto](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/571048b4-285f-4b7a-b0c4-1a43408e3c9e)


## Diagramas de contenedores
Los siguientes diagramas nos dan una visión general de las partes que componen la aplicación y cómo interactúan entre sí.

### Interactive Menu
Este Diagrama corresponde a la aplicación restaurante interactivo que usará el usuario para interactuar con las distintas funcionalidades. Se puede ver que el usuario inicia el proceso solicitando algo, después la página web llama al gestor correspondiente y espera el resultado para mostrarlo en pantalla.  Se debe mencionar que se obvió la necesidad de un backend dedicado por la restricción de tiempo trabajable con la que el grupo mantenía. Las solicitudes entre servicios son mediante HTTP y Json.
![Soa-Proyecto2-Diagrama-Contenedores-Interactive-Menu-APP](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/52a1baef-fbe5-4680-9e6d-9ff3dc622e1d)

### Menu Advisor
Este Diagrama corresponde al micro-servicio encargado de las recomendaciones del menú. Tal y como se puede ver, para que este servicio inicialice la página web necesita haber generado una solicitud. Esta solicitud pasa por los distintos módulos hasta que se puede generar una recomendación del menú. Se devuelve un menú completo usando HTTP y Json. En el caso de este módulo se decidió utilizar un wrapper para que la funcionalidad ya creada en el proyecto pasado funcionara en Google Cloud functions sin tener que reescribir el código. 
![Soa-Proyecto2-Diagrama-Contenedores-Menu-Advisor](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/89123615-81b9-4441-b705-72c0bdf66aef)

#### Restricciones
Se debe mencionar que el sistema de recomendaciones de platillos adviser trae un menú corto y escrito en piedra. Lo que significa que no acepta cualquier tipo de comida. En la siguiente sección se encuentra una lista con las comidas disponibles.

1. Martini
1. Chocolate Cake
1. Tiramisu
1. Cheesecake
1. Chocolate Fondant
1. Apple Pie
1. Creme Brulee
1. Banoffee Pie
1. Panna Cotta
1. Key Lime Pie
1. Red Velvet Cake
1. Cannoli
1. Baklava
1. Pavlova
1. Cupcakes
1. Chocolate Mousse
1. Gelato
1. Creme Brulee
1. Tiramisu
1. Chocolate Cake
1. Apple Crisp
1. Peach Cobbler
1. Pizza Margarita
1. Spaghetti Carbonara
1. Lasagna
1. Chicken Alfredo
1. Beef Wellington
1. Burger
1. Risotto
1. Pad Thai
1. Tacos
1. Paella
1. Fish and Chips
1. Pho
1. Curry
1. Fajitas
1. Pasta Carbonara
1. Steak
1. Roast Chicken
1. Sushi
1. Hamburger
1. Mojito
1. Margarita
1. Cosmopolitan
1. Gin and Tonic
1. Piña Colada
1. Daiquiri
1. Tequila Sunrise
1. Bloody Mary
1. Mai Tai
1. Old Fashioned
1. White Russian
1. Long Island Iced Tea
1. Singapore Sling
1. Moscow Mule
1. Margarita
1. Gin and Tonic
1. Martini
1. Sangria
1. Negroni


### Booking Advisor
Este Diagrama corresponde al micro-servicio encargado de las reservaciones de los usuarios. Tal y como se puede ver, para que este servicio inicialice la página web necesita haber generado una solicitud. Esta solicitud pasa por los distintos módulos hasta que se puede generar una respuesta adecuada. El resultado se transmite usando HTTP y Json.
![Soa-Proyecto2-Diagrama-Contenedores-Booking-Advisor-Service](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/7b3a0332-8596-439b-9c0e-effc8fd6a5f1)

### Feedback Service
Este Diagrama corresponde al micro-servicio encargado de responder adecuadamente a la retroalimentación del cliente. Tal y como se puede ver, para que este servicio inicialice la página web necesita haber generado una solicitud. Esta solicitud pasa por los distintos módulos hasta que se puede generar una respuesta adecuada. El resultado se transmite usando HTTP y Json.
![Soa-Proyecto2-Diagrama-Contenedores-Feedback-Service (1)](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/67bfd3c0-561b-428f-9d0c-4c9f1619ffe6)


