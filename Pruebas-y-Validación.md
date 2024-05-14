Esta sección detalla las pruebas realizadas para el desarrollo del proyecto. Existen 3 módulos que se revisaron mediante pruebas. Estas corresponden a los micro-servicios. Gestor de recomendaciones, reservas y retroalimentación.

# Pruebas Unitarias
A continuiación se presentan algunas pruebas unitarias. Esto no quiere decir que las pruebas no se hayan realizado si no que despues de cierta cantidad se vuelven redundantes tantas imagenes en la documentación. Si se quieren ver de manera individual se pueden ver en el archivo test de cada servicio correspondiente. Junto a esto se debe mencionar que para probarlos se realizo una combinación de las librerias de PYtest y coverage.

## Verificar-usuario
En este caso, la función tiene 4 test, se valida que devuelva el resultado esperado en el caso que el token sea válido y correcto, que el token no sea válido, que este expirado. En este caso se realizó con coverage
![image](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/5053572/7ea15c7b-0607-4e4c-9f42-896867f1e920)

## crear-usuario
En este caso, la función tiene 4 test, se valida que devuelva el resultado esperado en el caso que los datos sean válidos y correctos,que hagan falta parámetros sea válido, que no sean válidos los datos y finalmente, un método diferente. En este caso se realizó con coverage.

![image](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/5053572/ae89c984-954e-4c8e-9caf-4132e0d508ad)

## Obtener-datos-menu
Esta prueba se realizo con Pytest. Junto a esto se debe mencionar que la prueba es relativamente sencilla, ya que, solo se verifica que vengan los datos esperados.
![image](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/5053572/8a2d61f4-5ca7-4c4c-b42c-82e7110fab54)

# Pruebas de integración
A continuación se listan las pruebas de integración donde se muestran las entradas de cada endpoint y las salidas esperadas


## [POST] Crear usuario
URL: https://us-central1-soa-project3.cloudfunctions.net/broker

### Entradas:
```
{
    "data": {
        "method" : "crear-usuario",
        "username" : "client5",
        "password" : "Hola123456",
        "first_name" : "Pepe",
        "last_name1" : "Rodriguez",
        "last_name2" : "Gonzalez",
        "security_question" : "What is your favorite color?",
        "security_answer" : "Blue"
    }
}

```

### Salida esperada:
```
{"response": "Usuario creado"}
```

### Salida:
![crear-usuario](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/0b61721d-2d1a-4115-be0c-04febcd1a9e2)

## [GET] Iniciar sesion
URL: https://us-central1-soa-project3.cloudfunctions.net/obtener-usuario?username=client1&password=client1

### Entradas:
username: client1

password: client1

### Salida esperada:
```
{
  "token": "",
  "type": "client",
  "status": 200,
  "message": "Usuario encontrado y token generado."
}
```

### Salida:
![login](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/e53d3879-b5ad-4dc6-8ef7-1cdd2b1c7b15)

## [GET] Obtener menú
URL: https://us-central1-soa-project3.cloudfunctions.net/obtener-menu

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

## [GET] Obtener calendario
URL: https://us-central1-soa-project3.cloudfunctions.net/obtener-calendario/?date=2019-12-12&start_time=12:00:00 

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

## [GET] Feedback chatbot

URL: https://us-central1-groovy-rope-416616.cloudfunctions.net/feedback-chatbot/?texto=Iamsohappy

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

## [GET] Obtener recomendación
URL: https://us-central1-soa-project3.cloudfunctions.net/obtener-recomendacion/?dish1=1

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

## [GET] Obtener reserva

URL: https://us-central1-soa-project3.cloudfunctions.net/obtener-reserva/?time=pasadas&token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MDk3NjV9.iJYTBPKRJTKNj0DrKeMCtOI3X4h3CIQKPcuHVk4kb7E

### Entradas:
time: pasadas

token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MDk3NjV9.iJYTBPKRJTKNj0DrKeMCtOI3X4h3CIQKPcuHVk4kb7E

### Salida esperada:
```
{
  "data": []
}
```
### Salida:
![obtener_reserva](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/c33fe1f9-3cdf-4584-89ea-b6c8e6a3bc34)

## [POST] Crear reserva
URL: https://us-central1-soa-project3.cloudfunctions.net/broker

### Entradas:
```
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MDk3NjV9.iJYTBPKRJTKNj0DrKeMCtOI3X4h3CIQKPcuHVk4kb7E",
	"data": {
    	"method": "crear-reserva",
    	"number_of_people": "7",
    	"reservation_date": "2050-05-04",
    	"start_time": "14:00:00",
    	"selected_tables": [
        	3
    	]
	}
}
```
### Salida esperada:
```
{
    "response": "Reserva creada"
}
```
### Salida:
![image](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/0410ed2e-eaa3-4774-8f76-e9ecc50a4e46)

## [POST] Editar reserva
URL: https://us-central1-soa-project3.cloudfunctions.net/broker

### Entradas:
```
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MTA1ODd9.Rin0Jgptv9jqTbarxW1W6j-zmYCqiloow4Bx9VTyVJw",
	"data": {
    	"method": "editar-reserva",
        "reservation_id" : "6",
    	"number_of_people": "8",
    	"reservation_date": "2050-05-04",
    	"start_time": "14:00:00",
    	"selected_tables": [
        	3
    	]
	}
}
```
### Salida esperada:
```
{
    "response": "Reserva editada"
}
```

### Salida:
![image](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/df2ecd3a-78d0-46fe-9811-68f92fc831b7)


## [POST] Eliminar reserva:

URL: https://us-central1-soa-project3.cloudfunctions.net/broker

### Entradas:

```
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImNsaWVudDEiLCJwYXNzd29yZCI6ImNsaWVudDEiLCJleHAiOjE3MTU3MTA1ODd9.Rin0Jgptv9jqTbarxW1W6j-zmYCqiloow4Bx9VTyVJw",
	"data": {
    	"method": "eliminar-reserva",
        "reservation_id" : "6",
    	"reservation_date": "2050-05-04",
    	"start_time": "14:00:00"
	}
}
```

### Salida esperada:
```
{
    "response": "Reserva eliminada"
}
```

### Salida:
![eliminar-reserva](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/d2faaf67-14d4-4ceb-b1ea-e1ce9896fea1)



# Pruebas de carga
Se realizaron 100 peticiones al servicio, dentro de los logs de Google se encuentran las estadísticas de cada una. Con esto se logran sacar ciertas estadísticas. Esto se puede ver en la siguiente imagen.

![1](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/1102fd89-9df6-4658-87ee-2187894a5fb0)
![2](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/3f8a3176-9793-4f90-ae5a-25c7e14a5257)
![3](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/ec934b12-ef39-415c-bb4a-418af30e86bc)

Esto trae números importantes como cuánto tiempo tardó en ejecutar el request, cuantos datos mando y el tipo de resultado. Con esto podemos sacar datos como el tiempo promedio de la función. A continuación se muestra una gráfica extraída la herramienta Explorador de métricas de Google Cloud, donde se puede observar que dentro del intervalo de las 9:35 AM hasta las 9:40 AM es donde hay mayor carga debido a las 100 peticiones consecutivas que se realizaron.

![graph](https://github.com/FALCH2000/2024_SOAD_PROJECT3/assets/44324449/1c368c54-4f67-472b-b2a8-694499634e99)

