# Proof of Concept - Register Dump

2023-07-03 was the first time a full register dump was obtained from the inverter and parsed.

300 registers (33000 thru 33299) were read with 6 read commands, each requesting 50 registers.  159 values were parsed.

The verbose output is shown below, with product_sn redacted for privacy.

I've validated many, but not all, of these values against my inverter screen, Eastron meter, SolisCloud, and so on.  A much more structured validation effort needs to be done before these values can be trusted as correct.  Early indications are very promising.

It has been noted that the SolisCloud platform does show slightly different generation values than the inverter.  This is presently not a concern at this stage.

```
product_mode: 12546
dsp_firmware_version: 55
lcd_firmware_version: 61
protocol_version: 1
product_sn: ****************
the_flag_for_one_click_deployment: 0
system_time_year: 23
system_time_month: 7
system_time_date: 3
system_time_hour: 18
system_time_min: 8
system_time_sec: 33
total_pv_energy: 3414kWh
month_pv_energy: 77kWh
last_month_pv_energy: 788kWh
today_pv_energy: 28.0kWh
yday_pv_energy: 26.8kWh
year_pv_energy: 2855kWh
last_year_pv_energy: 559kWh
ac_output_type: 0
dc_input_numbers: 0
pv_input_voltage_1: 210.7V
pv_input_current_1: 4.5A
pv_input_voltage_2: 213.6V
pv_input_current_2: 4.4A
pv_input_voltage_3: 0.0V
pv_input_current_3: 0.0A
pv_input_voltage_4: 0.0V
pv_input_current_4: 0.0A
total_pv_input_power: 1887W
lcd_firmware_subversion: 8
alarm_information_fault_data: 0
dc_bus_voltage: 388.3V
busbar_half_voltage: 0.0V
grid_voltage: 245.0V
grid_phase_voltage_b: 0.0V
grid_phase_voltage_c: 0.0V
grid_current: 7.8A
grid_current_b: 0.0A
grid_current_c: 0.0A
active_power: 1850W
reactive_power: 0Var
apparent_power: 1850VA
afci_arc_failures_number: 0
standard_working_mode: 0
national_standard: 1
inverter_temperature: 42.4C
grid_frequency: 49.98Hz
current_status_of_the_inverter: 3
function_switch_status: 0
limit_active_power_output_value: 0W
limit_reactive_power_output_value: 0Var
actual_value_of_limited_power: 11000%
pf_actual_ajustment_value: 1.0
limit_reactive_power_value: 0%
bms_status: 0
inverter_initial_setting_state: 1
set_the_flag: 0
fault_code_01: 0
fault_code_02: 0
fault_code_03: 0
fault_code_04: 0
fault_code_05: 0
working_status: 8
energy_storage_current_work_mode: 0
read_working_mode: 0
total_energy_meter: 1850490Wh
meter_voltage: 243.6V
meter_current: 42.6A
active_power_of_electric_meter: 1051W
energy_storage_mode: 1
battery_voltage: 50.5V
battery_current: 2.3A
battery_current_direction: 1
llc_bus_voltage: 369.0V
backup_voltage: 245.0V
backup_current: 8.2A
soc_value: 100%
soh_value: 100%
battery_voltage_bms: 49.78V
battery_current_bms: 0.7A
battery_charging_current_limit: 0.0A
battery_discharging_current_limit: 50.0A
battery_error_01: 0
battery_error_02: 0
load_active_power: 808W
backup_active_power: 31W
batteryp_active_power: 116W
inv_power: 1859W
backup_port_voltage_b: 0.0V
backup_port_voltage_c: 0.0V
battery_model: 4
battery_type: 4
total_battery_charge_energy: 1047kWh
today_battery_charge_energy: 3.9kWh
yesterday_battery_charge_energy: 5.6kWh
total_battery_discharge_energy: 1217kWh
today_battery_discharge_energy: 3.6kWh
yesterday_battery_discharge_energy: 6.5kWh
total_buy_energy: 762kWh
today_buy_energy: 0.2kWh
yesterday_buy_energy: 0.3kWh
total_sell_energy: 1087kWh
today_sell_energy: 9.7kWh
yesterday_sell_energy: 9.7kWh
total_critical_load_consumption: 3284kWh
today_critical_load_consumption: 18.2kWh
yesterday_critical_load_consumption: 18.2kWh
backup_enable: 1
battery_charge_current_limit: 0.0A
battery_discharge_current_limit: 50.0A
underVoltage_protection_value: 42.0V
battery_equalization_voltage: 53.2V
overVoltage_protection_value: 60.0V
single_test_status: 0
complete_self_test_status: 0
auto_test_59_s1_voltage: 0.0V
auto_test_59_s1_time: 0ms
auto_test_59_s2_voltage: 0.0V
auto_test_59_s2_time: 0ms
auto_test_27_s1_voltage: 0.0V
auto_test_27_s1_time: 0ms
auto_test_27_s2_voltage: 0.0V
auto_test_27_s2_time: 0ms
auto_test_81_to_s1_frequency: 0.00Hz
auto_test_81_to_s1_time: 0ms
auto_test_81_from_s1_frequency: 0.00Hz
auto_test_81_from_s1_time: 0ms
auto_test_81_to_s2f_frequency: 0.00Hz
auto_test_81_to_s2f_time: 0ms
auto_test_81_from_s2f_frequency: 0.00Hz
auto_test_81_from_s2f_time: 0ms
auto_test_81_to_s2s_frequency: 0.00Hz
auto_test_81_to_s2s_time: 0ms
auto_test_81_from_s2s_frequency: 0.00Hz
auto_test_81_from_s2s_time: 0ms
meter_ct_installation_site: 2
meter_ac_voltage: 243.6V
meter_ac_current: 4.26A
meter_voltage_b: 0.0V
meter_current_b: 0.00A
meter_voltage_c: 0.0V
meter_current_c: 0.00A
meter_active_power: 1.51kW
meter_active_power_b: 0.0kW
meter_active_power_c: 0.0kW
meter_active_power_total: 1.51kW
meter_reactive_power_a: 350Var
meter_reactive_power_b: 0Var
meter_reactive_power_c: 0Var
meter_reactive_power_total: 350Var
meter_apparent_power_a: 1023VA
meter_apparent_power_b: 0VA
meter_apparent_power_c: 0VA
meter_apparent_power_total: 1023VA
meter_power_factor: 0.94
meter_grid_frequency: 50.00Hz
total_consume_energy: 762.56kWh
total_active_energy: 1087.92kWh
```

## Observations / Validation

meter_current (register 33129) is not correct.  It would appear it's a copy of meter_ac_current except the scale is not correct (10 times too big).
backup_current also looks incorrect
