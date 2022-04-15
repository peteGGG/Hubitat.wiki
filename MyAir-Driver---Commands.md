The MyAir Controller Driver and Zone/MyZone Drivers use driver capabilities outlined within the [Hubitat Docs - Driver Capability List](https://docs.hubitat.com/index.php?title=Driver_Capability_List) to maximise compatibility with other Applications or integrations.  

Standard Device Capability commands are marked with * in the command lists.

# My Air Controller Driver Functions
<table>
  <tr>
     <th>Command</th>
     <th>Description</th>
  </tr>
  <tr>
      <td>Auto*</td>
      <td>Not in use</td>
  </tr>
  <tr>
      <td>Cool*</td>
      <td>Turns on AC Unit and sets Mode to Cool.  Existing Thermostat Value and Fan setting is maintained.</td>
  </tr>
  <tr>
      <td>Dry</td>
      <td>Turns on AC Unit and sets Mode to Dry. Existing Fan setting is maintained</td>
  </tr>
  <tr>
      <td>Emergency Heat*</td>
      <td>Not in use - seriously do we actually need this in Australia?</td>
  </tr>
  <tr>
      <td>Fan Auto*</td>
      <td>Turns the AC Unit On in Fan Mode with the default speed set in the device preferences.</td>
  </tr>
  <tr>
      <td>Fan Circulate*</td>
      <td>Turns the AC Unit On in Fan Mode with the default speed set in the device preferences.</td>
  </tr>
  <tr>
      <td>Fan On*</td>
      <td>Turns the AC Unit On in Fan Mode with the selected fan speed.</td>
  </tr>
  <tr>
      <td>Heat*</td>
      <td>Turns the AC Unit On in Heat Mode. Existing Thermostat Value and Fan setting is maintained.</td>
  </tr>
  <tr>
      <td>Off*</td>
      <td>If it did anything other than turn it off would you be suprised?</td>
  </tr>
  <tr>
      <td>On</td>
      <td>Turns the AC Unit On.  Existing Mode, Thermostat Value and Fan Setting is maintained</td>
  </tr>
  <tr>
      <td>Poll*</td>
      <td>Hub retrieves a status update from the MyAir System</td>
  </tr>
  <tr>
      <td>Refresh*</td>
      <td>Hub retrieves a status update from the MyAir System</td>
  </tr>
  <tr>
      <td>Set Cooling Set Point *</td>
      <td>Sets the cooling setpoint in degrees.  Validation is performed to be within the expected range of the AC Unit between 16-32°C.  As the Thermostat for the AC doesn't have separate Cooling or Heat points, it just sets the thermostat.</td>
  </tr>
  <tr>
      <td>Set Count Down to Off</td>
      <td>Sets a sleep timer when the AC unit is running.  Validation is performed to be within the expected range of 0-720 Minutes.  Setting the value to 0 removes sleep timer.</td>
  </tr>
  <tr>
      <td>Set Count Down to On</td>
      <td>Sets a wake timer when the AC unit is off.  Validation is performed to be within the expected range of 0-720 Minutes.  Setting the value to 0 removes wake timer.</td>
  </tr>
  <tr>
      <td>Set Heating Set Point *</td>
      <td>Sets the Heat setpoint in degrees.  Validation is performed to be within the expected range of the AC Unit between 16-32°C.  As the Thermostat for the AC doesn't have separate Cooling or Heat points, it just sets the thermostat.</td>
  </tr>
  <tr>
      <td>Set My Zone</td>
      <td>Sets the MyZone or Thermostat zone for the AC.  Validation is performed on known MyZone Zones.</td>
  </tr>
  <tr>
      <td>Set Thermostat Fan Mode*</td>
      <td>Sets the Fan Speed for the AC unit.  Existing Mode and Thermostat Value is maintained</td>
  </tr>
  <tr>
      <td>Set Thermostat Mode*</td>
      <td>Sets the Mode for the AC unit.  If the unit needs to be turned on as the set unit, it will.</td>
  </tr>
</table>

# MyAir MyZone Driver Functions
This is the driver for MyAir Zones, which have a Wireless Temperature Sensor and allow the AC unit to use the configured Zone as the Master Thermostat for the AC unit.

<table>
  <tr>
     <th>Command</th>
     <th>Description</th>
  </tr>
  <tr>
      <td>Auto*</td>
      <td>Not in use</td>
  </tr>
  <tr>
      <td>Cool*</td>
      <td>Not in use - Use the Parent Controller Mode or Commands</td>
  </tr>
  <tr>
      <td>Emergency Heat*</td>
      <td>Not in use - seriously do we actually need this in Australia?</td>
  </tr>
  <tr>
      <td>Fan Auto*</td>
      <td>Not in use - Use the Parent Controller Mode or Commands</td>
  </tr>
  <tr>
      <td>Fan Circulate*</td>
      <td>Not in use - Use the Parent Controller Mode or Commands</td>
  </tr>
  <tr>
      <td>Fan On*</td>
      <td>Not in use - Use the Parent Controller Mode or Commands</td>
  </tr>
  <tr>
      <td>Heat*</td>
      <td>Not in use - Use the Parent Controller Mode or Commands</td>
  </tr>
  <tr>
      <td>Off*</td>
      <td>Disables the Zone if it is not set as MyZone.</td>
  </tr>
  <tr>
      <td>On</td>
      <td>Enables the Zone if it is not set as MyZone.</td>
  </tr>
  <tr>
      <td>Set Cooling Set Point *</td>
      <td>Sets the cooling setpoint in degrees for the Thermostat in this zone.  Validation is performed to be within the expected range of the AC Unit between 16-32°C.  If this device device is in MyZone Mode, it will set the master Thermostat.</td>
  </tr>
  <tr>
      <td>Set Heating Set Point *</td>
      <td>Sets the Heat setpoint in degrees.  Validation is performed to be within the expected range of the AC Unit between 16-32°C.  If this device device is in MyZone Mode, it will set the master Thermostat.</td>
  </tr>
  <tr>
      <td>Set Thermostat Fan Mode*</td>
      <td>Sets the Fan Speed for the master AC unit./td>
  </tr>
  <tr>
      <td>Set Thermostat Mode*</td>
      <td>Sets the Mode for the Zone being Off, On or MyZone.</td>
  </tr>
</table>

# My Air Zone Driver Functions
This is the driver for Standard Zones, which do not have a Wireless Temperature Sensor and only accepts On/off and adjustments to how much air is passed through the Zone.
<table>
  <tr>
     <th>Command</th>
     <th>Description</th>
  </tr>
  <tr>
      <td>Off*</td>
      <td>Turns off the Standard Zone, but does not adjust the Master Controller.</td>
  </tr>
  <tr>
      <td>On*</td>
      <td>Turns on the Standard Zone, but does not adjust the Master Controller.</td>
  </tr>
  <tr>
      <td>Set Level*</td>
      <td>Sets the level % of the Zone, but does not adjust the Master Controller or turn on/off the zone.  Data Input is validated to be rounded to the closest 5%.</td>
  </tr>
</table>