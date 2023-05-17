# Evaluacion-7.1-Trayectorias-de-lazo-abierto 
Dana Marian Rivera Oropeza - A00830027
## Procedimiento
Iniciamos planeando la trayectoria "a mano" para conocer la cantidad de movimientos que serían necesarios, esto para conoceer el tiempo de muestreo que sería necesario para completar la trayectoria que estamos estimando, calculando la cantidad de muestras necesarias para cada movimiento planeado, después  se ingresan los valores en los vectores "v" y "w" para describir dicha trayectoria.

## Preguntas 
### ¿a) ¿Cuál fué el o los parámetros que se modifican para obtener una trayectoria recta? ¿Porqué?
El parámetro que se modifica es en la velocidad lineal "v" y la velocidad angular "w", es necesario modificar ambos ya que si existen valores en la velocidad angular va a describir una trayectoria curva, de igual manera se debe asignar un valor a la velocidad lineal para que el carrito tenga una velocidad y pueda generar un movimiento lineal, en este caso quedarían de la siguiente manera: v=6*ones(1,10) w=0*ones(1,10) estos valores generarían un avance de 3m en línea recta partiendo de la posición inicial y esto se realizaría en un "tiempo" de diez muestras para este movimiento.

### b) ¿Cuál fué el o los parámetros que se modifican para obtener una trayectoria curva? ¿Porqué?
Una vez más es necesario modificar los valores de velocidad linear y angular, de otra manera solo cambiaría la posición del robot sin que este avance, en este caso se le asigna un valor a la velocidad lineal y a la angular: v=3*ones(1,10) w=pi*ones(1,10)

### c) ¿Cuál fué el o los parámetros que se modifican para obtener un giro? ¿Porqué?
Únicamente se modifica el valor de velocidad angular, en vez de poner 0*ones(1,10) se utilizan los valores de los ángulos deseados en radianes para obtener el giro deseado

### d) ¿Qué papel desempeña el vector del tiempo en la generación de la trayectoria?
Representa la cantidad de tiempo total que se tiene para cada uno de los movimientos individuales y delimita el tiempo de la trayectoria final 

### e) ¿Cuáles fueron los parámetros que se ajustaron para obtener las dimensiones de las trayectorias deseadas?
El tiempo para obtener la trayectoria deseada, los valores dentro de los vectores "v" y "w" y finalmente el tamaño del grid de fondo, esto para que se pudiera observar de manera correcta toda la trayectoria


##Resultados
![dana](https://github.com/DanaRiva/Evaluacion-7.1-Trayectorias-de-lazo-abierto/assets/100874942/649241d1-2eec-451a-b655-e58e1d7a5702)


