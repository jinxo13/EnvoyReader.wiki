Welcome to the EnvoyReader wiki!

## Written InfluxDb data

### Meter data every second

**Tags**
- **device**: house
- **phase**: a, b, c, all
- **type**: consumption, production, net

**Fields**
- current
- frequency
- power_factor
- reactive_power
- voltage

### Inverter data every 5 minutes
Envoy source data only updates every 15 minutes

**Tags**
- **device**: each inverter serial number

**Fields**
- active_power
- active_power_mnax (for the day)
- comminucating (1=true)
- operating (1=true)
- producing (1=true)
- report_time (last report time - epoch time - I think)
