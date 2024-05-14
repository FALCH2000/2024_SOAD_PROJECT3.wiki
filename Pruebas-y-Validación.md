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
Se realizaron 100 peticiones al servicio, dentro de los logs de Google se encuentran las estadísticas de cada una. Con esto se logran sacar ciertas estadísticas. Esto se puede ver en la siguiente imagen.

![1](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/1102fd89-9df6-4658-87ee-2187894a5fb0)
![2](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/3f8a3176-9793-4f90-ae5a-25c7e14a5257)
![3](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/ec934b12-ef39-415c-bb4a-418af30e86bc)

Esto trae números importantes como cuánto tiempo tardó en ejecutar el request, cuantos datos mando y el tipo de resultado. Con esto podemos sacar datos como el tiempo promedio de la función. A continuación se muestra una gráfica extraída la herramienta Explorador de métricas de Google Cloud, donde se puede observar que dentro del intervalo de las 9:35 AM hasta las 9:40 AM es donde hay mayor carga debido a las 100 peticiones consecutivas que se realizaron.

![graph](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/1c368c54-4f67-472b-b2a8-694499634e99)

