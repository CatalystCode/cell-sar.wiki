# Mobile Flight Controller to OCP

DJI's DTT protocol is used to communicate custom commands from the mobile flight controller (DJI Mobile SDK for Android) to the OCP (DJI Onboard SDK)

See DJI's [DDT Documentation](https://developer.dji.com/onboard-sdk/documentation/introduction/data-transparent-transmission.html) for how this protocol works. Essentially, we are sending byte arrays with a maximum size of 100 to the OSDK. 

Data is sent from the Android app with the [FlightController](https://developer.dji.com/api-reference/android-api/Components/FlightController/DJIFlightController.html?search=flightcontroller&i=0&#djiflightcontroller_senddatatoonboardsdkdevice_inline) instance

Data is received on the OCP by [setting a callback](http://docs.ros.org/indigo/api/dji_sdk_lib/html/classDJI_1_1onboardSDK_1_1CoreAPI.html#afdca7cb8111d1521ad81f6c3e6759f84).

## Messages

All messages are restricted to 100 bytes and those bytes take the form:

```
[ 0..9 the message type | 10..99 data for the message ]
```

### PLMN change

```
[ 0..9 "plmn" | 10..12 mcc | 13..15 mnc | 16..99 unused]
```

- The first field is the string "plmn" 
- bits 10..12 are the MCC for the PLMN
- bits 13..15 are the MNC for the PLMN

### Sending an SMS

```
[ 0..9 "sms" | 10..24 imsi | 25..99 message text]
```

- The first field is the string "sms"
- bits 10..24 are the IMSI to send the sms to
- bits 25..99 are filled with the message text

# OCP to Mobile Flight Controller

The same restriction of 100 bytes applies when communicating in this direction as well.

## Messages

All messages are restricted to 100 bytes and those bytes take the form:

```
[ 0..9 the message type | 10..99 data for the message ]
```
### Send an SMS to the Pilot

```
[ 0..9 "sms" | 10..24 imsi | 25..99 message text]
```

- The first field is the string "sms"
- bits 10..24 are the IMSI to send the sms to
- bits 25..99 are filled with the message text