Welcome to the Chorus-RF-Laptimer wiki!

# Device communication protocol
Each Solo device Receives and Transmits data. Here's how the communication flow is organized from a Solo device standpoint.

## Basic concepts:

1. Each Solo device connected into a Chorus has its ID (order number), which is assigned dynamically upon initialization of the Chorus device from a communicating application. Normally enumeration starts with 0.
2. Each data chunk is a plain string terminated with "\n" character (ASCII=10) and having a predefined structure.
3. There are 3 types of data chunks:
 *  Requests
 *  Responses
 *  Pass-through data
4. Almost each Request produces a Response
5. Pass-through data is either a request to a different Solo device, or response which needs to pass through current device to reach the Bluetooth dongle and be transmitted to App.

## Requests
There are 3 types of requests:

1. Device enumeration: (3 characters) `"N" + <first_ID> + "\n"`. Example: `"N0\n"`
2. Command/Request: (4 characters) `"R" + <device_ID> + <command> + "\n"`. Example: `"R1T\n"`
3. Calibration: (11 characters) `"C" + <device_ID> + <time_long_HEX_value> + "\n"`. Example: `"C00000010A\n"`

In any "R" request: `<device_ID>` may be set to `"*"`, which means the request is addressed to all devices (broadcast), and each should provide a response. Example: `"R*A\n"`

Note: for broadcast requests the order of responses from different devices is not defined. Example: `"S1R1\nS0R1\nS2R1\n"`

## Responses
Response structure: `"S" + <device_ID> + <response_type> + <data> + "\n"`
Each response type has its own predefined length depending on size of data to be transmitted.

## Correspondence of Requests to Responses ([most recent version is here (in MS Excel format)](https://github.com/voroshkov/Chorus-RF-Laptimer/blob/master/docs/ChorusAPI.xlsx)):

<table class="tableizer-table">
<thead><tr class="tableizer-firstrow"><th>Description</th><th>From API version</th><th>Request</th><th>Response</th><th>Description</th><th>Example (request -> response)</th></tr></thead><tbody>
 <tr><td>Enumeration</td><td>-----</td><td>-----</td><td>-----</td><td>-----</td><td>-----</td></tr>
 <tr><td>Enumerate Devices</td><td>1</td><td>N</td><td>N</td><td>Number of Devices</td><td>N0\n -> N3\n (3 devices found)</td></tr>
 <tr><td>Calibration</td><td>-----</td><td>-----</td><td>-----</td><td>-----</td><td>-----</td></tr>
 <tr><td>Set Calibration Value</td><td>1</td><td>C</td><td>i</td><td>Calibration State (half-byte, 1 = Calibrated, 0 = Not Calibrated)</td><td>C100000006\n -> S1i1\n</td></tr>
 <tr><td>Commands</td><td>-----</td><td>-----</td><td>-----</td><td>-----</td><td>-----</td></tr>
 <tr><td>Start Race</td><td>1</td><td>R</td><td>R</td><td>Race Status (half-byte; 1 = On, 0 = Off)</td><td>R*R\n -> S0R1\nS1R1\n...</td></tr>
 <tr><td>End Race</td><td>1</td><td>r</td><td>R</td><td>Race Status (half-byte; 1 = On, 0 = Off)</td><td>R*r\n -> S0R0\nS1R0\n...</td></tr>
 <tr><td>Increase Min Lap Time</td><td>1</td><td>M</td><td>M</td><td>Minimal Lap Time (1 byte, in seconds)</td><td>R0M\n -> S0M0A\n</td></tr>
 <tr><td>Decrease Min Lap Time</td><td>1</td><td>m</td><td>M</td><td>Minimal Lap Time (1 byte, in seconds)</td><td>R1m\n -> S1M0A\n</td></tr>
 <tr><td>Set Min Lap Time</td><td>1</td><td>L</td><td>M</td><td>Request: Minimal Lap Time (1 byte, in seconds); Response: Current Minimal Lap Time (1 byte, in seconds)</td><td>R0L05\n -> S0M05\n</td></tr>
 <tr><td>Next RF Band</td><td>1</td><td>B</td><td>B + Q</td><td>Current Band (half-byte; 0 - 5) + Current Frequency in MHz (2 bytes)</td><td>R0B\n -> S0B5\nS0Q1636\n</td></tr>
 <tr><td>Previous RF Band</td><td>1</td><td>b</td><td>B + Q</td><td>Current Band (half-byte; 0 - 5) + Current Frequency in MHz (2 bytes)</td><td>R0b\n -> S0B4\nS0Q1636\n</td></tr>
 <tr><td>Set Band</td><td>1</td><td>N</td><td>B + Q</td><td>Request: Band to set (half-byte; 0 - 7); Response: Current Band (half-byte; 0 - 7) + Current Frequency in MHz (2 bytes)</td><td>R0N5\n -> S0B5\nS0Q1636\n</td></tr>
 <tr><td>Next Channel</td><td>1</td><td>C</td><td>C + Q</td><td>Current Channel (half-byte; 0 - 7) + Current Frequency in MHz (2 bytes)</td><td>R0C\n -> S0C5\nS0Q1636\n</td></tr>
 <tr><td>Previous Channel</td><td>1</td><td>c</td><td>C + Q</td><td>Current Channel (half-byte; 0 - 7) + Current Frequency in MHz (2 bytes)</td><td>R0c\n -> S0C4\nS0Q1636\n</td></tr>
 <tr><td>Set Channel</td><td>1</td><td>H</td><td>C + Q</td><td>Request: Channel to set (half-byte; 0 - 7); Response: Current Channel (half-byte; 0 - 7) + Current Frequency in MHz (2 bytes)</td><td>R0H4\n -> S0C4\nS0Q1636\n</td></tr>
 <tr><td>Set Frequency</td><td>1</td><td>Q</td><td>Q</td><td>Request: Frequency in MHz to be set (2 bytes); Response: Current Frequency in MHz (2 bytes)</td><td>R0Q1636\n -> S0Q1636\n</td></tr>
 <tr><td>Increase Threshold</td><td>1</td><td>T</td><td>T</td><td>Current Threshold (2 bytes)</td><td>R0T\n -> S0T010A\n</td></tr>
 <tr><td>Decrease Threshold</td><td>1</td><td>t</td><td>T</td><td>Current Threshold (2 bytes)</td><td>R0t\n -> S0T0109\n</td></tr>
 <tr><td>Set/Clear Threshold</td><td>1</td><td>S</td><td>T</td><td>Current Threshold (2 bytes)</td><td>R0S\n -> S0T0000\n</td></tr>
 <tr><td>Set Threshold Value</td><td>1</td><td>S</td><td>Т</td><td>Request: Threshold value to be set (2 bytes); Response: Current Threshold (2 bytes)</td><td>R0S012A\n -> S0T012A\n</td></tr>
 <tr><td>Enable/Disable Sounds</td><td>1</td><td>D</td><td>D</td><td>Sound State (half-byte; 1 = On, 0 = Off)</td><td>R1D\n -> S1D0\n</td></tr>
 <tr><td>Start Calibration</td><td>1</td><td>I</td><td>&nbsp;</td><td>No Response</td><td>R*I\n -></td></tr>
 <tr><td>End Calibration</td><td>1</td><td>i</td><td>I</td><td>Calibration Time (4 bytes)</td><td>R*i\n -> S1I00002710\nS0I00002715\n...</td></tr>
 <tr><td>RSSI Monitor On</td><td>1</td><td>V</td><td>V</td><td>RSSI Monitor State (half-byte; 1 = On, 0 = Off)</td><td>R0V\n -> S0V1\n</td></tr>
 <tr><td>RSSI Monitor Off</td><td>1</td><td>v</td><td>V</td><td>RSSI Monitor State (half-byte; 1 = On, 0 = Off)</td><td>R0v\n -> S0V0\n</td></tr>
 <tr><td>Skip/Enable First Lap</td><td>1</td><td>F</td><td>F</td><td>First Lap State (half-byte; 1 = Skip, 0 = Count)</td><td>R*F\n -> S0F1\nS1F0\n...</td></tr>
 <tr><td>---</td><td>1</td><td>---</td><td>S</td><td>Current RSSI Value; sent each 100ms when RSSI Monitor is On (2 bytes)</td><td>-> S0S0111\n</td></tr>
 <tr><td>---</td><td>1</td><td>---</td><td>L</td><td>Lap Time; last Lap Time is automatically sent in race mode when drone passes the gate; All Lap Times sent as a response to Bulk Device State (see below); Format: (1 byte: lap number + 4 bytes: lap time)</td><td>-> S1L010000025C\n</td></tr>
 <tr><td>---</td><td>1</td><td>---</td><td>P</td><td>Was device configured after power-up initialization? Used to determine if application should apply saved preferences (if device is not yet configured) or not (if some value has already  been set, e.g. frequency) Format: (half-byte; 0 - false; 1 - true)</td><td>-> S1P0\n</td></tr>
 <tr><td>Get API Version</td><td>1</td><td>#</td><td>#</td><td>API version (2 bytes)</td><td>R0#\n -> S0#0001\n</td></tr>
 <tr><td>Bulk Device State</td><td>1</td><td>A</td><td>CRMTSLDBVFPQ# + X</td><td>All states corresponding to specified letters (see above) plus 'X' meaning the end of state transmission for each device</td><td>R0A\n -> S0C2\nS0R1\nS0M10\n...S0X1\n</td></tr>
</tbody></table>