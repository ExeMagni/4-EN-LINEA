# 4 en línea

> **Estado:** ✅ Finalizado (2022)

Juego de 4 en línea con interfaz gráfica en Processing y controles físicos conectados a un Arduino. La comunicación entre ambos es por puerto serie a 9600 baudios.

## Contenido

| Carpeta | Descripción |
|---|---|
| `sketch_4_EN_LINEA_PROCESSING_1_3/` | Interfaz: tablero, fichas, turnos, detección de victoria, música y efectos |
| `Arduino 4 en linea/` | Firmware (PlatformIO): lectura de controles y lógica del juego |

## Uso

1. Cargar el firmware en el Arduino con PlatformIO.
2. Abrir el sketch en Processing e instalar la librería **Minim**.
3. Ajustar el puerto serie en `sketch_4_EN_LINEA_PROCESSING_1_3.pde`. Por defecto es `/dev/ttyACM0`; en Windows, `COMx`.
4. Ejecutar el sketch. Se abre en pantalla completa.
