**NOTE: Before implementing any javascript in this environment, please check out some of the [limitations](https://github.com/CatalystCode/cell-sar/wiki/Yate-Javascript-Engine-Limitations) to yate's javascript implementation.**

## searchandrescue.js

The Search and Rescue automation is encapsulated into a set of common functionality, including basic handlers for device location events and SMS events, as well as a device registry. Extending custom automation into the system is trivial when using sar_lib.js. Below is an annotated example of the extensible automation framework:

```javascript
// Required at the top to bring in automation framework functionality
#require "sar_lib.js"

// Is called on a regular 'tick' interval
function onInterval() {
   // Engine.debug(Engine.DebugInfo, "Hello! I am running at a regular interval.");
}

// Is called when a phone registers with the sensor for the *first time*
function onPhoneDetected(subscriber) {
   // Engine.debug(Engine.DebugInfo, "I found a cell phone! Its IMSI is " + subscriber.imsi);
}

// Is called when a phone *actively unregisters itself* from the sensor
function onPhoneLost(subscriber) {
   // Engine.debug(Engine.DebugInfo, "The phone decided to pick a different signal and unregistered itself.")
}

// Is called when the sensor sends an outgoing SMS to a handset
function onSendSMS(sms) {
   // Engine.debug(Engine.DebugInfo, "I'm sending an SMS to the phone with IMSI " + sms.dest_imsi + "! It says '" + sms.msg + "'.");
}

// Is called when a signal quality datum is processed by the sensor
function onSignalReceived(subscriber, TA, TE, UpRSSI, TxPwr, DnRSSIdBm, time) {
   // Engine.debug(Engine.DebugInfo,
   //      "I see a phone with the IMSI " + subscriber['imsi'] + ": "
   //    + "Timing Advance: " + TA
   //    + "TE: " + TE
   //    + "RSSI (Up): " + UpRSSI
   //    + "RSSI (Down): " + DnRSSIdBm
   //    + "TX Power: " + TxPwr
   //    + "Time of Reading: " + time
   // );
}

// The code below will run when the module is loaded (typically when the first device is connected to the sensor)
// Engine.debug(Engine.DebugInfo, "Search and Rescue automation started!");
initializeSAR(); // MANDATORY, will initialize device registry and start raising events above
```

## Files

Other key files for the automation and their respective responsibilities are listed below.

|File | Responsibility |
|:----|----------------|
| **searchandrescue.js** | skeleton file for adding custom behavior to the existing automation by implementing pre-defined callbacks|
| **sar_lib.js** | defines the overall behavior of the network and ties the other automation files together. This file reacts to Messages routed through the Yate Engine and provides the SDK for writing code in searchandrescue.js |
| **subscribers.js** | Maintains the subscribers to the network (normally only one, but can support multiple). Things like registering users and allow/deny lists are maintained here. |
| **sms.js** | Responsible for creating, routing, and sending sms messages through the GSM network. |
| **sar_config.js** | Responsible for loading sar.conf and maintaining the configuration state. |
| **utils.js** | utility functions used throughout the automation. |
| **javascript.js** | manual implementations of Javascript objects and methods that are missing from Yate's implementation. |

## Dependency Diagram

![](https://raw.githubusercontent.com/CatalystCode/cell-sar/master/javascript-dependency-diagram.png?token=AET3i2chPNTjQR5VQpY8BPvVV_lZ4_aVks5ZqXUlwA%3D%3D)