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

Lo anterior resultó en un costo estimado de $2.46 USD por cada Cloud Function y un costo final para todo el proyecto de $27.06 USD por mes, tomando en cuenta las once Cloud Functions implementadas.

A continuación, se presenta una imágen con el detalle del costo estimado para cada Cloud Function:

**_Insertar imagen_**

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

**_Insertar imagen_**

***

La información anterior se encuentra en el siguiente link:

## Costos asociados a Github Actions 

Para el despliegue del FrontEnd se utilizó Github Actions, lo cual se puede utilizar adquiriendo Github PRO. Esto tiene un costo de $4.67 USD al mes. Esto se suma a los precios mencionados en el apartado anterior.

## Costos finales

En total, este proyecto necesita $7.15 USD mensuales. 

## Optimización de costos

A modo de recomendación, resulta más conveniente desplegar el FrontEnd en una Cloud Function de Google, pues el costo total del proyecto sería de $4.60 USD. 
