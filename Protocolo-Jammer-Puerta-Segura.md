Anti-Jammer
-----------------------
## Objetivo
El Anti-Jammer debe poseer protección para cuando el dispositivo pierda la conexión por causa de un ataque de Jammer en la banda de 3G específicamente las redes GPRS/GSM.

## Protocolo
### Casos donde el corta corriente se activa.
1. Si se detecta Jammer y durante la detección alguna puerta del vehíclo se abre, se activa el corta corriente.
2. Independiente del estado de la puerta, si se detecta Jammer durante 2 minutos, el corta corriente se activa según la siguiente secuencia: 3 segundos activo, 20 segundos desactivo, 3 segundos activo, 20 segundos desactivo y finalmente activo. Esta secuencia es para que el vehículo no provoque accidentes por un corte repentino en la calle. Está pensado para cuando el ladrón se lleve el vehículo con jammer.

### Posibles errores
1. **La señal de jammer queda activa**. Solución: Luego de 30 minutos , si la señal de jammer sigue ecendida se desactiva el corta corriente para que el vehículo pueda moverse. 

## Protocolo 2

```c++
function vJammerTask(){
 if ( sJammer == ON){
 
  if( sDoor(3s) == ON)
   sCC = ON;
 
  if( sJammer == 2min){
   sCC= ON;
   sCC = SUSPEND(2s);
   sCC= OFF;
   sCC = SUSPEND(20s);
   sCC= ON;
   sCC = SUSPEND(2s);
   sCC= OFF;
   sCC = SUSPEND(20s);
   sCC = ON;
  }
 
  if( sJammer >= 30min){
   sCC = OFF;
  }
 }
}
```


Puertas Seguras
-------------------------
## Objetivo
Las puertas seguras es un protocolo de seguridad que activa el corta corriente cuando las puertas del vehículo se abren sin permiso. Este protocolo fue diseñado para los casos de robos sin el uso del Anti-Jammer, es decir, en los casos cuando simplemente abren la puerta sin ningún tipo de permiso o identificación.

## Protocolo
1. Luego de 15segundos de encender el motor, se asume que el vehículo comienza un trayecto y con esto se activa el modo seguro. Un led naranjo en el panel frontal del chofer se enciende para indicar que el modo seguro se activo. Luego de 10 segundos de apagar el motor, se asume que el vehículo termina el trayecto y con esto se desactiva el modo seguro.
2. Mientras esté activo el modo seguro el chofer debe presionar un pulsador en el panel frontal para abrir la puerta. El pulsador desactiva el modo seguro durante 30 segundos. Durante estos 30 segundos el LED en el panel frontal estará parpadeando cada 1 segundod indicar que puede abrir la puerta.
3. Durante los 30 segundos, el chofer puede mantener presionado el pulsador para agregar 20 segundos extras con un tope máximo de de 60 segundos. Esto para extender el tiempo de la puerta abierta. 
4. Mientras esté en modo seguro, si es que se abre la puerta, el corta corriente se activará luego de 60 segundos.

Desactivación del corta corriente
------------------------------------
Como estamos hablando de un sistema de seguridad, no cualquiera puede desactivar el corta corriente, solo el encargador tendrá acceso a realizar esta operación.
### Plataforma
El procedimiento regular es a través de la plataforma de SAFECAR enviando el comando situado a la derecha llamado Jammer.

### SmartPhone
En caso de que los comandos no lleguen debido a cualquier problema, el chofer deberá abrir la app de SAFECAR para autenticarse con la plataforma a través de su telefono celular conectado a internet. Al estar autenticado, el chofer debera conectarse por bluetooth al dispositov que tendra nombre SAFECAR_ID. Al estar conectado con bluetooth y autenticado le dará, al encaragdor de la flota, el control sobre el corta corriente y el dispositivo. 

### Pulsador
En caso de cualquier emergencia, solo personal autorizado conocerá esta función. En caso de revelar esta función, esta misma deberá ser deshabilitada. Para suspender al activación/desactivación del corta corriente se deberá mantener presionado el pulsador de puerta segura durante un tiempo aleatorio mayor a 45 segundos, un sonida de buzzer indicará la suspención. Para reicniciar el circuito completo, se debera mantener el pulsador el mismo tiempo, dos sonidos de buzzer indicaran el reinicio.