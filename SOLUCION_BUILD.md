# Solución de Errores de Compilación — paquete `ros2_mpu6050`

## Entorno

| Variable | Valor |
|---|---|
| SO | Ubuntu 22.04 (Jammy) — arm64 |
| ROS 2 | Humble |

---

## Diagnóstico

Al ejecutar el comando de compilación:

```bash
colcon build --packages-select ros2_mpu6050
```

Se producían los siguientes errores en todos los archivos fuente del paquete:

```
fatal error: i2c/smbus.h: No such file or directory
   11 | #include <i2c/smbus.h>
      |          ^~~~~~~~~~~~~
compilation terminated.
```

### Causa raíz

El archivo `include/ros2_mpu6050/mpu6050_hal.h` incluye la cabecera `<i2c/smbus.h>`, que pertenece al paquete de **desarrollo** de la librería I2C (`libi2c-dev`).

En el sistema estaba instalada únicamente la librería en tiempo de ejecución (`libi2c0`), pero **no el paquete de cabeceras** (`libi2c-dev`) necesario para compilar.

Problema secundario: el archivo `package.xml` no declaraba las dependencias de ROS 2 (`rclcpp`, `sensor_msgs`), lo que podría causar errores en entornos con resolución automática de dependencias (por ejemplo, `rosdep`).

---

## Solución paso a paso

### Paso 1 — Instalar las cabeceras de desarrollo I2C

```bash
sudo apt-get update
sudo apt-get install -y libi2c-dev
```

Este paquete instala el archivo `/usr/include/i2c/smbus.h` y los demás headers necesarios para compilar código que usa la interfaz I2C de Linux en espacio de usuario.

**Verificación:**

```bash
dpkg -l libi2c-dev
# Debe mostrar "ii" en la primera columna (instalado correctamente)

find /usr/include -name "smbus.h"
# Debe devolver: /usr/include/i2c/smbus.h
```

---

### Paso 2 — Agregar dependencias faltantes en `package.xml`

El archivo `package.xml` original no declaraba `rclcpp` ni `sensor_msgs`. Se agregaron como dependencias con la etiqueta `<depend>` (cubre build + exec):

**Antes:**
```xml
<buildtool_depend>ament_cmake</buildtool_depend>

<test_depend>ament_lint_auto</test_depend>
```

**Después:**
```xml
<buildtool_depend>ament_cmake</buildtool_depend>

<depend>rclcpp</depend>
<depend>sensor_msgs</depend>

<test_depend>ament_lint_auto</test_depend>
```

---

### Paso 3 — Compilar el paquete

Con el entorno ROS 2 activo, ejecutar desde la raíz del workspace:

```bash
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select ros2_mpu6050
```

**Salida esperada:**

```
Starting >>> ros2_mpu6050
Finished <<< ros2_mpu6050 [~10s]

Summary: 1 package finished [~11s]
```

---

### Paso 4 — Cargar el workspace compilado

```bash
source ~/ros2_ws/install/setup.bash
```

---

## Resumen de cambios

| Archivo | Cambio |
|---|---|
| Sistema (apt) | Instalado paquete `libi2c-dev` |
| `package.xml` | Agregadas dependencias `<depend>rclcpp</depend>` y `<depend>sensor_msgs</depend>` |

---

## Referencia rápida — dependencias de sistema requeridas

| Paquete apt | Proporciona | Requerido por |
|---|---|---|
| `libi2c-dev` | `<i2c/smbus.h>`, `<linux/i2c-dev.h>` | `mpu6050_hal.h` |
| `libi2c0` | librería `.so` en runtime | enlazado con `-li2c` |
