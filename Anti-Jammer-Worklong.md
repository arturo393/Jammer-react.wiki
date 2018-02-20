Welcome to the Jammer-react Worklog!

# Lunes 10 de Enero
Se realiza una revisión del camión FSBC-99 Syrus ID 1351. El camión se detuvo repentinamente en la carretera. Mi hipotesis es que el Syrus 2G, bajo ciertas condiciones desconocidas, detecta jammer por mucho tiempo (incluso horas) lo que hace que el protocolo antijmmer funcione por horas. Para evitar este problema, agregué el GPS por un Teltonika FMA con la configuración Low Sensitive + 90 (s) con el antijammer. Cuando fuí a instalar me di cuenta que sensor de puerta no conmutaba y estaba pegado en 28 volts aproximadamente. Debido  a esta razón decidí no conectar el antijammer y solo actualizar la configuración del Syrus ID 1351 a la utlima versión. El Syrus ID 1351 dejo de actualizar a las 13:00 del 19/2/2018 ,justo al momento de la invertención. Mi hipotesis que conecté mál la tierra y tengo que revisarla.

Debido a todos los problemas de instalación, tuve una reunión con Harold para coordinar nuevos trabajos de instalación con una planificación.

Para solucionar los problemas se proponen los siguientes desarrollos:
1. Agregar un boton de reseteo del Antijammer en caso de que el jammer se quede estancado se pueda encender cuando las puertas están cerradas.
2. En el software agregar una rutina que verifique si el jammer ha estado más de 20 min funcionando y que deshabilite el protocolo antijammer durante 10 minutos.
3. De alguna forma resetear el GPS (detector de jammer) en caso de detectar jammer por más de 20 minutos.


# Martes 9 de Enero
Las pruebas en el auto del Angel detectaron el GPS es muy sensible dentro de la ciudad por lo que se va a probar con diferentes senisbilidades. Le entregué al Angel los siguientes GPS.
- ID 6098 High Sensitive.
- ID 5963 Medium Sensitive.
- ID 6582 Low Sensitive.

El día de hoy se espera instalar el 5963.

Además se prueba el conector del case y queda listo para fabricar 10 unidades.

# Viernes 5 de Enero
Se realizan pruebas de detección del Jammer para configurar el nuevo tiempo detección. Las condiciones fueron las siguientes:
- Jammer detrás del auto del Angel en terreno abierto a una distancia de 3 (m).
- El GPS detecta 2 minutos depués de encender el jammer.
- La detección duró 2 minutos y 30 segundos consecutivos.

En conclusión se configura el GPS con Timeout de 60 segundos con Pulse duration 0.  Se realizó la instalación en un camión Volvo antiguo(revisar modelo) y se hicieron las pruebas de funciomiento inicial. Todo resultío bién.
Por último se deja instalado un Anti-Jammer + GPS con alta sensibildad en el auto del Angel para probar el funcionamiento.
# Jueves 4 de Enero
Se realizan las pruebas con las primeras fallas. Los resultados fueron:
- El sensor de puerta es crítico. La puertda debe quedar bien cerrada.
- El detector de jammer del GPS es muy sensible.
# Miercoles 3 de Enero 2018
Se realiza la instalación en un camión y estamos a al espera de de las pruebas.
Falta instalar el Anti-Jammer en el auto del Angel y del Mauricio.
Se hace un checklist para la instalación.

# Meircoles 27 de Diciembre
Se realizaron pruebas en un camión, el resumen de las pruebas es:
## Harware
- VIN / GND / JAMIN / DOORIN / DOUT / DIN /JAMOUT OK !
- 1WIREOUT / 1WIREIN / 1WIREOUT SIN PROBAR

### Mejoras
- Agregar LED para indicar funcionamiento de cada Pin.
- Botón de reset.
## Softare
- Cuenta del jammer alert / reinicio de la puerta / mensaje led  OK !
### Mejoras
- Envíar señal de funcionamiento para monitrorear a través del GPS.
- Indicador en Plataforma web del estado del sensor.
- Lectura serial a través del smartphon.
## Por Haer
- Investigar funcioamiento de la detección del jammer.
- analizar espectro.
- Probar diferentes configuraciones del jammer.

# Miercoles  5 de Diciembre
Comienzo la pruebas de detección de jammer en contraste con el dispositivo teltonika. Al parecer el teltonika detecta el jammer cada 30 minutos. Voy revisar que el teletonika detecta al mismo tiempo que el Jammer lee para verificar que el jammer funcione bien.

# Martes 4 de dicimebre
Entrego el circuito al Cris para que haga la caja.

# Lunes 4 de Septiembre
Se realiza el armado de la nueva plataforma de prueba, la versión 2. Tuve problemas de conexión por lo que estuve todo el día arreglando y acortando cables. Importante es revisar las tierras y conectar todo firme, es decir, con soldadura. El ibutton no está conectado al GPS Teltónika por lo que el motor no va a iniciar. Todo está funcionando bien, para más detalles revisar el protocolo de funcionamiento. Ahora estoy probando el funcionamiento del Ibutton en el Arduino.
