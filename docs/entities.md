# Entities

[README](../README.md) · **Entities** · [Testing](TESTING.md)

An entity is created only if the unit reports its signal. `HCn` stands for a heating circuit, `HC0` to `HC7`.

## Climate

| Entity | Description |
|--------|-------------|
| HCn heating circuit | Thermostat with current and target temperature, 10–30 °C in 0.5 °C steps |

| HVAC mode | Circuit mode |
|---|---|
| Off | Standby |
| Auto | Timer |
| Heat | Day |

Presets: Day, Night, Vacation, Party and none (Timer). Setting a temperature changes the night temperature while the circuit is in Night mode, otherwise the day temperature.

## Sensors

### Heat pump

| Entity | Unit | Description |
|--------|------|-------------|
| Heat pump state | — | Standby, Pre-Run, Heating, Defrost, Cooling, Post-Run, Safety Shutdown, Error |
| Heating power | kW | Current heating output |
| Electrical power | W | Current electrical consumption |
| COP | — | Coefficient of performance |
| Total heating energy | kWh | Accumulated heating energy |
| Total electrical energy | kWh | Accumulated electrical energy |
| Operating hours | h | Total operating time |
| Outdoor temperature | °C | Outside air temperature |
| Heat flow / Heat return temperature | °C | Supply and return |
| Source inlet / outlet temperature | °C | Ground or air source |
| Vaporizer / Condenser temperature | °C | Refrigerant circuit |
| Compressor inlet / outlet temperature | °C | Compressor suction and discharge |
| Low / High pressure | bar | Refrigerant pressures |
| Superheat actual / setpoint | °C | Superheat control |
| Circulation pump, Compressor, Fan | % | Actuator speeds |
| Mass flow | kg/h | Mass flow at the heat meter |
| Alarm 1–5 | — | Pending alarm IDs (0 = no alarm) |

### Tanks, solar, PV and external heat

| Entity | Unit | Description |
|--------|------|-------------|
| Buffer tank top / middle / set temperature | °C | Buffer tank |
| Buffer tank switch valve | — | Valve position |
| Hot water top / circulation temperature | °C | Hot water tank |
| Solar collector temperature | °C | Solar thermal collector |
| PV meter power | W | Power at the PV meter |
| External heat source request | — | Request value |

### Per heating circuit

| Entity | Unit |
|--------|------|
| HCn room / room set temperature | °C |
| HCn flow / flow set temperature | °C |
| HCn return temperature | °C |
| HCn room humidity | % |
| HCn mixer position | % |
| HCn heat / cool request | — |

## Binary sensors

| Entity | Description |
|--------|-------------|
| Buffer tank heat / cool request | Buffer tank asks for heat or cooling |
| Hot water heat request | Hot water tank asks for heat |
| Hot water pump, Hot water circulation pump | Running |
| PV excess energy | PV excess is active |
| External heat source | Running |
| Screed drying | Screed drying program is active |
| HCn pump | Running |

## Numbers

Writing a value changes the setting on the heat pump.

| Entity | Range | Step |
|--------|-------|------|
| Hot water target temperature | 0–52 °C | 0.5 °C |
| HCn day temperature | 10–30 °C | 0.5 °C |
| HCn night temperature | 10–30 °C | 0.5 °C |
| HCn offset temperature | −2.5 to 2.5 °C | 0.5 °C |

## Selects

| Entity | Options |
|--------|---------|
| System operating mode | Standby, Summer, Auto Heat, Auto Cool, Full Auto |
| Hot water mode | Off, Time Program, Continuous, Forced Load |
| SG Ready mode | Blocking, Normal, Increase, Force On |
| HCn operating mode | Standby, Timer, Day, Night, Vacation, Party, Extern |

## Diagnostics

**Download diagnostics** on the integration page saves the host, scan interval, found and missing signals and the current values. The file contains the pump's address; check it before sharing.
