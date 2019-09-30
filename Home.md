# ESP8266_KeyPad
Testing a MQTT-based KeyPad in Home Assistant

Bought a couple of keypads (0..9,*,#) from China and had to test toward Home Assistant when used as a sort of button.

The keypad has been fitted into a 3D-printed enclosure with a Wemos D1 Mini module.

Keypress are transferred using MQTT.

By long-press of the #-key the module switches between sending keys as they are hit or building up a string that is transmitted using the #-sign (short-pressed).

The unit have two LED's; one for indicating connection to the MQTT-server and one that is blinking when data is transmitted.

The default topic is "KEYPAD/C0".
This may be changed by hitting * followed by a number-key. For instance hitting '*' followed by '5' will change the topic to "KEYPAD/C5".
This gives a keypad with 10 x 10 keys !!!
Example: Channel 0 and 1 are controlling 20 light toggles while channel 2 is controlling up to 10 blind-toggling.

Improvement: Add a small 128x32 OLED display to show mode, channel and digit pressed.
This will require a small change of pins in moving the "keyboard scanner" pins D1 and D2 to the Tx/Rx pins to free up the I2C pins. After this modification all I/O pins of the Wemos D1 will be in use !!

# Keypad
At the bottom front of the Keypad are 7 connections (ignoring the outer holes).
Numbering them from 1 through 7 starting on the left we have this connection matrix:
<table><tr>
<td>row/column:<th>1<th>3<th>5<tr>
<th>2<td>2<td>1<td>3<tr>
<th>4<td>0<td>*<td>#<tr>
<th>6<td>8<td>7<td>9<tr>
<th>7<td>5<td>4<td>6<tr>
</table>

# Arduino
A code sample is attached (D1_MQTT_Keypad.ino). 
This is using the standard libraries for the MQTT (ESP8266WiFi.h and PubSubClient.h>

The keypad is handled using the Keypad library by Mark Stanley and Alexander Brevig (current version: 3.1.1).

https://playground.arduino.cc/Code/Keypad/

# Home Assistant
The keypad is set up as a sensor in HA (using the default 'channel' 0:
- platform: mqtt<br>
  name: "KeyPad"<br>
  unit_of_measurement: ""<br>
  state_topic: "KEYPAD/C0"<br>

## Usage:
### Example 1: Use digit 1 and 2 to turn on/off a light
- id: Keypad1<br>
  alias: Keypad1<br>
  trigger:<br>
    platform: template<br>
    value_template: "{{states('sensor.keypad') == '1'}}"<br>
  action:<br>
    - service: light.turn_on<br>
      entity_id: light.ikea_large_light<br>
- id: Keypad2<br>
  alias: Keypad2<br>
  trigger:<br>
    platform: template<br>
    value_template: "{{states('sensor.keypad') == '2'}}"<br>
  action:<br>
    - service: light.turn_off<br>
      entity_id: light.ikea_large_light<br>

### Example 2: Use one digit to toggle a light
- id: Keypad4<br>
  alias: Keypad4<br>
  trigger:<br>
    platform: template<br>
    value_template: "{{states('sensor.keypad') == '4'}}"<br>
  action:<br>
    service_template: ><br>
      {% if is_state('light.ikea_small_light','off') %}<br>
        light.turn_on<br>
      {% else %}<br>
        light.turn_off<br>
      {% endif %}<br>
    entity_id: light.ikea_small_light<br>

- id: Keypad4a<br>
  alias: Keypad4a<br>
  trigger:<br>
    platform: template<br>
    value_template: "{{states('sensor.keypad') == '4'}}"<br>
  action:<br>
    service: python_script.set_state<br>
    data_template:<br>
      entity_id: sensor.keypad<br>
      state: 12<br>

Example 2 is using a small script by "rodpyne" (set_state.py). This is required as HA automation will not detect that the same digit is pressed twice in a row. (Have to dive into the documentation to check if possible). But for now I just change the value of the sensor if it has been set to '4'. It's working....

# Update
![v2](https://github.com/ralmaas/ESP8266_KeyPad/blob/master/pictures/KeyPadv2.png)

Made an updated unit using a small 128x32 OLED and a new 3D-printed box....

The display will display the character pressed and after a delay of 10 seconds will return to show time of day.

In the lower left corner I have added the "channel" to be displayed.

Having MQTT available I found why not display something "the other way around".... The small number in the lower row is the current outside temperature... (currently 6 degree &#176; · &deg;)