# Home Lab Automation Blueprints

Production-tested Home Assistant blueprints for smart energy management, EV charging automation, and home monitoring. Built for a real home lab running on Proxmox with solar panels, battery storage, and an Audi Q6 e-tron.

## Blueprints

### Solar + Battery Management
Automatically optimize energy flow between solar panels, battery storage, and grid.
- Charge battery during solar surplus
- Discharge to grid during peak tariff hours
- Protect battery from deep discharge
- Weather-aware pre-charging

### EV Charging Automation
Smart charging for electric vehicles with Home Assistant.
- Charge only during solar surplus or off-peak hours
- Set departure time and minimum SoC
- Dynamic price-aware charging
- Works with any OCPP or smart plug-based charger

### Energy Monitoring Dashboard
Lovelace dashboard cards for real-time energy visualization.
- Solar production vs consumption
- Battery state of charge
- Grid import/export
- Daily/monthly cost tracking

### Climate Control
Temperature-based automations with occupancy awareness.
- Room-by-room climate control
- Window-open detection (auto-off heating)
- Night mode temperature reduction
- Presence-based activation

## Installation

### Import a Blueprint

1. Go to **Settings > Automations & Scenes > Blueprints**
2. Click **Import Blueprint**
3. Paste the raw GitHub URL of the blueprint YAML file

Or use the CLI:

```bash
# Copy blueprint to your HA config
cp blueprints/solar-battery/solar-battery-optimizer.yaml \
   /config/blueprints/automation/homelab/
```

### Dashboard Cards

Copy the YAML from `dashboards/` into your Lovelace dashboard configuration.

## Requirements

- Home Assistant 2024.1+
- For solar: any solar inverter integration (SolarEdge, Enphase, Fronius, etc.)
- For EV: OCPP integration or smart plug with energy monitoring
- For climate: any climate entity (thermostat, smart radiator valve)

## Configuration

Each blueprint has configurable inputs:

| Input | Description | Example |
|-------|-------------|---------|
| `solar_power_sensor` | Solar production sensor | `sensor.solar_power` |
| `battery_soc_sensor` | Battery state of charge | `sensor.battery_soc` |
| `grid_power_sensor` | Grid import/export | `sensor.grid_power` |
| `ev_charger_switch` | EV charger switch entity | `switch.ev_charger` |
| `electricity_price` | Current electricity price | `sensor.electricity_price` |

See each blueprint's YAML for full input documentation.

## Hardware I Use

This setup runs on:
- **Proxmox VE** on a Beelink Mini PC (Intel N100)
- **Home Assistant OS** in an LXC container
- **Sonoff Zigbee 3.0 USB Dongle** for Zigbee devices
- **Shelly Plus 1PM** for energy monitoring at the breaker panel
- **ESP32 + ESPHome** for custom sensors

## Contributing

PRs welcome! If you've adapted these blueprints for different hardware or energy setups, I'd love to see your modifications.

## License

MIT

## Author

**Daniele Messi** — [daniele-messi.com](https://daniele-messi.com) · [GitHub](https://github.com/danymexi)
