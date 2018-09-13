# Introducción
Este documento explica la pauta de pruebas a seguir para verificar que el antijammer este funcionando correctamente.

## Antijammer

### Pruebas de jammer y apertura de puerta.
1. Dentro del vehículo, cerrar las puertas y activar Jammer.
2. Esperar a la luz roja que se encienda que indica detección de jammer.
3. Abrir la puerta y verificar que el corta corriente se active.
4. Cerrar las puertas, apagar el jammer y desactivar el corta corriente desde plataforma con el comando JAMER_DEMO_ACTIVAR..

### Pruebas de jammer por más de 2 minutos
1. Dentro del vehículo, cerrar las puertas, encender el motor y activar Jammer.
2. Esperar que el led rojo se encienda y contar 2 mintuos a partir del primer encendido.
3. Luego de 2 minutos verificar el encendido y apagado del cortacorriente en la secuencia: 3 (s) activo / 10 (s) desactivo / 3 (s) activo (s) / 10 (s) desactivo / activo permanentemente.
4. Apagar el jammer y desactivar el corta corriente desde plataforma con el comando JAMER_DEMO_ACTIVAR..

### Posibles problemas
1-. **No se enciende la luz roja**.*No hay detección de jammer. Revisar configuración de Syrus, volver a cargarsela. Dejar que el GPS transmita 2 mintuos y volver a probar.*
2-. **No corta la corriente**. *Es posible que la placa esté quemada. Solo hay que cambar el microcontrolador.*

## Puerta Segura
### Pruebas de la Puerta seguna
1-. Encender el motor del vehículo y esperar 30 (s) hasta que el Led naranjo se encienda. Mantener las puerta cerradas.
2-. Apagar el motor, presionar el pulsador y abrir la puerta. Revisar que el motor no se apague.
3-. Volver a abrir la puerta, simular entrar al vehículo. Encender el motor y esperar durante 30 (s) hasta que el led naranjo se encianda y mantener la puerta cerrada.
4-. Con el motor ecendido abrir la puerta y verificar que el led naranjo se apague y esperar 1 minuto para que el corta corriente se active.
5-. Desactivar el corta corriente desde plataforma con el comando JAMER_DEMO_ACTIVAR.
