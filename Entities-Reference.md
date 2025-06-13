# Entities Reference

Complete reference for all entities created by the Volcano Hybrid integration.

## Climate Entity

### `climate.volcano_hybrid`
Main temperature control entity

**Features:**
- Set target temperature (40-230°C)
- Turn heating on/off
- View current temperature
- HVAC modes: Off, Heat

**Attributes:**
- Current temperature
- Target temperature
- HVAC mode
- Supported features

## Fan Entity

### `fan.volcano_hybrid_fan`
Fan control with timer support

**Features:**
- Turn fan on/off
- Timer-based operation
- Duration control via service calls

**Attributes:**
- Is on/off
- Supported features

## Sensors

### Temperature Sensors

#### `sensor.volcano_current_temperature`
- **Type**: Temperature sensor
- **Unit**: °C
- **Update**: Real-time during active use
- **Range**: 0-300°C

#### `sensor.volcano_target_temperature`
- **Type**: Temperature sensor  
- **Unit**: °C
- **Update**: When changed
- **Range**: 40-230°C

### Status Sensors

#### `sensor.volcano_heat_status`
- **Type**: Status sensor
- **Values**: "On" / "Off"
- **Icon**: Dynamic fire icon
- **Update**: Real-time

#### `sensor.volcano_fan_status`
- **Type**: Status sensor
- **Values**: "On" / "Off"
- **Icon**: Dynamic fan icon
- **Update**: Real-time

#### `sensor.volcano_connection_status`
- **Type**: Status sensor
- **Values**: "Connected" / "Disconnected"
- **Update**: Every update cycle

### Device Information

#### `sensor.volcano_ble_firmware_version`
- **Type**: Firmware version
- **Format**: "X.X.X"
- **Update**: On connection

#### `sensor.volcano_firmware_version`
- **Type**: Device firmware
- **Format**: "X.X.X"
- **Update**: On connection

#### `sensor.volcano_serial_number`
- **Type**: Device identifier
- **Format**: Alphanumeric
- **Update**: On connection

#### `sensor.volcano_total_operation_time`
- **Type**: Duration sensor
- **Format**: "Xd Yh Zm" (e.g., "5d 14h 23m")
- **Update**: Every 10 minutes
- **Note**: Combines hours and minutes into readable format

### Session Statistics

#### `sensor.volcano_sessions_today`
- **Type**: Counter
- **Unit**: sessions
- **Reset**: Automatic at midnight
- **Tracking**: Heat on → temp reached → session end

#### `sensor.volcano_total_sessions`
- **Type**: Counter
- **Unit**: sessions
- **Persistent**: Across restarts
- **Tracking**: Lifetime session count

#### `sensor.volcano_last_session_duration`
- **Type**: Duration
- **Unit**: minutes
- **Format**: Decimal (e.g., 12.5)
- **Update**: After each session

#### `sensor.volcano_average_session_duration`
- **Type**: Duration
- **Unit**: minutes
- **Calculation**: Rolling average of last 100 sessions
- **Format**: Decimal (e.g., 8.7)

#### `sensor.volcano_time_since_last_use`
- **Type**: Duration
- **Format**: Human-readable (e.g., "2 hours ago")
- **Update**: Continuous
- **Reset**: On session start

## Number Entities

### `number.volcano_fan_timer`
- **Type**: Timer duration
- **Range**: 5-300 seconds
- **Step**: 5 seconds
- **Default**: 36 seconds
- **Usage**: Fan auto-off duration

### `number.volcano_screen_brightness`
- **Type**: Brightness percentage
- **Range**: 0-100%
- **Step**: 10%
- **Default**: 70%
- **Usage**: Display brightness control

## Entity Attributes

Most entities include additional attributes:

```yaml
# Example attributes
state_class: measurement
device_class: temperature
unit_of_measurement: "°C"
friendly_name: "Volcano Current Temperature"
device_info:
  identifiers: [["volcano_hybrid", "XX:XX:XX:XX:XX:XX"]]
  name: "Volcano Hybrid"
  manufacturer: "Storz & Bickel"
```

## Using Entities in Automations

### Basic Usage
```yaml
# Check if heating
- condition: state
  entity_id: sensor.volcano_heat_status
  state: "On"

# Get session count
- service: notify.mobile_app
  data:
    message: "Sessions today: {{ states('sensor.volcano_sessions_today') }}"
```

### Advanced Usage
```yaml
# Template sensors
- sensor:
    - name: "Volcano Status Summary"
      state: >
        {% if is_state('sensor.volcano_heat_status', 'On') %}
          Heating to {{ states('sensor.volcano_target_temperature') }}°C
        {% elif is_state('sensor.volcano_fan_status', 'On') %}
          Fan running
        {% else %}
          Idle ({{ states('sensor.volcano_time_since_last_use') }})
        {% endif %}
```

## Entity Naming Convention

All entities follow the pattern:
- **Domain**: `volcano_hybrid`
- **Format**: `{platform}.volcano_hybrid_{entity_name}`
- **Example**: `sensor.volcano_hybrid_current_temperature`

For troubleshooting entity issues, see **[Troubleshooting](Troubleshooting)**.