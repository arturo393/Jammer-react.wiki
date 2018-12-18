# Introducción
Este documento explica la pauta de pruebas a seguir para verificar que el antijammer este funcionando correctamente.

## Antijammer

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
1. Encender el motor del vehículo y esperar 30 (s) hasta que el Led naranjo se encienda. Mantener las puerta cerradas.
2. Apagar el motor, presionar el pulsador y abrir la puerta. Revisar que el motor no se apague.
3. Volver a abrir la puerta, simular entrar al vehículo. Encender el motor y esperar durante 30 (s) hasta que el led naranjo se encianda y mantener la puerta cerrada.
4. Con el motor ecendido abrir la puerta y verificar que el led naranjo se apague y esperar 1 minuto para que el corta corriente se active.
5. Desactivar el corta corriente desde plataforma con el comando JAMER_DEMO_ACTIVAR.

### Posibles problemas
**Problema: No se enciende la luz roja**.
* Solución: Significa que no hay detección de jammer, entonces Revisar configuración de Syrus, volver a cargarsela. Dejar que el GPS transmita 2 mintuos y volver a probar.
* Solución: Apagar Jammer dejar que el GPS reporte durante 2 minutos y volver a encender el jammer.

**Problema: No corta la corriente**. 
* Solución: Es posible que la placa esté quemada. Hay que cambar el microcontrolador.

** Problema: Suena un buezzer cada 1 segundo.**
* Solución: Si se detecta motor encendido y puerta abierta, el buzzer va sonar. Hay que revisar el sensor de puerta y la ignición.*

** Problema: El corta corriente se activa solo luego de encender el vehículo**.
* Solución: Recordar que el sistema se activa luego de estar la ignicióna activa durante 15 segundos, si el sensor de puerta no está instalado, el corta corriente se activara 30 segundos después de activarse el modo seguro. Hay que revisar el sensor de puerta.  

** Problema: El comando desde plataforma no activa el corta corriente**.
* Solución: Debido a temas de cobertura de red, es posible que el GPS pierda conectividad con la plataforma en algunas zonas, sobre todo en las carreteras. Hay que forzar el comando a que se reenvie, luego esperar 20 minutos a que el GPS vuelva a tener conectivdad. 
* Solución: En raras ocaciones, pero puede suceder, el GPS se queda colgado. Hay que desahabilitar el corta corriente siguiendo con la app de SAFECAR.(por desarrollar)

