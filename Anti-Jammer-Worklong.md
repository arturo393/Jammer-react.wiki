Welcome to the Jammer-react Worklog!
# Lunes 2 de Mayo
### Antijammer
Se realizan los preparativos para pruebas de Urbantrans.
Se programa la nueva configuración del Antijammer.
### Caiquen
Se revisa la factibilidad de instalar en las máquinas de Movitec. El resumen

1. Komatsu no se puede leer.
2. Caterpillar tiene un código propietario y solo se podría leer RPM. Hay que probar. 
3. Volvo. Hay que probar.

Por otro lado estuve revisando el 775 y los datos se ven reflejados en Telemetría. 


# Miercoles 11 de Abril
### Caiquen
1. Se habla con Guala para revisar los datos de EcuMonitor. En EcuMonitor se encuentran los datos instantáneos de las rutas.
2. Se le presenta la Herramienta EcuMonitor para que revise los datos de combustible. Para nestor es más fácil y asertado manejar EcuMonitor.
3. Se habla con Nestor de Trlira y revisamos los datos del KBBF-14 y el KGWZ-14. Existen diferencias en los valores de 
 combustible que maneja Nestor, en donde se estaría cargando más de lo que se usa en ruta. Debido  a esto por lo que va a revisar 
# Martes 10 de Abril
### Antijammer
1. Se habla con Jesus de Teltonika para entender el funcionamiento del detector de Jammer.
2. Se comienza en el diseño del prototipo v2.
### Caiquen
1. Analizamos algunas rutas con TrLira y me di cuenta que tienen varias fallas en sus rutas. Los rendimientos no le dan parecidos. 
# Lunes 9 de Abril
### Antijammer 
1. Se instala en Urbantrans vehículo volvo CBVJ54 gps teltónika id 6411.
2. Se envía cotización a Fumax, PCBCart y a Elecrow.

### Caiquen 

1. Se revisan los datos de Petroleo de Trlira.
2. Se ingregan nuevos datos de viajes.
3. Los resultados no son concluyentes. 
4. El ción FJSX-67 dejó de marcar.




# Miercoles 4 de Abril

### Antijammer
1. Se cotiza en china cuanto cuesta producir 200 unidades del antijammer.
2. Se realizan preubas de detección. Se deja configurado como HIgh sensitive , Timeout = 20(s) porque la detección en la oficina dura 20 segundos.

### Caiquen
1. Se revisan con Edison y Nestor , las dieferencias de valores entre el sistema caiquen y e sistema de ellos.


# Martes 27 de marzo

### Antijammer 
1. Se realiza prueba en Gamboa.
2. Se habla con Jonathan, se le explica el sistema y se le muestra el funcionamiento con el jammer encendido.
3. Jonathan quedó satisfecho, le gusto el sistema y dijo que lo iba a hablar con sus jefes.

### Consideraciones
1. Qué pasa si el se enciende el jammer dentro del vehículo y nunca se abre la puerta? el vehiculo no se va a detener. 
2. Al parecer el tiempo de detección es el mismo pero varía según el GPS. Revisar esto en el laboratorio.
3. Jonathan ya no trabajará en Gamboa desde el Lunes, agendar otra reunión con Gamboa.

### Por hacer
1. Reprogramar algoritmo de detección para considerar el caso cuando no se abre la puerta y el jammer está encedido.
2. Revisar tiempo de detección de jammer de varios GPS.
3. Agendar reunión con Gamboa para mostrar nuevamente el sistema.

### Caiquen
1. Se revisa el FJSX-67 ID 1351 Syrus 2G. El GPS por alguna razón que desconozco estaba desconfigurada la conexión serial.
2. Se reconfigura y comienza a enviar los datos a la plataforma.

### Consideraciones
1. Hacer un manual de revisión para cuando los Caiquen fallen. Agregar que la conexión serial puede desconfigurarse y que se puede arreglar de forma remota.

### Por hacer 
1. Revisión del FJSX-67 ID 1351 Syrus 2G.

# Lunes 26 de marzo
### Antijammer
1. Se agenda una prueba en Gamboa para el martes 27 a las 14:00.
2. Se realizan pruebas con 9 GPS. Grupos de 3 con diferentes configuraciones: High Sensitive, Medium Sensitive y Low Sensitive.

### Consideraciones
1. Las pruebas aún no son concluyentes, el comportamiento de la detección es variable. 
2. No tengo mucho tiempo para hacer pruebas porque corto la señal y las personas no pueden trabajar.
3. Existen variaciones de detección entre modelos de GPS teltonika.
4. Aún no tengo claro como estandarizar la detección.

### Por hacer
1. Pruebas de detección durante mucho tiempo.
2. Agregar complejidad al algoritmo de jammer.

### Caiquen
1. Se revisa el Volvo FH 2018 patente KGWZ-14 ID 5963 Teltonika / KGWZ-14 QA ID 4757 Syrus 2G (tiene dos GPS). Los reportes son enviados con éxito a la plataforma.
2. Se revisa el Freighliner Cascadia patente KBBF-14 ID 6399 Teltonika / ID 6790 Syrus 2G. Los reportes son enviados con éxito a la plataforma.
3. Se instala en el Freighliner Cascadia FJSX-67 ID 1351 Syrus 2G. Dejó de enviar reportes desde el jueves 22.

### Por hacer
1. Revisar con Edison la validez de los datos.
2. Revisar conformidad de información entregada.
3. Constrastar datos de la plataforma con los de Trlira.
4. Revisar camión FJSX-67.


# Lunes 19 de marzo
### Caiquen
1. Se revisa el Volvo FH 2018 patente KGWZ-14 ID 5963 Teltonika / KGWZ-14 QA ID 4757 Syrus 2G (tiene dos GPS).
2. Se revisa el Freighliner Cascadia patente KBBF-14 ID 6399 Teltonika / ID 6790 Syrus 2G.
3. Se instala en el Freighliner Cascadia FJSX-67 ID 1351 Syrus 2G.
### Consideraciones
1. Algunos datos no se ven en la plataforma y se habla con Guala para que revise si están llegando bien a la base de datos.
2. Edison está al tanto del los camiones que tienen instalado el Caiquen. Quedamos en probar de aquí al Miercoles, si funciona y quedan satisfecho con el funcionamiento, Diego va a hablar con Juvenal para instalar a toda la flota (en los modelos que se pueda).

### Por hacer
1. Revisar que los datos lleguen a la base de datos.
2. Averiguar porque no se ven en el resumen.
3. Hacer el seguimiento de los vehiculos.
4. Cambiar el Gps ID 6790 a TRLira con el ID KBBF-14 QA.
5. Quitar el GPS Caiquen Prueba de TRLira.


# Jueves 15 de Marzo
### Caiquen
1. Se revisa el KGWZ-14 y está enviando datos a Telemetría.
2. Se habla con edison pero aún estoy en revisión de la plataforma.


# Miercoles 14 de Marzo
### Antijammer
1. Se trabaja en TRLira en el KGBT-17 ID 5571 debido a que Edison me dijo que la configuración estaba muy sensible.
2. Se realizaron pruebas de para escoger la mejor confiuración. Se ralizaron 3 intentos y los 3 se comportó como se esperaba. Al cuarto se comportó de forma inesperada. De todas formas hay detección.
3. Se dejó una configuración con Timeout = 30 (s) / Pulse With = 0 (s) / Low Sensitive lo que deja una poco menos sensible.

### Por hacer
1. Prubas de jammer en el laboratorio.

### Caiquen
1. Se realiza el seguimiento del Volvo FH 2018 KGWZ-14, los datos se ven en ECU Monitor pero no en Telemetría aún.
2. Realizamos pruebas en la oficina y con Harold nos dimos cuenta que el nuevo firmware de Caiquen agrega un campo más a los datos lo que provoca que estos no se guarden en la plataforma.
3. Se arregla el problema de los campos y se actualiza la plataforma.
4. Se realizan pruebas con la nueva plataforma y los datos se ven en Telemetría.
5. Estoy a la espera de que el camión KGWZ-14 se detenga y realize algún trayecto para se actualice en la plataforma. Aún no se actualiza.
### Consideraciones
1. Revisar los cambios en el firmware antes de realizar pruebas.

### Por Hacer
1. Hablar con Urbano por cambios de firmware.
2. Revisar camión KGWZ-14 en telemtría.
3. Explicar plataforma a Edison.

# Martes 13 de Marzo
Se trabaja en TrLira
- Mercedez Atego KGBT-17 gps Teltonika ID 5571.
- Volvo FH 2018 KGWZ-14 gps Teltonika ID 5963.

### Antijammer
1. Se realiza una revisión del KGBF-17 del funcionamiento Antijammer.
2. Se configura con Timeout = 0(s) / Pulse With = 0(s) / Low Sensitive para asegurar la detección.
3. Se agrega un buzzer para que suene cada vez que hay detección de jammer.
4. Se realizan pruebas detección. El jammer se detecta pero no como se espera.

#### Consideraciones
1. En la instalación que se hizo el jueves 8 de marzo no se instaló sensor de puerta en el copiloto. Recordar que el Antijammer debe funcionar con ambas puertas.
2. Al parecer no es el GPS teltonika el que se comporta extaño debido a que los tiempos de detección fueron similares al HKRT-77 con GPS teltonika ID 2768.
3. La instalación del Antijammer en Volvo FH 2018 KGWZ-14 ID 5963 está pendiente aún por que están probando si falla el corta corriente.
4. Se podría mover el buzzer al lado contrario donde se instaló el Antijammer para despistar al que roba.

#### Por hacer
1. Instalación de sensor de puerta HKRT-77 y cablear al Antijammer.
2. Mover el buzzer hacia el otro extremo del panel.
3. Revisar configuraciones Antijammer.

### Caiquen
1. Se realiza una instalación FH 2018 KGWZ-14 gps teltonika ID 5963.
2. Para la instalación se probaron diferentes gps Syrus 2G y dos tipos de Caiquen con la configuración completa.
3. La lectura en el coputador de los datos a través del caiquen fue exitosa.
4. El envió de datos falló con un Surys id ???.
5. Se instaló el GPS Surys id 4757 del Argossy BVZK-14 porque ese estaba seguro que estuvo enviando datos. Además el BVZK-14 quedó en pana y tiene otro GPS teltonika id 6519.
6. Se dejó instalado un Syrus 2g ID 4757 + Caiquen y Teltonika ID 5963. Los datos se leen en la plataforma en el módulo ECU Monitor.
7. Se habla con Harold para ver porque no se ven en el Módulo Telemetría. Nos vamos a juntar mañana en la oficina.

#### Consideraciones
1. LLevar un Syrus 2g ultra mega probado antes de realizar una instalación. Probar durante días que marque y que envíe datos de prueba de caiquen.
2. Los datos se ven en la cuenta de TRlira en camión con ID BVZK-14 porque no se ha realizado el cambio de nombre de GPS.

#### Por hacer
1. Revisar en plataforma porque no se ven los datos del Caiquien.
2. Realizar el seguimiento del envío de datos.


# Lunes 12 de Marzo

### Antijammer
Se trabaja en Gamboa en el camion Chevrolet NPR HKRT-77 con GPS teltonika ID 2768.
1. Se retira el teltonika ID 2768 porque dejó de enviar la posición y se cambia por el teltonika ID 6716.
2. Se instala Antijammer, led indicador de jammer y un boton de reset en caso de que el antijammer falle.
3. El lugar de instalación es detras del Cluster (detras del velocímertro).
4. La configuración del Antijammer es Timeout = 0(s) / Pulse With = 0(s) / Low Sensitive debido a que fue la única que pudo detectar Jammer. Tengo que revisar porque sucede esto, sepuede ser el Jammer que funciona mal cuando se calienta o el Teltonika que funciona diferente con firmware FMA1YX.01.28.07.Rev.00.
5. Se le explica a Jonatan el funcionamiento, queda conforme y queda pendiente el correo con explicación formal.
 protocolo Antijammer y los accesorios que trae.

#### Consideraciones
1. El sensor de puerta magnetico tuvo fallas en la instalación pero quedó bien. Este punto es crítico porque si el sensor de puerta queda suelto es posible que el motor del camión se detenga cuando en movimiento, esto es muy peligroso. Para esto necesitamos tener los sensores correctos.
2. El antijmmer o el gps se está comportando diferente a la ultima vez, tengo que realizar pruebas en el laboratorio.

#### Por hacer
1. Pruebas de Antijammer con 3 gps teltonika al mismo tiempo y registrar: Tiempo de detección/Distancia del jammer/iempo de aviso despues de apagar el jammer.
2. Enviar correo a Jonhatan o la persona encargada con explicación formal del Antijammer.
3. Pauta de pruebas de Jammer.
4. Revisión de la configuración del Antijammer, realizar pruebas de detección en el camión HKRT-77.
5. Comprar sensores de puerta de vehículo tipo pulsador.

### Caiquen
1. Se habla con Edison y está satisfecho con el funcionamiento desde el viernes. Me comenta que quiere seguir con las intalaciones y me pregunta como lo hacemos desde ahora. Le comneto esto a Diego y me dice que la plataforma que le mostré a Edison(Ecu monitor) es la antigua y no es lo que vendemos realmente (Telemetría). Que dejemos funcionando el módulo Telemetría unos días y que ahí el va a hablar con Juvenal por los temas comerciales.
2. Actualmente se están enviando datos que se pueden ver en el Módulo Ecu monitor (módulo antiguo).
3. Por alguna razón no se ven en el módulo Telemetría. Según yo es porque me falto agregar una configuración en el Caiquen.
2. Se recupera un Caiquen, el del FDPY-13.

#### Por Hacer
1. Arreglar configuración del Caiquen para envíe toda la información.
2. Explicarle a Edison la nueva plataforma y que la prueben durante 3 días.

# Miercoles 7 de Marzo
### Antijammer

1. Se realizó una instalación en un Mercedez Atego 084433 con teltonika id 6579 configuración 60(s) 0(s).Se instaló al lado izquierdo del voltante.
2. Faltó revisar funcionamiento.
3. Se instaló pushbotton más no  led.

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
