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
A continuación se listan las pruebas de integración donde se muestran las entradas de cada endpoint y las salidas esperadas

## Obtener menú
Endpoint: https://us-central1-soa-project3.cloudfunctions.net/obtener-menu

### Entradas:
No tiene entradas.

### Salida esperada:
```
{
  "data": {
    "types": [],
    "MainCourses": [],
    "Drinks": [],
    "Desserts": []
  },
  "status": 200,
  "message": "Menu obtenido correctamente"
}
```
### Salida:
![obtener_menu](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/ac19e8d6-3544-4f67-82c8-8fa43e9f9ea7)

## Obtener calendario
Endpoint: https://us-central1-soa-project3.cloudfunctions.net/obtener-calendario/?date=2019-12-12&start_time=12:00:00 

### Entradas:
date: 2019-12-12

start_time: 12:00:00 

### Salida esperada:
```
{
  "data": {
    "available_tables": []
  },
  "status": 200,
  "message": "Mesas disponibles obtenidas correctamente."
}
```

### Salida:
![obtener_calendario](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/ba80ccd5-a9e3-4a81-969a-4495b7113cf5)

## Feedback chatbot

Endpoint: https://us-central1-groovy-rope-416616.cloudfunctions.net/feedback-chatbot/?texto=Iamsohappy

### Entradas:
texto: I am so happy

### Salida esperada:
```
{
  "status_code": 200,
  "message": "OK",
  "data": "That's wonderful to hear! We're glad you enjoyed your experience."
}
```

### Salida:
![feedback](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/166746ad-7133-4f55-9ac0-6f5194ddbe0a)

## Obtener recomendación
Endpoint: https://us-central1-soa-project3.cloudfunctions.net/obtener-recomendacion/?dish1=1

### Entradas:
dish1: 1

### Salida esperada:
```
{
  "data": {
    "Main_Dish": "Pizza Margarita",
    "Drink": "Mojito",
    "Dessert": "Tiramisu"
  }
}
```

### Salida:
![obtener_recomendacion](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/6775a3d1-c899-4c3a-85fd-bdd3f9531846)

## Obtener reserva

Endpoint: 

# Pruebas de carga
Se realizaron 100 peticiones al servicio, dentro de los logs de Google se encuentran las estadísticas de cada una. Con esto se logran sacar ciertas estadísticas. Esto se puede ver en la siguiente imagen.

![1](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/1102fd89-9df6-4658-87ee-2187894a5fb0)
![2](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/3f8a3176-9793-4f90-ae5a-25c7e14a5257)
![3](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/ec934b12-ef39-415c-bb4a-418af30e86bc)

Esto trae números importantes como cuánto tiempo tardó en ejecutar el request, cuantos datos mando y el tipo de resultado. Con esto podemos sacar datos como el tiempo promedio de la función. A continuación se muestra una gráfica extraída la herramienta Explorador de métricas de Google Cloud, donde se puede observar que dentro del intervalo de las 9:35 AM hasta las 9:40 AM es donde hay mayor carga debido a las 100 peticiones consecutivas que se realizaron.

![graph](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/1c368c54-4f67-472b-b2a8-694499634e99)

