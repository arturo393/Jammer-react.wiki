
# Introducción
Resumen de la lista de materiales necesarios la instalación, pruebas para revisar el funcionamiento y errores comunes.



# Materiales para la instalación

* [ ] GPS teltonika.
* [ ] Anti-Jammer.
* [ ] Ramal para GPS y Anti-Jammer.
* [ ] Herramientas para instalación en vehículos.
* [ ] Interruptor/Pulsador doble parala energía Anti-Jammer.
* [ ] Sensor de puerta ( Puerta Cerrada = Negativo : Puerta Abierta = Abierto)
* [ ] Relé Corta Corriente
* [ ] Led 12 volt.
* [ ] Plano de instalación de Corta corriente
* [ ] Plano de cables de Anti-Jammer
* [ ] Plano de cables del GPS.
* [ ] Jammer.
* [ ] Inversor para Jammer.

# Para la instalación Instalación

- [ ] Configurar GPS Teltonika con detección de Jammer (ver carpeta Teltonika >> Configuraciones >> FMA Empresas 1.1.28.2 y detección jamming.xml).
- [ ] Configurar Antijammer a la última versión.
- [ ] Instalar sensor de puerta NC.
- [ ] Instalar Interruptor/Pulsador doble para la energía del Antijammer dentro de la cabina del chofer.
- [ ] Instalar LED de 12 volt entre positivo y salida Jammer de teltonika.
- [ ] Ubicar cable positivo.
- [ ] Ubicar cable negativo.
- [ ] Ubicar cable pulsador positivo y negativo.
- [ ] Ubicar cable corta corriente.
- [ ] Ubicar cable sensor de puerta.
- [ ] Unir cables.

# Para las pruebas
- [ ] Monitorear con terminal teltonika.
- [ ] Monitorear con terminal Antijammer.
- [ ] Encender Antijammer a una distancia máxima de 10 [m].
- [ ] Revisar los monitores hasta que indique detección de jammer.
- [ ] Probar con la puerta del piloto y copiloto durante la alerta de jammer.
- [ ] Cerrar las puertas y sin apagar el Jammer, presionar el Pulsador del Antijammer. Revisar que el motor pueda encender.
- [ ] Apagar el Jammer y esperar 5 [min] después del término de la alerta Jammer. Revisar que el vehículo encienda.

# Protocolo Antijammer
1. Se revisa si hay Jammer constantemente.
2. Si se detecta Jammer por más de 90 (s) consecutivos, se activa la alerta de Jammer. De lo contrario no se activa la alerta de Jammer.
3. La alerta de Jammer se mantiene activa durante la detección de más de 90 (s) y se mantiene activa durante 90 (s) d más desde la ultima detección.
4. Si durante el período de alerta de Jammer se abre cualquier puerta del vehículo, el motor del vehículo se apaga y queda deshabiltiado para el encendido.
5. Mientras el vehículo se encuentre en alerta de Jammer en vehículo no podra encender.
6. Una vez terminada la alerta de Jammer, se esperará por 5 minutos para habilitar el ecendido del vehículo.

# Errores Comunes
1. GPS no detecta Jammer.
2. La detección puede ser muy sensible.

# Consideraciones
