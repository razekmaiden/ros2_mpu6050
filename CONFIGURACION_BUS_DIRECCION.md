# Configuración del Bus I2C y Dirección del Sensor MPU6050

## Resumen de cambios

El paquete ha sido actualizado para permitir configurar el bus I2C y la dirección del sensor medianteparámetros ROS 2. También se añadió soporte para variantes del MPU6050 que devuelven `0x70` en lugar de `0x68` en el registro WHO_AM_I.

---

## Cambios realizados

### 1. Archivos modificados

#### a) `config/params.yaml`

Se agregaron dos nuevos parámetros de configuración:

```yaml
mpu6050_sensor:
  ros__parameters:
    # I2C device and address configuration
    i2c_device: "/dev/i2c-7"
    i2c_address: 0x68
    
    # ... resto de parámetros
```

**Significado:**
- `i2c_device`: ruta del dispositivo I2C (por defecto era `/dev/i2c-1`)
- `i2c_address`: dirección hexadecimal del sensor en el bus I2C

---

#### b) `src/mpu6050_node.cpp`

**Cambios:**

1. **Declaración e inicialización de parámetros I2C**

   Ahora se declaran y leen los parámetros antes de crear el objeto `Mpu6050`:

   ```cpp
   // Declare I2C parameters
   this->declare_parameter<std::string>("i2c_device", "/dev/i2c-1");
   this->declare_parameter<int>("i2c_address", 0x68);

   // ... otros parámetros ...

   // Create device with I2C parameters
   std::string i2c_device = this->get_parameter("i2c_device").as_string();
   int i2c_address = this->get_parameter("i2c_address").as_int();
   mpu6050_dev_ = std::make_unique<Mpu6050>(i2c_device, i2c_address);

   RCLCPP_INFO(this->get_logger(), 
               "MPU6050 sensor initialized on device '%s' at address 0x%02x", 
               i2c_device.c_str(), i2c_address);
   ```

2. **Logging informativo**

   El nodo ahora registra en el logger de ROS 2 el dispositivo y dirección utilizados.

---

#### c) `include/ros2_mpu6050/mpu6050.h`

**Cambios en constantes:**

Se agregó soporte para variantes del MPU6050:

```cpp
static constexpr std::uint8_t WHO_AM_I_VAL                    = 0x68;
static constexpr std::uint8_t WHO_AM_I_VAL_ALT                = 0x70;  // Alternative value for some clones/variants
```

---

#### d) `src/mpu6050.cpp`

**Cambios en inicialización:**

Se actualiza la validación del dispositivo para aceptar ambos valores posibles (0x68 y 0x70):

```cpp
if(Mpu6050Hal::MPU6050_OK == ret && (dev_id == WHO_AM_I_VAL || dev_id == WHO_AM_I_VAL_ALT))
{
    std::cout << "MPU6050 initialization successful" << std::endl;
}
else
{
    std::cerr << "MPU6050 initialization failed!" << std::endl;
}
```

---

## Cómo usar

### Cambiar el bus I2C

Edita `config/params.yaml` y cambia el valor de `i2c_device`:

```yaml
i2c_device: "/dev/i2c-7"    # Cambiar de i2c-1 a i2c-7
```

Posibles valores (depende del hardware):
- `/dev/i2c-0` a `/dev/i2c-n`

Para encontrar en qué bus está tu sensor:

```bash
i2cdetect -l          # Lista todos los buses
i2cdetect -y -r 7     # Detecta dispositivos en bus 7
```

### Cambiar la dirección I2C

Edita `config/params.yaml` y cambia el valor de `i2c_address`:

```yaml
i2c_address: 0x68    # Valor hexadecimal de la dirección
```

Posibles direcciones del MPU6050:
- `0x68` - cuando el pin AD0 está en GND
- `0x69` - cuando el pin AD0 está en VCC

Para verificar la dirección de tu sensor:

```bash
i2cdetect -y -r 7    # Muestra todas las direcciones detectadas en el bus 7
```

---

## Compilación y ejecución

Después de realizar cambios en `config/params.yaml`, recompila y ejecuta:

```bash
cd ~/ros2_ws
source /opt/ros/humble/setup.bash

# Recompila (opcional, solo si cambias código)
colcon build --packages-select ros2_mpu6050

# Carga el workspace compilado
source install/setup.bash

# Ejecuta el paquete
ros2 launch ros2_mpu6050 ros2_mpu6050.launch.py
```

---

## Validación

Una vez que el nodo esté ejecutándose, verifica que el sensor está publicando datos:

```bash
# En otra terminal
source ~/ros2_ws/install/setup.bash
ros2 topic echo /imu/mpu6050
```

Deberías ver mensajes de tipo `sensor_msgs/msg/Imu` con:
- `linear_acceleration` (aceleración en m/s²)
- `angular_velocity` (velocidad angular en rad/s)

---

## Especificación de hardware utilizada

| Parámetro | Valor | Notas |
|---|---|---|
| Bus I2C | `/dev/i2c-7` | Detectado con `i2cdetect` |
| Dirección | `0x68` | Estándar: pin AD0 en GND |
| Dispositivo detectado | MPU6050 (ID: 0x70) | Variante/clone del MPU6050 |

---

## Referencia: Configuración por defecto vs Configuración actual

| Aspecto | Por defecto | Configurado |
|---|---|---|
| Bus I2C | `/dev/i2c-1` | `/dev/i2c-7` |
| Dirección | `0x68` (hardcoded) | `0x68` (parametrizable) |
| WHO_AM_I validación | Solo 0x68 | 0x68 ó 0x70 |
| Logging | No informaba | Registra device/address |

---

## Troubleshooting

### "MPU6050 initialization failed!"

1. **Verifica que el sensor está conectado:**
   ```bash
   i2cdetect -y -r 7    # Reemplaza 7 con tu bus
   ```

2. **Verifica permisos de I2C:**
   ```bash
   groups                 # Debe incluir "i2c"
   ls -la /dev/i2c-7     # Permiso: crw-rw---- ... i2c
   ```

3. **Verifica los parámetros en `config/params.yaml`:**
   - ¿`i2c_device` corresponde al bus correcto?
   - ¿`i2c_address` coincide con lo detectado en i2cdetect?

### Los datos del sensor no parecen correctos

1. Calibra los offsets en `config/params.yaml`:
   ```yaml
   accel_x_offset: 0.0
   accel_y_offset: 0.0
   accel_z_offset: 0.0
   gyro_x_offset: 0.0
   gyro_y_offset: 0.0
   gyro_z_offset: 0.0
   ```

2. Ejecuta la herramienta de calibración (si existe):
   ```bash
   ros2 run ros2_mpu6050 ros2_mpu6050_calibrate
   ```
