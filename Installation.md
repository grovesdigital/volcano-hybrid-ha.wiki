# Installation Guide

## Prerequisites

- Home Assistant 2023.1 or higher
- Bluetooth Low Energy (BLE) support on your HA host
- Storz & Bickel Volcano Hybrid device

## Installation Methods

### Method 1: Manual Installation

1. **Download the Integration**
   ```bash
   cd /config/custom_components/
   git clone https://github.com/grovesdigital/volcano-hybrid-ha.git volcano_hybrid
   ```

2. **Restart Home Assistant**
   - Settings → System → Restart

3. **Add the Integration**
   - Settings → Devices & Services → Add Integration
   - Search for "Volcano Hybrid"
   - Follow the setup wizard

### Method 2: HACS Installation (Future)

*HACS support coming soon!*

1. Open HACS in Home Assistant
2. Go to "Integrations"
3. Search for "Volcano Hybrid"
4. Install and restart Home Assistant

## Setup Process

### Automatic Discovery

If your Volcano is powered on and discoverable:

1. Turn on your Volcano Hybrid
2. The integration should automatically discover it
3. Follow the configuration prompts
4. Enter any required settings

### Manual Setup

If automatic discovery doesn't work:

1. **Find MAC Address**
   - Check your system's Bluetooth settings
   - Use the included `getMacAddress.py` script
   - Format: `XX:XX:XX:XX:XX:XX`

2. **Manual Configuration**
   - Choose "Manual Setup" in the config flow
   - Enter your device's MAC address
   - Test connection and complete setup

## Verification

After installation, you should see:

- **Device**: `Volcano Hybrid (XX:XX:XX:XX:XX:XX)`
- **Entities**: 15+ sensors and controls
- **Status**: All entities showing current values

## Next Steps

- **[Configuration](Configuration)** - Fine-tune your setup
- **[Basic Usage](Basic-Usage)** - Learn essential controls
- **[Dashboard Cards](Dashboard-Cards)** - Create a beautiful interface

## Troubleshooting Installation

### Common Issues

**Integration not found**
```yaml
# Check custom_components directory structure:
config/
└── custom_components/
    └── volcano_hybrid/
        ├── __init__.py
        ├── manifest.json
        └── ...
```

**Bluetooth issues**
- Ensure Home Assistant host has BLE support
- Check if other BLE devices work
- Verify Volcano is in discoverable mode

**Connection failures**
- Device must be powered on
- Check Bluetooth range (< 10 meters recommended)
- No other apps should be connected to the Volcano

Need help? Check our **[Troubleshooting](Troubleshooting)** page!