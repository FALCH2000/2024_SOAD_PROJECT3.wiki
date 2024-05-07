Tal como se mencionó en la arquitectura, existen distintos micro-servicios para la aplicación. Los servicios relacionados serían: el restaurante interactivo, que corresponde a la aplicación visual del cliente. El gestor de recomendaciones, encargado de recomendar al usuario un menú según una o dos selecciones del menú. El gestor de reservaciones, encargado de mantener el orden y control de las reservaciones en el restaurante.Finalmente, el gestor de retroalimentación, encargado de generar un texto basándonos en el sentimiento del usuario. Como forman una parte tan integral de la aplicación se describe que necesita como utilizarlos y qué podemos esperar en el retorno.

# Estructura de Salida
Las estructuras de salida se estandarizaron hasta cierto punto, pues cada cloud function debe devolver datos distintos, pero se estructuran de la misma forma. Esto hace referencia a que todas las cloud functions devuelve un Json con el siguiente formato. 

    "status_code": #numero,
    "message": #texto,
    "data": #datos

El valor de data es susceptible a cambios dependiendo del tipo de solicitud y a cual cloud function. Esto se verá a mayor detalle en la siguiente sección.
# Cloud Functions
## Gestor de recomendaciones
En la siguiente imagen se puede visualizar como es la estructura que se envía al API en el método GET, así como la estructura del resultado que se obtendría por parte del API. 


![image](https://github.com/Heutlett/2024_SOAD_PROJECT1/assets/48971793/42627dd8-12ba-45af-b71d-15e3b8204c51)

### Parámetros
Como se puede observar, la consulta de las comidas que se desea realizar se va a hacer mediante el query del endpoint, los parámetros que se utilizan son los siguientes:
#### Parámetros Requeridos
* SourceType: acepta únicamente alguno de los valores **AI, Local o Dynamic**. Es el tipo de fuente de recomendación que se desea obtener.
* MealName1: es el alimento para la recomendación.
* CourseType1: acepta únicamente alguno de los valores **MainCourse, Drink o Dessert**. Es el tipo de recomendación que se desea obtener.
#### Parámetros Opcionales
* MealName2: es el alimento para la recomendación.
* CourseType2: acepta únicamente alguno de los valores **MainCourse, Drink o Dessert**. Es el tipo de recomendación que se desea obtener.

### Resultado
El resultado retornado viene en una estructura como la siguiente: 

    "data": {
        "RecommendenMeals": [
            {
                "Name":"string",
                "CourseType":"string"
            }
         ]
     },
    "success": bool
    "message": string

## Gestor de reservaciones
### GET
Esta solicitud devuelve los datos de disponibilidad del restaurante.
#### Entrada
La entrada está vacía.
	
#### Salidas
Ejemplo:

    "status_code": 200,
    "message": "OK",
    "data": {
    "disponibilidad": [
        {
            "dia": "2024-04-07",
            "horas": [
                {
                    "hora": "10:00",
                    "mesas": {
                        "1": true,
                        "2": true,
                        "3": true,
                        "4": true,
                        "5": true,
                        "6": true,
                        "7": true,
                        "8": true,
                        "9": true,
                        "10": true
                    }
                }
	        ]
       }
    ]


### POST
Esta solicitud crea una reservación en el restaurante.
#### Entrada
La entrada del gestor viene dado por un Json con el siguiente formato:


    "nombre": String,
    "cedula": String,
    "dia": Date String in “YYYY-MM-DD”,
    "hora": Time String  in “HH:MM”, HH in 24 hour format.
    "mesa": String, must be numerical


Un ejemplo:

    "nombre": "Juan",
    "cedula": "118670690",
    "dia": "2024-04-07",
    "hora": "12:00",
    "mesa": "8"


#### Salidas
Esta solicitud tiene 4 posibles respuestas.
1. Codigo 200:

Este código nos indica que todo se ejecutó correctamente. 

    "status_code": 200,
    "message": "OK",
    "data": {
        "nombre": nombre,
        "cedula": cedula,
        "dia": dia,
        "hora": hora,
        "mesa": str(mesa),
        "id_reservacion": id_reservacion
    }


Un ejemplo:

    "status_code": 200,
    "message": "OK",
    "data": {
        "nombre": “Juan”,
        "cedula": “118670690”,
        "dia": 2024-04-07",
        "hora": "12:00",
        "mesa": “8”,
        "id_reservacion": 1
    }


2. Codigo 400:

Este código nos indica que la reserva no es válida.

    "status_code": 400,
    "message": "Error: Mesa no disponible.",
     "data": ""

## Gestor de retroalimentación
Este Cloud Function está basado en una API HTTP, del cual solo contiene un tipo de solicitud definida, Get. 
### GET
Esta solicitud devuelve una respuesta basada en el sentimiento del texto de entrada. 
#### Entrada
La entrada del gestor viene dado por un Json con el siguiente formato:

    "texto": #texto

Un ejemplo:

    "texto": "I'm so happy!"

#### Salidas
Esta solicitud tiene 4 posibles respuestas.
1. Codigo 200:

Este código nos indica que todo se ejecutó correctamente. 

    "status_code": 200,
    "message": "OK",
    "data": String

Un ejemplo:

    "status_code": 200,
    "message": "OK",
    "data": "I understand. Thank you for sharing."

2. Codigo 400:

Este código nos indica que la entrada no es válida. Existen 2 casos, el texto de entrada tiene una longitud menor a 5 o no se logró encontrar un texto de entrada. 

    "status_code": 400,
    "message": "Bad Request",
    "data": String

Ejemplos:
    
    1. Texto de entrada tiene una longitud menor a 5
    "status_code": 400,
    "message": "Bad Request",
    "data": "Texto debe tener al menos 5 caracteres"

    2. No se logró encontrar un texto de entrada
    "status_code": 400,
    "message": "Bad Request",
    "data": "Texto no encontrado"

3. Codigo 404

Este código nos indica que el tipo de solicitud no existe.

    "status_code": 404,
    "message": "Not Found",
    "data": String

Ejemplo:

    "status_code": 404,
    "message": "Not Found",
    "data": "Ruta no encontrada"
