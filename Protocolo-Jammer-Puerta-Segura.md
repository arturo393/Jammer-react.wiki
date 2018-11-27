Anti-Jammer
-----------------------
## Objetivo
El Anti-Jammer debe poseer protección para cuando el GPS pierda la conexión por causa de un ataque de Jammer en la banda de 3G específicamente las redes GPRS/GSM.
## Protocolo
1. Si se detecta Jammer y durante la detección alguna puerta del vehíclo se abre, se activa el corta corriente.
2. Independiente del estado de la puerta, si se detecta Jammer durante 2 minutos, el corta corriente se activa según la siguiente secuencia: 3 segundos activo, 10 segundos desactivo, 3 segundos activo, 10 segundos desactivo y finalmente activo. Esta secuencia es para que el vehículo no provoque accidentes por un corte repentino en la calle. Está pensado para cuando el ladrón se lleve el vehículo con jammer.
3. En ambos casos es posible instalar una bocina para dar alarma cuando el corta corriente se active.
4. En ambos casos es necesario desactivar el corta corriente desde la plataforma con la opción de bloqueo de motor. Primero se bloquea y luego se activa.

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
   sCC = SUSPEND(10min);
  }

  if(sJammer >=  42min){
   sJammer = SUSPEND(FOREVER);
  }
 }
}
```


Puertas Seguras
-------------------------
## Objetivo
Las puertas seguras es un protocolo de seguridad que activa el corta corriente cuando las puertas del vehículo se abren sin permiso. Este protocolo fue diseñado para los casos de robos sin el uso del Anti-Jammer, es decir, en los casos cuando simplemente abren la puerta sin ningún tipo de permiso o identificación.

## Protocolo
1. Luego de 30 segundos de encender el motor, se asume que el vehículo comienza un trayecto y con esto se activa el modo seguro. Un led naranjo en el panel frontal del chofer se enciende para indicar que el modo seguro se activo. Luego de 30 segundos de apagar el motor, se asume que el vehículo termina el trayecto y con esto se desactiva el modo seguro.
2. El modo seguro activa el corta corriente si el protocolo no se cumple.
3. El protocolo dice: para abrir la puerta el chofer debe presionar un pulsador, que estará ubicado en el panel frontal del chofer, el cual le permitirá desactivar el modo seguro durante 7 segundos. Durante estos 7 segundos el LED en el panel frontal estará parpadeando y un buzzer estára sonando para indicar que puede abrir la puerta.
4. Pasados los 7 segundos si el chofer mantiene la puerta abierta, tendra 20 segundos para apagar el motor y cerrar la puerta. Si cierra la puerta y apaga el motor, pasado 30 segundos se desactiva el modo seguro, si cierra la puerta y el motor está encendido, cuando abra la puerta nuevamente se apagará. Pasados los 7 segundos si el chofer mantiene la puerta cerrada y apaga el motor, el modo seguro se desactiva luego de 30 segundos.
5. Si el protocolo no se cumple y se activa el corta corriente, el encargado del vehículo podra desactivar el corta corriente desde la plataforma con la opción de bloqueo motor.

## Protocolo 2
```c++
 sName = state Name;

 function vProtocolTask(){
 loop(){
 if( sIgnition == ON)  >= 10s) sProtocol = ON;
 if( sIgnition == OFF) >= 10s) sProtocol = OFF;
 
 if( ( sProtocol == ON ) {

    if( sDoor(close to open) ) 
     sCC = ( SUSPEND(60) then ON );

    if( sPulse(1) ) 
     sProtocol = SUSPEND(30s);

    if(SUSPEND(30s) && sPulse(t) ) 
     sProtocol = SUSPEND( Max(60s, t*20(s) );  
 }
 
}
```

