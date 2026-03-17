# Configuración Recomendada del MPU6050 para Odometría

## Contexto: por qué importa la configuración

El MPU6050 entrega datos crudos del giroscopio y acelerómetro directamente desde sus ADCs internos. Estos datos presentan dos fuentes de error que afectan directamente la calidad de la odometría:

1. **Ruido de alta frecuencia**: vibraciones mecánicas del robot, ruido eléctrico del bus I2C, y ruido cuantización del ADC. Aparece como variaciones rápidas e impredecibles en cada muestra.
2. **Bias (deriva)**: offset sistemático en el valor de reposo. Se reduce con calibración.

Sin filtrado, integrar datos ruidosos para obtener velocidad o posición acumula el error rápidamente, haciendo la odometría inutilizable en segundos.

---

## Filtrado disponible en el MPU6050

### Filtro hardware: Digital Low Pass Filter (DLPF)

El MPU6050 implementa internamente un filtro paso-bajos digital configurable mediante el registro `CONFIG` (0x1A), campo `DLPF_CFG`. Este filtro se aplica **antes** de que los datos salgan por I2C, por lo que no consume recursos del procesador.

Cuando el DLPF está activo (`dlpf_cfg` ≥ 1), la frecuencia interna de muestreo del giroscopio pasa de **8 kHz a 1 kHz**, y los datos son promediados internamente por el filtro antes de ser accesibles.

| `dlpf_cfg` | BW Acelerómetro | BW Giroscopio | Fs interna | Uso recomendado |
|:---:|---:|---:|---:|---|
| 0 | 260 Hz | 256 Hz | 8 kHz | Aplicaciones de muy alta frecuencia, sin filtrado |
| 1 | 184 Hz | 188 Hz | 1 kHz | Filtrado leve |
| **2** | **94 Hz** | **98 Hz** | **1 kHz** | **Odometría / uso general** |
| 3 | 44 Hz | 42 Hz | 1 kHz | Robots lentos, mayor suavizado |
| 4 | 21 Hz | 20 Hz | 1 kHz | Aplicaciones de baja dinámica |
| 5 | 10 Hz | 10 Hz | 1 kHz | — |
| 6 | 5 Hz | 5 Hz | 1 kHz | Filtrado máximo |

> **Nota importante:** Bajar `publish_rate_hz` **no filtra los datos**. Solo reduce el número de muestras ruidosas publicadas. El filtrado real ocurre habilitando el DLPF en el hardware.

### Frecuencia de muestreo hardware (SMPLRT_DIV)

El registro `SMPLRT_DIV` (0x19) divide la frecuencia interna del giroscopio para obtener la tasa de muestreo real disponible:

$$\text{Sample Rate} = \frac{\text{Gyro\_Output\_Rate}}{1 + \text{SMPLRT\_DIV}}$$

- Con `dlpf_cfg=0`: Gyro_Output_Rate = **8000 Hz**
- Con `dlpf_cfg=1..6`: Gyro_Output_Rate = **1000 Hz**

---

## Configuración recomendada

### Parámetros

| Parámetro | Valor | Justificación |
|---|---|---|
| `dlpf_cfg` | **2** | Ancho de banda 98 Hz — elimina ruido sin afectar la dinámica del robot |
| `sample_rate_div` | **1** | 1000/(1+1) = **500 Hz** de muestreo hardware |
| `publish_rate_hz` | **200** | Publica a 200 Hz en ROS 2, suficiente para EKF/odometría |
| `clock_src` | **1** | PLL con referencia del giroscopio X — más estable que el oscilador interno |

### Razonamiento

- **¿Por qué `dlpf_cfg=2` y no mayor?** Un ancho de banda de 98 Hz preserva todas las dinámicas relevantes de un robot móvil (que raramente supera 20–30 Hz de movimiento real) y elimina la mayor parte del ruido mecánico y eléctrico. Valores de DLPF más altos (3–6) introducen latencia de fase apreciable que degrada la estimación de orientación.
- **¿Por qué 500 Hz hardware y 200 Hz publicación?** Tener el hardware muestreando más rápido que la publicación garantiza que siempre hay datos frescos disponibles. 200 Hz es el estándar para fusión de sensores en ROS 2 (`robot_localization`, Nav2 EKF), ofreciendo más que suficiente resolución temporal para odometría precisa.
- **¿Por qué no menos de 200 Hz?** Por debajo de 100 Hz la integración del giroscopio comienza a acumular error de paso temporal notable. 200 Hz es el punto de equilibrio entre carga de CPU/bus y precisión de odometría.

---

## Implementación

### Paso 1 — Editar `config/params.yaml`

```yaml
mpu6050_sensor:
  ros__parameters:
    i2c_device: "/dev/i2c-7"
    i2c_address: 0x68

    clock_src: 1        # PLL con referencia giroscopio X
    dlpf_cfg: 2         # Filtro hardware 98 Hz (ancho de banda)
    sample_rate_div: 1  # 1000 Hz / (1+1) = 500 Hz muestreo hardware
    publish_rate_hz: 200 # 200 Hz publicación ROS 2

    gyro_fs_sel: 0      # ±250 °/s
    accel_afs_sel: 0    # ±2 g

    gyro_x_offset: 0.0
    gyro_y_offset: 0.0
    gyro_z_offset: 0.0
    accel_x_offset: 0.0
    accel_y_offset: 0.0
    accel_z_offset: 0.0
```

### Paso 2 — Compilar e instalar

```bash
cd ~/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --packages-select ros2_mpu6050
source install/setup.bash
```

> **Nota:** Cambios en `params.yaml` únicamente no requieren recompilar. Sin embargo, para que la instalación copie el archivo actualizado al directorio `share/`, sí es necesario volver a compilar (`colcon build`).

### Paso 3 — Ejecutar

```bash
ros2 launch ros2_mpu6050 ros2_mpu6050.launch.py
```

Salida esperada en consola:
```
MPU6050 on /dev/i2c-7 @ 0x68 | DLPF: 2 | HW sample rate: 500Hz | Publish rate: 200Hz
```

### Paso 4 — Verificar frecuencia de publicación

```bash
# En otra terminal
source ~/ros2_ws/install/setup.bash
ros2 topic hz /imu/mpu6050
```

Salida esperada: `average rate: ~200.000`

### Paso 5 — Calibración de offsets (opcional pero recomendado)

Con el sensor en reposo sobre una superficie nivelada:

```bash
ros2 run ros2_mpu6050 ros2_mpu6050_calibrate
```

Copiar los valores resultantes en los campos `*_offset` de `params.yaml`.

---

## Comparativa de configuraciones

| Configuración | `dlpf_cfg` | Hz publicación | Ruido | Latencia filtro | Uso ideal |
|---|:---:|:---:|---|---|---|
| Alta frecuencia (anterior) | 0 | 500 Hz | Alto | 0 ms | Registro de vibraciones |
| **Odometría (actual)** | **2** | **200 Hz** | **Bajo** | **~4 ms** | **Fusión de sensores / Nav** |
| Máximo filtrado | 3 | 100 Hz | Muy bajo | ~10 ms | Robots lentos |

---

## Integración con `robot_localization` (Nav2)

En el archivo de configuración del EKF (`ekf.yaml`), referenciar el topic y ajustar la frecuencia:

```yaml
ekf_filter_node:
  ros__parameters:
    frequency: 50.0          # Frecuencia del filtro EKF (Hz)
    sensor_timeout: 0.1

    imu0: /imu/mpu6050
    imu0_config: [false, false, false,   # x, y, z position
                  true,  true,  true,    # roll, pitch, yaw
                  false, false, false,   # vx, vy, vz
                  true,  true,  true,    # vroll, vpitch, vyaw
                  true,  true,  true]    # ax, ay, az
    imu0_differential: false
    imu0_relative: true
    imu0_queue_size: 10
```
