## Diseño impresión 3d y corte láser

El diseño final presenta estructuralmente un total de 17 piezas acopladas mediante elementos de unión como pernos, tuercas y arandelas. Estas piezas fueron obtenidas mediante dos métodos; inicialmente, con el fin de disminuir costos, se pensó plantear todo el diseño mediante el corte laser en acrílico, sin embargo, existían piezas de alta complejidad geométrica que no podían ser diseñadas fácilmente a partir de láminas de acrílico, por lo que se optó para 6 piezas la impresión en 3D con material polimérico.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/5709df10-63e8-4737-97d0-3172f859cdfd" width="300" height="400" />
</p>

Las piezas por impresión 3D fueron las observadas anteriormente, estas corresponden a la articulación de los brazos del robot, la base del brazo, el brazo principal, un engranaje con detalles rigurosos, el soporte de los brazos del robot y el soporte del servomotor de la mordaza.  El material de impresión por excelencia en impresoras 3D es el Ácido Poliláctico (PLA), es un polímero termoestable que permite una fluidez líquida al llegar a su temperatura de fusión de aproximadamente 170°C, permitiendo generar estructuras sólidas de forma computarizada al enfriar la pieza.  Luego de la impresión se obtuvieron los siguientes resultados.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/edbbd777-6ac8-48cc-8a6c-052fac133bd3" width="300" height="400" />
</p>

Las 13 piezas restantes se obtuvieron mediante corte laser en acrílico, en el laboratorio de mecatrónica de la Universidad Nacional, allí era posible imprimir piezas con un espesor máximo de 5 milímetros, por lo que existía el problema de no poder cortar piezas con un espesor mayor, para solucionar esto en las piezas que lo requerían, se cortaron varias piezas con perfiles idénticos y luego se unieron mediante la aplicación de cloruro de metileno el cual es un adhesivo para polímeros como el acrílico al formar un enlace químico entre la cara de los acrílicos.  Por lo anterior, se cortaron un total de 19 piezas independientes, que luego al adherirse con el cloruro de metileno formarían un total de 13 piezas, los perfiles del corte se presentan a continuación.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/44503e2c-83e4-4331-b572-38dbcae1d3b4" width="300" height="400" />
</p>

La implementación corte laser en la fabricación de algunas piezas permite disminuir en gran medida los costos del proyecto al compararse con la impresión 3D, por ello se intentó lograr obtener la mayor cantidad de piezas posibles mediante el corte laser de las piezas en acrílico.


## Evidencias de implementación


En este apartado se observará el montaje realizado paso a paso para lograr obtener el diseño físico del prototipo, para ello, aparte de las piezas obtenidas por impresión 3D y corte laser, se debió conseguir los 4 servomotores MG90S que proporcionarán el movimiento en el prototipo, así como también los elementos de sujeción de las piezas como lo son pernos y sus respectivas tuercas.

El primer paso fue realizar el ensamble de la base con el disco base, el servomotor de rotación principal del brazo robótico y el soporte de los brazos del robot, para ello se utilizaron 2 tornillos del servomotor que se encuentra al interior del cilindro base, además de también usar 2 pernos, 2 tuercas y 2 arandelas que unirán al soporte de los brazos con el disco base.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/3028a57d-4029-45f9-b0a0-ede8379154e2" width="300" height="400" />
</p>

Posteriormente se ensambló el brazo horizontal con un eslabón que a su vez está conectado al brazo que transmitirá el movimiento vertical de la mordaza mediante la potencia entregada por un servomotor, en este caso cada unión presenta una sujeción proporcionada por 1 perno, 1 tuerca y una arandela cada una.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/19046539-0053-46e5-a38d-d35062c48134" width="400" height="300" />
</p>

El siguiente paso fue ensamblar la articulación con 2 eslabones mediante un par de sujeción de perno, tuerca y arandela.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/b26cd7a0-7db7-45af-b509-fe6a8f38ebf3" width="400" height="300" />
</p>

Luego de ensamblar los 2 subconjuntos anteriores, se procede a realizar un ensamble que conectará los 2 subconjuntos mediante el brazo principal.
<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/ab7295ff-2536-4de2-a566-9a99989c7d73" width="300" height="300" />
</p>

El siguiente paso es ensamblar el subconjunto formado anteriormente encima del primer subconjunto ensamblado (Base del brazo robot), para este caso se utilizó un tornillo que servirá de eje de conexión del brazo principal junto con el soporte de los brazos del robot, además, a este punto ya se pueden realizar las conexiones de los 2 servomotores que producirán movimientos horizontales y verticales de la mordaza del brazo robótico.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/96f44f0d-4edb-4633-94f2-97cd74e9e421" width="300" height="300" />
</p>

El elemento faltante en el brazo robótico es el subconjunto de la mordaza, este se conforma por el soporte del servomotor, 2 brazos, el servomotor y un par de engranes que permitirán transmitir la potencia del servomotor a los brazos y así producir la apertura o cierre de la mordaza del brazo robótico.
<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/3586c266-5a5f-4818-80e4-acd57a8703ab" width="300" height="300" />
</p>

Finalmente se realiza el ensamble de este último subconjunto en el conjunto general ensamblado con anterioridad, además se ubica atornillado a una tabla para fijar el brazo en una posición.

<p align="center">
<img src="https://github.com/JulianI3/Cargo-Bot/assets/130182555/7a6c71cb-26f4-4a5b-99c5-19f4cfa3c93c" width="400" height="300" />
</p>






