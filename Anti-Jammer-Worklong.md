Welcome to the Jammer-react Worklog!
# Martes 6 de Marzo
#### Caiquen
Se trabaja en el BVZK-14 durante todala tarde Se probaron 3 GPS Syrus 2g de Safecar y 3 GPS Syrus 2G de TRLira. Se probaron 2 tipos de Caiquen.
Sólo se prueba la lectura del Caiquen con el nuevo, falta probar con el antiguo.
Se probó el envío de datos con los 5 GPS y solo los de Safecar recibieron los datos en al paltaforma. No todos los Syrus funcionan para el envío de datos.
Se revisa la plataforma para verificar los permisos de lectuca del Caiquien y a edison le faltaban los permisos para leer.

##### Por hacer
1. Lectura con caiquen viejo
2. Recuperar caiquen 13 y 14.
3. Cambiar privilegios Edison
4. Mover de lugar el GPS.
5. CAmbiar el GPS 6565 a TRlira.
6. Mostrar Avance de caiquen a edison para juvenal.



##### Antijammer
1. Se prueba la configuración antijammer 60(s) low sensitive.
2. No se detectó jammer con teltonika, revisar configuración.
3. Circuito JM funcioná OK.
4. Se instala un teltonika fma 120 ID 5571 en un camión KGBT-17.
5. Se instala un teltonika fma 120 ID 5963 en un camión KGWZ-14.
6. Arreglar configuración de GPS en plataforma. (Crear una nueva con SOS y antijammer).
7. Soldar pushbotton para reset.
8. Pauta para pruebas.

# Miercoles 28 de Febrero
#### Lab
* Se fabrica el cable serial. Verde TXD / Amarillo RXD / Nergro GND.
* Se revisa el camión Caiquen prueba y aún no funciona.
# Martes 27 de Febrero

#### Instalación
* Se trabaja en el camión BVZK-14 instalando un caiquén en el cable J1708(Verde/Naranjo).
* Se instala pelando el cable en la parte del piloto abajo a la izquierda detras el conector Deutch 9 pines.
* Se agregó un Syrus 2G ID 6597 y quedó en la plataforma de Trlira como "Caiquen pruebas".

#### Pruebas
##### Caiquen
* El error de la comunicación entre el Caiquén y el Syrus era que los jumpers para la comunicación RS232 estaban mal puestos. Al ponerlos correctamente la counicación funcionó y se vió reflejada en la plataforma.
* Al cambiar de empresa en la plataforma, el Caiquén por alguna extraña razón dejó de funcionar.
##### Antijammer
* Encendí el jammer y aproximadamente después de 3 minutos el motor lo detectó y como estaban las puertas abiertas el motor se detuvo.
* El botón de reinicio funcionó correctamente.
* El tiempo de 5 min de reinicio funcionó correctamente.

#### Problemas
* El caiquen dejó de funcionar. Reviar la conexión.
* Poner un cable más largo para la comunición serial para usar un solo Syrus.


# Miercoles 21 de Febrero
##### Lab
* Se actualiza el checklist de instalación y pruebas para comenzar los trabajos del antijammer. El tema del Caiquén está pendiente porque no tenemos más equipos.

#### Arreglos
* Se les quita la conexión del relé a los camiones FSBC-99, FTZJ-61 y FVBD-55; aún tienen antijammer.
* Se le retira el Antijammer al camión DKRG-82 y DCVL-31; se recupera el hardware.
* Pensaba que estaba el Caiquén esn el DCVL-31 pero me equivoqué. El DPLH-82 no tiene Caiquén. Es posible que el FYPD-13 tenga el Caiquén instalado, más no funcionando.

#### Instalación
* Camión modelo Freighliner Argossy  patente BVZK-14.
* Equipo Antijammer v1 con Teltonika ID 6599.
* Configuración 60(s)/Low Sensitive
* Sensor de puerta magnético N.C..
* Boton de reset para Antijammer.
* Lugar de instalación: Consola de techo, parte central.

## Problemas de Instalación
1. Encontrar el GPS dentro de un camión. Solución: Anotar Modelo/Patente/Lugar de instalación/fecha.
2. El sensor magnético de puerta no se puede atornillar por el espacio que hay. Solución: comprar s sensor de puerta de vehículo.
3. Asegurar energía eléctrica de la red para trabajar en el vehículo.Solución: Comprar alagardor.
4. Constante movimiento del camión. Solución: Estacionar el camión el sitio del lado.
5. Falta de GPS Syrus y Teltonika configurados. Solución: Pedir a Mauricio.
6. Falta de herramientas.


# Martes 20 de Enero
Se arregla el panel de pruebas y se ordena el trabajo. Planificamos para realizar instalaciones durante 1 mes. El objetivo será trabajar solo en camione que estén en Santiago para monitorear su funcioanmiento durante 1 mes. La cantidad de pruebas serán:
1. La primera semana, instalación de Antijammer y Caiquén con ayuda de B-Electronics.
2. La segunda semana , se hará un monitoreo diario del funcionamiento.
3. La tercera semana se haran pruebas día por medio.
4. La cuarta semana se hara solo una prueba.
5. Finalmente se realizara una prueba mensual.

Debido a la demanda de camiones de TRLira solo se tendra un camión para las pruebas. La instalación comenzara mañana Miercoles 21 de Feb.

# Lunes 19 de Enero
Se realiza una revisión del camión FSBC-99 Syrus ID 1351. El camión se detuvo repentinamente en la carretera. Mi hipotesis es que el Syrus 2G, bajo ciertas condiciones desconocidas, detecta jammer por mucho tiempo (incluso horas) lo que hace que el protocolo antijmmer funcione por horas. Para evitar este problema, agregué el GPS por un Teltonika FMA con la configuración Low Sensitive + 90 (s) con el antijammer. Cuando fuí a instalar me di cuenta que sensor de puerta no conmutaba y estaba pegado en 28 volts aproximadamente. Debido  a esta razón decidí no conectar el antijammer y solo actualizar la configuración del Syrus ID 1351 a la utlima versión. El Syrus ID 1351 dejo de actualizar a las 13:00 del 19/2/2018 ,justo al momento de la invertención. Mi hipotesis que conecté mál la tierra y tengo que revisarla.

Debido a todos los problemas de instalación, tuve una reunión con Harold para coordinar nuevos trabajos de instalación con una planificación.

Para solucionar los problemas se proponen los siguientes desarrollos:
1. Agregar un boton de reseteo del Antijammer en caso de que el jammer se quede estancado se pueda encender cuando las puertas están cerradas.
2. En el software agregar una rutina que verifique si el jammer ha estado más de 20 min funcionando y que deshabilite el protocolo antijammer durante 10 minutos.
3. De alguna forma resetear el GPS (detector de jammer) en caso de detectar jammer por más de 20 minutos.
4. Revisar la velocidad del vehículo para apagar el motor (por seguridad). Revisar una velocidad segura.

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
