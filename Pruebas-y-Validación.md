Esta sección detalla las pruebas realizadas para el desarrollo del proyecto. Existen 3 módulos que se revisaron mediante pruebas. Estas corresponden a los micro-servicios. Gestor de recomendaciones, reservas y retroalimentación.

# Pruebas Unitarias
## Gestor de recomendaciones:
Se realiza una prueba unitaria con pytest consultando las funciones de forma individual con datos inventados.  Se puede ver un ejemplo en la siguiente imagen:
![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/8235ff23-e277-4bbb-85b2-13e3783a916f)


## Gestor de Reservas:
Se realiza una prueba unitaria con pytest consultando las funciones de forma individual con datos inventados.  Se puede ver un ejemplo en la siguiente imagen:

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/5d1a04eb-57bb-4cf2-a587-46f178fe4f2a)

## Gestor de Retroalimentación:
Se realiza una prueba unitaria con pytest consultando las funciones de forma individual con datos inventados.  Se puede ver un ejemplo en la siguiente imagen:
![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/9f4c2815-7805-47d3-8845-b592bd25b203)


# Pruebas de integración
Para integrar los módulos a “producción” estos debían pasar por todas las pruebas que traían, de forma que git workflow mostrará que aprobaron las pruebas. Junto a esto, se realizaron pruebas desde python llamando a la API directamente mediante HTTP.

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/3f60e11d-d80d-4770-8860-250f7185db55)

# Pruebas de carga
Se realizaron varias peticiones al servicio, dentro de los logs de Google se encuentran las estadísticas de cada una. Con esto se logran sacar ciertas estadísticas. Esto se puede ver en la siguiente imagen.

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT2/assets/5053572/dc1996cb-f90c-4315-8716-9ccb8a345f27)

Esto trae números importantes como cuánto tiempo tardó en ejecutar el request, cuantos datos mando y el tipo de resultado.Con esto podemos sacar datos como el tiempo promedio de la función.


