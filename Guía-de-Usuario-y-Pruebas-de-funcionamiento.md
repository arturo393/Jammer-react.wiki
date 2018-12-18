# Introducción
Este documento es una guía para el uso del sistema de antijammer, pautas de pruebas que verifican el funcionamiento correcto y soluciones a los problemas frecuentes.

# Objetivo del Sistema Antijammer / Puerta Segura

El sistema Anti-Jammer permite cortar la corriente del camión, haciendo que se detengam, para cuando el dispositivo GPS pierda la conexión por causa de un ataque de Jammer en la banda de 3G específicamente las redes GPRS/GSM. En paralelo, el sistema Puerta Segura posee un protocolo de seguridad que activa el corta corriente cuando las puertas del vehículo se abren sin permiso. Este protocolo fue diseñado para los casos de robos sin el uso del Anti-Jammer, es decir, en los casos cuando simplemente abren la puerta sin ningún tipo de permiso o identificación.

El sistema Anti-jammer estará activo durante todo el tiempo mientras la batería del vehículo no esté cortada, independiente de que si el motor está encenedido o apagado. El chofer no debe hacer nada, el sistema funciona automáticamente. 

El sistema Puerta-Segura solo se activa cuando el vehículo está encendido por más de 15 segundos y se desactiva cuando el vehiculo apaga por más de 10 segundos. En resumen, cada vez que el motor este encendido , el chofer debe presionar el pulsador para poder bajarse sin que el corta corriente se active.

## Pruebas y funcionamiento
Las pruebas describen el funcionamiento básico de ambos sitemas. 

### Pruebas de jammer y apertura de puerta.
1. Dentro del vehículo, cerrar las puertas y activar Jammer.
2. Esperar a la luz roja que se encienda que indica detección de jammer.
3. Abrir la puerta y verificar que el corta corriente se active.
4. Cerrar las puertas, apagar el jammer y desactivar el corta corriente desde plataforma con el comando Jammer.

### Pruebas de jammer por más de 2 minutos
1. Dentro del vehículo, cerrar las puertas, encender el motor y activar Jammer.
2. Esperar que el led rojo se encienda y contar 2 mintuos a partir del primer encendido.
3. Luego de 2 minutos verificar el encendido y apagado del cortacorriente en la secuencia: 3 (s) activo / 20 (s) desactivo / 3 (s) activo (s) / 20 (s) desactivo / activo permanentemente.
4. Apagar el jammer y desactivar el corta corriente desde plataforma con el comando Jammer.


## Puerta Segura
### Pruebas de la Puerta segura
1. Encender el motor del vehículo y esperar 15 (s) hasta que el Led naranjo se encienda. Mantener las puerta cerradas.
2. Presionar el pulsador y abrir la puerta. Revisar que el motor no se apague y que el led naranjo parpadee durante 30 segundos.
3. Apagar el vehículo y esperar a que la luz naranja se apague.
4. Cerrar la puerta, encender el motor y esperar durante 15 (s) hasta que el led naranjo se encienda.
4. Con el motor ecendido abrir la puerta y verificar que el led naranjo se encienda cada medio segundo y esperar 1 minuto para que el corta corriente se active.
5. Desactivar el corta corriente desde plataforma con el comando Jammer.

### Posibles problemas

**Problema: No se enciende la luz roja**.
* Solución: Significa que no hay detección de jammer, entonces Revisar configuración de Syrus, volver a cargarsela. Dejar que el GPS transmita 2 mintuos y volver a probar.
* Solución: Apagar Jammer dejar que el GPS reporte durante 2 minutos y volver a encender el jammer.

**Problema: No corta la corriente**. 
* Solución: Es posible que la placa esté quemada. Hay que cambar el microcontrolador.

**Problema: Suena un buezzer cada 1 segundo**.
* Solución: Si se detecta motor encendido y puerta abierta, el buzzer va sonar. Hay que revisar el sensor de puerta y la ignición.

**Problema: El corta corriente se activa solo luego de encender el vehículo**.
* Solución: Recordar que el sistema se activa luego de estar la ignicióna activa durante 15 segundos, si el sensor de puerta no está instalado, el corta corriente se activara 30 segundos después de activarse el modo seguro. Hay que revisar el sensor de puerta.  

**Problema: El comando desde plataforma no activa el corta corriente**.
* Solución: Debido a temas de cobertura de red, es posible que el GPS pierda conectividad con la plataforma en algunas zonas, sobre todo en las carreteras. Hay que forzar el comando a que se reenvie, luego esperar 20 minutos a que el GPS vuelva a tener conectivdad. 
* Solución: En raras ocaciones, pero puede suceder, el GPS se queda colgado. Hay que desahabilitar el corta corriente siguiendo con la app de SAFECAR.(por desarrollar)

