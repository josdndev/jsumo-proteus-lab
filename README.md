# Laboratorio Interactivo JSumo (`XMotion Mega V2`)

Este directorio contiene el laboratorio web interactivo creado a medida para que tus estudiantes practiquen el cableado de las **11 borneras de sensores y 3 borneras de potencia** de la placa **JSumo XMotion Mega V2**, prueben los sensores digitales en tiempo real y visualicen la táctica completa en el Dohyo.

## 1. Abrir la Aplicación Web del Laboratorio

Abre directamente en cualquier navegador el archivo:
- [`lab/index.html`](./index.html)

Incluye tres módulos:
1. **Armado del Circuito (`XMotion Mega V2`):** Entrenador interactivo donde los alumnos asignan cada sensor (`3× JS200XF`, `3× JS40F`, `4× ML2`, `1× MicroStart`, `Motores Titan 12V 500RPM` y `Batería OVONIC 3S`) a su bornera correspondiente y verifican el código de colores industrial de JSumo (**Marrón = +5V**, **Azul = GND**, **Negro = Señal OUT**).
2. **Simulador de Dohyo y Táctica en Vivo:** Simulador interactivo con el control remoto **MicroStart**, los 3 **DIP switches tácticos** de la placa, los haces de **200 cm (`JS200XF`)** y **40 cm (`JS40F`)**, los **4 sensores de borde (`ML2`)** y telemetría PWM de los motores.
3. **Código Arduino Leonardo (`ATmega32U4`) listo para subir o simular en Wokwi.**

## 2. Plataformas Web Complementarias

- **[Wokwi (Arduino Leonardo / ATmega32U4)](https://wokwi.com/projects/new/arduino-leonardo):** Soporta el mismo microcontrolador (`ATmega32U4`) de la **XMotion Mega V2**. Puedes pegar el código de la pestaña 3 de `lab/index.html` y usar el archivo [`lab/wokwi/diagram.json`](./wokwi/diagram.json).
- **[Cirkit Designer](https://app.cirkitdesigner.com):** Ideal para documentar visualmente el mazo de cables en el navegador.
