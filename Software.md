# Dependencias

Para instalar el software de control del hexápodo hacen falta las siguientes dependencias:

* **cmake (3.5 o superior)** (Requerido por YARP)
* **YARP** (De momento sólo funciona con el parche de [este fork](https://github.com/David-Estevez/yarp/tree/fix-batteryWrapper) [commit [415e5ae](https://github.com/David-Estevez/yarp/commit/415e5ae2daf4efbfcf76f46c217cc472bc61dde4)]. Esperando a que se acepte la [PR](https://github.com/robotology/yarp/pull/1583) para poder usar el oficial)
* **WiringOP**

# Uso de los dispositivos

Lo primero es inicializar la red de YARP: `yarpserver`


* Monitor de baterías (Dispositivo de pruebas):

```
yarpdev --device BatteryWrapper --period 1000 --name /bat --verbose --subdevice TestBatteryStatus --pins 1 2 3 4
```

* Monitor de baterías

```
yarpdev --device BatteryWrapper --period 1000 --name /bat --verbose --subdevice FourBarsBatteryStatus --pins 22 23 24 25
```