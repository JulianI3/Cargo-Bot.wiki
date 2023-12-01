# Diagrama de flujo
![cargobot servo diagrama de flujo](https://github.com/JulianI3/Cargo-Bot/assets/133937650/6209b382-e0a7-49a5-be5b-3bc9dc30bf5f)


# Prueba de sensores y actuadores
_Programación en Micropython_

## _Importar librerias_
Se importan las librerías necesarias para manipular los actuadores(servomotores).
```python
from machine import Pin, PWM  # Libreria machine PWM: Control de servos a través del modulo PWM
from time import sleep        # Libreria time: Manejar de pausas en la ejecución del programa
```
## _Instanciar servomotores_
Creación de objetos especificos necesarios para manipular los servomotores.

- **servo0:**  Objeto PWM.
- **frec:**    Frecuencia del PWM se establece en 50 Hz (ciclos por segundo).
- **duty_u16:**   Representa el 50% de ciclo de trabajo.

- **Pin(26):** Selección de pin en la tarjeta, al cual se va a asociar el modulo PWM.

```python
# Creacion de los objetos PWM.
servo0 = PWM(Pin(26), freq=50, duty_u16=32768)  
```

## Calcular posición
Función que con base en una ecuación lineal manipula la posición de los servomotores.

### Ecuación lineal de la forma _y = mx + b_

```python
m = 8000 // 180
b = 1400
```

### Función posicion

```python
def posicion(servo, angulo, nombre):     # Ajusta el duty para que esté en el rango 0-65535
    duty = int(m * angulo + b)           # Calcula el duty, en relación al grado deseado
    duty = max(0, min(duty, 65535))      # Asegura que el duty esté en el rango permitido
    servo.duty_u16(duty)                 # Configura el duty para el servo
    print(angulo, nombre)                # Imprime el grado y el servomotor 
```

## Probar servomotores
Prueba de movimiento general, para aplicarse a cada uno de los servomotores

```python
for i in range(36):                      # Bucle de movimiento entre 0° y 360°
    posicion(servo0, 5*i, 'servo0')      # Llama a la función posicion
    sleep(0.1)                           # Pausa de 1 ms
    
for i in range(35,1,-1):                 # Bucle de movimiento entre 360° y 0°
    posicion(servo2, 5*i, 'servo0')
    sleep(0.05)                        
```
_Dependiendo el servomotor su rango de acción se verá afectado_.

# Implementación de interfaz node-red

Para la interfaz de usuario se pensó en un control con dos joysticks y un botón.
![node-red-dashboard](https://github.com/JulianI3/Cargo-Bot/assets/133937650/3d83bba4-18ec-4374-879f-e558b385c9e4)
El joystick izquierdo manipula la rotación del brazo de derecha a izquierda, y la extensión de este hacia adelante o hacia atrás. El joystick derecho manipula la elevación del brazo hacia arriba o hacia abajo. El botón indica a la garra que se abra o se cierre.
![node-red-nodes](https://github.com/JulianI3/Cargo-Bot/assets/133937650/637148d3-231e-4bb9-9b7c-5c0ff572da52)
El nodo del joystick obtiene entre otros un valor en grados de 0 a 360, este era convertido para que el dato enviado fuera un ángulo dentro del rango comprendido por los servomotores.

A continuación está el archivo JSON de los flows de este proyecto.

[flows-cargobot.json](https://github.com/JulianI3/Cargo-Bot/files/13520768/flows-cargobot.json)
