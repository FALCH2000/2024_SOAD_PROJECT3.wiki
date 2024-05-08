## Costos asociados a Google Cloud ##

Se utilizó la **calculadora de costos de Google Cloud**, en la cual se ingresaron los recursos utilizados en el proyecto. Se consideró lo siguiente:

* 10 Google Cloud Functions
  - 1. ampliar-disponibilidad-reservas 
  - 
  - 
  - 

el uso de tres Google Cloud Functions; una para cada feature de la página del restaurante. En el caso del FrontEnd no se utilizó una Cloud Function, sino Github Actions. Por ende, no se incluye en el presupuesto.

En cada Cloud Function se estimó un uso máximo de _500 mil personas por mes_ y un _tiempo de respuesta de 500 ms por petición_. Estos valores permiten preveer una alza en el uso de la página del restaurante y, al mismo tiempo, mantienen los costos en un precio bajo.

Lo anterior resultó en un costo estimado de $1.15 USD por cada Cloud Function y un costo final para todo el proyecto de $3.45 USD por mes.

A continuación, se presentan imágenes con el detalle de costo estimado para cada Cloud Function.

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/85376454/23a925ab-cea7-46e7-9035-295ff4963629)

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/85376454/122978c1-57b2-42c3-8965-8ca7038802db)

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/85376454/ed878a1a-6648-44be-8dcf-90dc1364b18f)

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/85376454/88a92a3d-f10c-4c91-8534-5d4e165159f6)

La información anterior se encuentra en el siguiente link: https://cloud.google.com/products/calculator/estimate-preview/3e25a266-555f-4275-b4d4-3a97d90b8879?hl=es_419 

## Costos asociados a Github Actions 

Para el despliegue del FrontEnd se utilizó Github Actions, lo cual se puede utilizar adquiriendo Github PRO. Esto tiene un costo de $4.67 USD al mes. Esto se suma a los precios mencionados en el apartado anterior.

## Costos finales

En total, este proyecto necesita $7.15 USD mensuales. 

## Optimización de costos

A modo de recomendación, resulta más conveniente desplegar el FrontEnd en una Cloud Function de Google, pues el costo total del proyecto sería de $4.60 USD. 
