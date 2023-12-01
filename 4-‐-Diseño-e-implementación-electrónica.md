# Simulador
Se empleo el simulador de _Wokwi_ para manipular las conexiones de la tarjeta de desarrollo con los servomotores y a si mismo la programación de la tarjeta.

![Wokwi](https://github.com/JulianI3/Cargo-Bot/assets/147116006/29bb4804-b079-4d4f-bfb2-41242d1cf530)
_En sus comienzos el proyecto estaba siendo desarrollado en C++_

# Diseños con la tecnología a usar
En un principio se pensó el diseño con motores SG90 y un cargador para batería MH-CD42.
![WhatsApp Image 2023-12-01 at 07 52 02_abb35018](https://github.com/JulianI3/Cargo-Bot/assets/133937650/871b33c5-d034-4df6-b84c-6a73b651d89b)
Sin embargo, en el final nos guiamos por el diseño de EEZYbotARM, disponible en línea.
![image](https://github.com/JulianI3/Cargo-Bot/assets/133937650/705b8946-efbb-4fdd-bd54-d1c8c53fa0e7)


# Diseño PCB en KiCad
Se decidió hacer un circuito donde los servomotores fueran alimentados en serie por un adaptador de voltaje de 6V con conexión Jack.
## Diseño esquemático
![pcb-schematic-cargobot](https://github.com/JulianI3/Cargo-Bot/assets/133937650/264e19fd-730f-4193-8237-642126f0e5fd)
[cargobot-schematic.pdf](https://github.com/JulianI3/Cargo-Bot/files/13516580/cargobot-schematic.pdf)

## Diseño de PCB layout
Para la implementación del adaptador de voltaje se utilizó un Jack hembra con jumpers de conexión, por lo que la plantilla para este fue de un par de pin sockets de 2.54 mm.
![pcb-cargobot](https://github.com/JulianI3/Cargo-Bot/assets/133937650/aa991032-cef9-4efb-bd62-a8426b32a45c)
[cargobot-pcb.pdf](https://github.com/JulianI3/Cargo-Bot/files/13516599/cargobot-pcb.pdf)

## Diseño final PCB 3D
![pcb-3d-cargobot](https://github.com/JulianI3/Cargo-Bot/assets/133937650/a62a49f2-3874-42b7-8994-421b9f8c650e)
![pcb-3d-cargobot-2](https://github.com/JulianI3/Cargo-Bot/assets/133937650/dcf5826e-b93a-4175-9b4c-212aa9e9c918)
![pcb-3d-cargobot-3](https://github.com/JulianI3/Cargo-Bot/assets/133937650/ae6ba8de-c244-4d7b-8733-f84034053e73)

## Implementación física PCB
Debido a la falta de tiempo, la PCB no pudo ser impresa, por lo que en su lugar se montó de la misma manera el circuito en una protoboard.
![WhatsApp Image 2023-12-01 at 07 52 02_1b6e9424](https://github.com/JulianI3/Cargo-Bot/assets/133937650/bff52af1-597a-4552-8bfe-fc2641dbf273)

