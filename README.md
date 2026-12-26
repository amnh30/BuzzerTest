# Buzzer Test

Wiring test for a buzzer: toggles the buzzer pin on and off every 200 ms, giving
a continuous beep pattern. Used to check the buzzer and its driving transistor
before adding it to a larger circuit.

## Hardware

- Buzzer signal: PD5.
- Target: AVR ATmega32 at 8 MHz.

## Structure

- `Main.c` — the whole test: `MDIO_IntialPins()`, then PD5 high/low in a loop.
- `MDIO/` — the DIO driver used by every project in this series:
  `MDIO_Interface.h` (public API), `MDIO_Config.h`, `MDIO_Private.h`,
  `MDIO_Program.c` (implementation), plus its own `BIT_MATH.h` and `STD_Types.h`.
- `BIT_MATH.h`, `STD_Types.h` — copies of the same helpers at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

Or open the folder as an existing project in Microchip Studio 7 / AVR Eclipse.

## License

MIT, see [LICENSE](LICENSE).
