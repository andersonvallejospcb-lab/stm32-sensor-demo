# STM32 Sensor Demo – I2C + Low Power

Proyecto de ejemplo para una placa STM32 Nucleo que lee un sensor I2C y envía datos por UART.

## Objetivo

Mostrar una estructura básica de firmware para:
- Inicialización de reloj, GPIO, I2C y UART
- Lectura periódica de un sensor
- Envío de datos al PC
- Uso de modos de bajo consumo (sleep)

## Herramientas

- STM32CubeMX + STM32CubeIDE
- Placa Nucleo (ej. STM32F4xx o similar)

## Estructura

- `Core/Src/main.c` – lógica principal
- `Core/Inc` – cabeceras
- `Drivers` – HAL de ST
