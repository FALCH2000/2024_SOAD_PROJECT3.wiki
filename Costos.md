## Costos asociados a Google Cloud ##

Se utilizó la **calculadora de costos de Google Cloud**, en la cual se ingresaron los recursos utilizados en el proyecto. Se consideró lo siguiente:

***

### Google Cloud Functions

1. ampliar-disponibilidad-reservas 
2. crear-reserva
3. editar-reserva
4. eliminar-reserva
5. feedback-chatbot
6. obtener-calendario
7. obtener-menu
8. obtener-recomendacion 
9. obtener-reserva  
10. obtener-reservas
11. restablecer-password  

En cada Cloud Function se estimó un uso máximo de 500 mil personas por mes y un tiempo de respuesta de 500 ms por petición. Estos valores permiten preveer una alza en el uso de la página del restaurante y, al mismo tiempo, mantienen los costos en un precio bajo.

Lo anterior resultó en un costo estimado de $2,56 USD por cada Cloud Function y un costo final para todo el proyecto de $28,17 USD por mes, tomando en cuenta las once Cloud Functions implementadas.

A continuación, se presenta una imágen con el detalle del costo estimado para cada Cloud Function:

<img width="869" alt="cloud_functions_costs" src="https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/8a244f79-e16e-4b6c-9b06-0b5890eceeb6">

***

### Pub/Sub (Suscripciones)

1. crear-usuario
2. restablecer-password
3. restablecer-password-resultado
4. crear-reserva
5. crear-reserva-resultado
6. editar-reserva
7. editar-reserva-resultado
8. eliminar-reserva
9. eliminar-reserva-resultado

Para cada suscripción se estimó 2 GB como la cantidad de datos publicados diariamente y se configuraron 7 días de retención para los mensajes. Estos valores también permiten preveer una alza en el uso de la página del restaurante y, al mismo tiempo, mantienen los costos en un precio bajo.

Lo anterior resultó en un costo estimado de $24,87 USD por mes en total tomando en cuenta las 9 suscripciones.

A continuación, se presenta una imágen con el detalle del costo estimado para cada Cloud Function:

<img width="867" alt="pub_sub_costs" src="https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/c15bbc55-10f2-45ae-ab74-4b5921d1a278">

***

La información anterior se encuentra en el siguiente link: https://cloud.google.com/products/calculator?hl=es&dl=CiRjMGNiYmE0Mi0xMjM0LTRmZDYtYWNiOS0yYzFhYjgxNjYyNzAQDBokMThBRUFEOTAtMUExQi00MEUxLTk1NDgtN0RDQUQxNjY5MzZG

## Costos asociados a App Engine

Para el despliegue del FrontEnd se utilizó App Engine de Google Cloud. Esto tiene un costo de $43,23 USD al mes. Esto se suma a los precios mencionados en el apartado anterior.
![front](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/9a7f3dd0-a917-4dd6-88cb-127cf73555cb)

***

## Costos finales

En total, este proyecto necesita $96,27 USD mensuales. 

## Optimización de costos

El costo total mensual para mantener desplegados todos los servicios que componen el sistema es justificable y moderado, por lo que no se considera necesario realizar algún cambio para reducir los costos, sin embargo, continuación se mencionarán algunas mejoras posibles para reducir los costos en caso de ser necesario para un escenario dado en el que se requiera.

Revisando los costos asociados a Google Cloud y App Engine, así como los detalles de las funciones y suscripciones utilizadas, se pueden sugerir varias medidas. En primer lugar, es crucial evaluar la necesidad real de cada Cloud Function y suscripción, eliminando aquellas que no aporten un valor significativo. Además, ajustar la configuración de recursos, como reducir el tamaño de las instancias o disminuir la capacidad de almacenamiento, puede optimizar los costos sin comprometer la calidad del servicio. Optimizar el uso de Pub/Sub agrupando mensajes o reduciendo la frecuencia de publicación, y ajustar la retención de mensajes, también puede ayudar a ahorrar costos. Implementar políticas de escalado automático en Google Cloud Functions y App Engine y establecer un sistema de monitoreo continuo del uso de recursos son medidas adicionales que pueden contribuir a una gestión más eficiente de los costos, reduciendo significativamente los gastos mensuales del proyecto mientras se mantiene un alto nivel de rendimiento y disponibilidad de la infraestructura en Google Cloud.
