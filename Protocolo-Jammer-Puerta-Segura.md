

Anti-Jammer
-----------------------
## Objetivo
El Anti-Jammer debe poseer protección para cuando el GPS pierda la conexión po causa de un ataque de Jammer.
## Protocolo

1. Si se detecta Jammer y durant la detección alguna puerta del vehíclo se abre, se activa el corta corriente.
2. Si se detecta Jammer durante 2 minutos, el corta corriente se activa según la siguiente secuencia: 3 segundos activo, 10 segundos desactivo, 3 segundos activo, 10 segundos desactivo y finalmente activo. Esta secuencia es para darle al chofer la posibilidad de encender el vehículo y estacionarlo de forma segura.
3. En ambos casos es posible instalar una bocina para dar alarma cuando el corta corriente se active (Urbantrans).
4. En ambos casos cuando el corta corriente se active, para poder encender el vehículo nuevamente, es necesario desactivar el corta corriente desde la plataforma ingresando una contraseña.

Puertas Seguras
-------------------------
Las puertas seguras es un protocolo de seguridad que restringe la apertura de las puertas del vehículo, el cual fue diseñado para los casos de robos sin el uso del Anti-Jammer, es decir, en los casos cuando simplemente abren la puerta sin ningún tipo de permiso o identificación. Para esto el protocolo es el siguiente:

1. Luego de 30 segundos de encender el motor, el vehículo entra en modo seguro y una luz en el panel frontal del chofer se enciende para indicar estado el modo seguro.
2. El modo seguro activa el corta corriente si el protocolo no se cumple.
3. El protocolo dice: para abrir alguna puerta el chofer debe presionar un pulsador, que estará ubicado en el panel frontal del chofer el cual le permitirá desactivar el modo seguro durante 7 segundos. Durante estos 7 segundos la luz en el panel frontal estará parpadeando para indicarle al chofer que puede abrir la puerta.
4. Pasados los 7 segundos si el chofer mantiene la puerta abierta, el modo seguro desactiva por que asume que el chofer ha terminado su viaje. El modo seguro se vuelve a activar cuando enciende el motor y pasan 30 segundos nuevamente.
5. Si el chofer no sigue el protocolo de seguridad, el motor del vehículo se detendrá y el encargado podrá activar el motor desactivando el corta corriente desde la plataforma web ingresando un contraseña.
