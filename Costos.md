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

La información anterior se encuentra en el siguiente link: https://cloud.google.com/products/calculator?hl=es&dl=CiQ4YWY4YmZiZi02ZTY4LTRiMWMtYmY0MS01MzYxYmUzNThjMzIQExokMEI1REM5NDYtMjA0Ny00MkRGLTkwMTMtQzNCN0Y1QTgwNDRB

## Costos asociados a Github Actions 

Para el despliegue del FrontEnd se utilizó Github Actions, lo cual se puede utilizar adquiriendo Github PRO. Esto tiene un costo de $4.67 USD al mes. Esto se suma a los precios mencionados en el apartado anterior.

## Costos finales

En total, este proyecto necesita ... USD mensuales. 

## Optimización de costos

A modo de recomendación ...
