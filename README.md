# SERIAL_RPI_TEST

Sketch de Arduino para establecer una comunicación serie bidireccional, ideal para conectar con dispositivos como una Raspberry Pi.

## Características

- **Comunicación Bidireccional**: Reenvía datos desde el monitor serie (USB) al puerto de comunicación y viceversa.
- **Configurable**: Permite elegir fácilmente entre `HardwareSerial` (UART por hardware) y `SoftwareSerial` (UART por software).

## Configuración

Para cambiar entre el modo de comunicación por hardware o por software, abre el archivo `SERIAL_RPI_TEST.ino` y edita las siguientes líneas al principio del código:

### Usar HardwareSerial (Modo por defecto)

Asegúrate de que la línea `#define USE_SOFTWARE_SERIAL` esté comentada.

```cpp
// Descomenta la siguiente línea para usar SoftwareSerial en lugar de HardwareSerial
// #define USE_SOFTWARE_SERIAL
```

Puedes configurar qué puerto `HardwareSerial` y qué pines utilizar:

```cpp
#define HW_SERIAL_PORT 2 // UART2
#define HW_SERIAL_RX_PIN 26
#define HW_SERIAL_TX_PIN 27
```

### Usar SoftwareSerial

Descomenta la línea `#define USE_SOFTWARE_SERIAL`.

```cpp
// Descomenta la siguiente línea para usar SoftwareSerial en lugar de HardwareSerial
#define USE_SOFTWARE_SERIAL
```

Puedes configurar los pines que se usarán para la comunicación por software:

```cpp
#define SOFTWARE_SERIAL_RX_PIN 10
#define SOFTWARE_SERIAL_TX_PIN 11
```

**Nota**: `SoftwareSerial` puede ser inestable a velocidades de baudios altas. Se ha configurado a `9600` por defecto.


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (CC BY-NC 4.0) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
