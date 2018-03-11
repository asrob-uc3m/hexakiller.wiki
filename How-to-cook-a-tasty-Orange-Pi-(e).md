**Nota:** el modelo concreto de placa que se describe aquí es una [Orange Pi Lite](https://linux-sunxi.org/Orange_Pi_Lite).

## Alimentación 
La Orange Pi se alimenta por el puerto jack a 5V. El USB hembra es un OTG y **NO** alimenta a la placa.

## Comunicación
La Orange Pi emula un puerto serie a través del USB OTG. EL baudrate del puerto funciona a 115200 baudios. El user es `asrob`.

Una vez conectado al dispositivo, se puede configurar el WiFi con la herramienta `nmtui`.

## Pines

![pinout](https://user-images.githubusercontent.com/1451819/35337427-7588bc26-011b-11e8-86da-c09966923d58.png)

[Fuente](https://www.ordinoscope.net/index.php/Electronique/MCUs/Orange_Pi/Orange_Pi_Lite)

## Uso de los GPIOs
### WiringPi
La forma más sencilla de usar los GPIOs es usando la librería [WiringPi](http://www.orangepi.org/Docs/WiringPi.html), cuyas instrucciones de instalación se encuentran [aquí](https://diyprojects.io/orange-pi-armbian-install-wiringop-library-wiringpi-equivalent/). El código de WiringPi para OrangePi se puede encontrar en [GitHub](https://github.com/zhaolei/WiringOP).

### WiringPi desde terminal (CLI)
WiringPi nos proporciona la utilidad `gpio` que nos permite escribir o leer a los GPIOs usando la terminal. A continuación unos comandos de ejemplo (cambiar `<pin>` por el pin que queramos usar):
```bash
# Configurar GPIO como salida
gpio mode <pin> out

# Escribir un valor como salida
gpio write <pin> 1 
gpio write <pin> 0

# Configurar GPIO como entrada
gpio mode <pin> in

# Leer un valor
gpio read <pin>
```

Más info [aquí](http://wiringpi.com/the-gpio-utility/)

### WiringPi en un programa de C++
Ejemplo mínimo para leer GPIOs desde un programa de C++:

```cpp
#include <wiringPi.h>
#include <stdio.h>
#include <unistd.h>

int main() 
{
  int pin[4] = {25, 34, 23, 22};

 wiringPiSetup(); //-- You need to call this or it doesn't work

  // Outputs
  for (int i = 0; i<4;i++)
  {
          pinMode(pin[i], INPUT);
  }

  while(1) {
          int values[4] = {-1,-1,-1,-1};  
          for (int i = 0; i<4; i++)
          {
                  values[i] = digitalRead(pin[i]);
          }
          printf("Values read: %d, %d, %d, %d\n", values[0], values[1], values[2], values[3]);
          usleep(1000);
  }
}
```
Para compilar este ejemplo, usar el siguiente comando: ` gcc -Wall -o test test.cpp -lwiringPi`

**Importante**: para que el WiringPi funcione, es importe que la llamada a `wiringPiSetup()` esté en el código.
