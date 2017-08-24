# Yate to OCP Messages

Messages communicated from Yate to the OCP are transmitted through a POSIX message queue named `/yate2ocp`. The messages are passed as strings of bytes in a JSON format with the following structure:

```
{
   "type": [TYPE],
   "time": 1502225896,
   "data": {
      ...
   }
}
```

`TYPE` is a string that lets the OCP know what information is included in the data block. Some examples are `phy`, `ybts`, and `status`.

## Example Messages

### type == "phy"

Sent when yate receives a measurement of a set of physical information for a handset including signal strength measurements.

```
{
   "type": "phy",
   "time": 1502225896,
   "data": {
      "IMSI": 111222333444555,
      "TMSI": "007b0001",
      "TA": "3",
      "TE": "0.000",
      "UpRSSI": "0",
      "DnRSSIdBm": "-48"
   }
}
```

<dl>
  <dt>IMSI</dt> <dd>A unique identifier for the handset.</dd>
  <dt>TMSI</dt> <dd>A secondary identifier used by a BTS that is dynamically allocated to handsets as they join the network.</dd>
  <dt>TA</dt> <dd>Timing Advance</dd>
  <dt>TE</dt> <dd>?</dd>
  <dt>UpRSSI</dt> <dd>Received Signal Strength Indicator</dd>
  <dt>DnRSSIdBm</dt> <dd></dd>
</dl>

### type == "status"

A message sent periodically as a heartbeat. The `data` object holds status information about the yate engine and javascript automation component.

```
{
   "type": "status",
   "time": 1502225896,
   "data": {
      "engineStarted": true,
      "radio": {
         "stopped": false,
         "stoppedReason": "RadioDisconnect"
      },
      "subscribers": [
         {
            "imsi": 111222333444555,
            "tmsi": "007b0001",
            "msisdn": 7212248
         }
      ],
      "pendingSMSs": 3
   }
}
```

<dl>
  <dt>engineStarted</dt><dd>whether or not the yate engine started up successfully.</dd>
  <dt>radio.stopped</dt><dd>if true, something went wrong with the radio and it is no longer functional.</dd>
  <dt>radio.stoppedReason</dt><dd>a short string explaining why the radio stopped</dd>
  <dt>subscribers</dt><dd>an array of subscribers with their `imsi`, `tmsi`, and `msisdn` (phone number on the network).
  <dt>pendingSMSs</dt><dd>the number of SMS messages in an internal queue that are waiting to be sent.<dd>
</dl>

### type == "ybts"

Sent when yatebts triggers certain events. This is information that could be important for logging and diagnostic purposes, but may not represent a global state that is easily maintained and packaged with the "status" message type.

```
{
   "type": "ybts",
   "time": 1502225896,
   "data": {
      "type": [YBTS_TYPE],
      ...
   }
}
```

Each `data` object in these messages have their own internal `type` that represents the kind of yatebts message that was raised. Extra information is put in the `data` object based on this type.

#### Extra data fields when data.type == "timeout"

<dl>
  <dt>for</dt> <dd>what the timeout occurred for. either "heartbeat" or "handshake"</dd>
</dl>

#### Extra data fields when data.type == "stopnotification"

<dl>
  <dt>restarting</dt> <dd>boolean, whether or not the yate engine will restart on its own. If this is false, then the drone will likely need to be brought to the ground.</dd>
  <dt>reason</dt> <dd>the reason that yate sent the stop notificaiton.</dd>
</dl>

### type == "sms"

Sent when a phone in the network sends and sms to the drone's msisdn (a special number in the javascript automation that represents the drone). This allows the lost phone to communicate information to the SAR team.

```
{
   "type": "sms",
   "time": 1502225896,
   "data": {
      "subscriber": {
         "imsi": 111222333444555,
         "tmsi": "007b0001",
         "msisdn": 7212248
      },
      "msg": "Hello, this is a message from a handset!"
   } 
}
```

### type == "sms_failed"

Sent when a sms fails to send and gives information on why it may have failed. This is sent for both loud and silent SMS messages. Silent SMS messages are not retried since they are regularly sent anyways, but loud SMS messages are (with the exception of the loud debug versions of silent SMS messages).

The `data` object will be slightly different based on whether or not the sms was silent 

```
{
   "type": "sms_failed",
   "time": 1502225896,
   "data": {
      "to_imsi": 111222333444555,
      "error": "postdialdelay",
      "reason": "postdialdelay",
      
      "silent": "true",
      "silentSMSCount": 8
      /* ---- OR ---- */
      "silent": "false",
      "from_imsi": 555444333222111,
      "text": "This is the message text"
   }
}
```

# OCP to Yate Messages

Messages communicated from OCP to the Yate are transmitted through a POSIX message queue named `/ocp2yate`. The messages are passed as strings of bytes in a JSON format with the following structure:

```
{
   "type": [TYPE],
   "time": 1502225896,
   "data": {
      ...
   }
}
```

`TYPE` is a string that lets Yate know what information is included in the data block. Some examples are `plmn`, and `sms`.

## Example Messages

### type == "plmn"

A request that is sent when the ocp wants to change the PLMN values for the bts.

```
{
   "type": "plmn",
   "time": 1502225896,
   "data": {
      "MCC": 310,
      "MNC": 410
   }
}
```

<dl>
   <dt>MCC</dt> <dd>The Mobile Country Code (The first 3 digits of the desired PLMN</dd>
   <dt>MNC</dt> <dd>The Mobile Network Code (The last 3 digits of the desired PLMN</dd>
</dl>

### type == "sms"

An sms message to send to a user on the network.

```
{
   "type": "sms",
   "time": 1502225896,
   "data": {
      "imsi": 111222333444555,
      /* ---- OR ---- */
      "tmsi": "007b0001",
      /* ---- OR ---- */
      "msisdn": "11111111",

      "msg": "Hello from the SAR team!",
      "tries": 3,
   }
}
```

<dl>
   <dt>imsi</dt> <dd>the imsi of the subscriber to send the sms to. (optional, but at least imsi, tmsi, or msisdn must be provided.</dd>
   <dt>tmsi</dt> <dd>the tmsi of the subscriber to send the sms to. (optional, but at least imsi, tmsi, or msisdn must be provided.</dd>
   <dt>msisdn</dt> <dd>the msisdn (phone number) of the subscriber to send the sms to. (optional, but at least imsi, tmsi, or msisdn must be provided.</dd>
   <dt>msg</dt> <dd>the text to send with the sms.</dd>
   <dt>tries</dt> <dd>the number of attempts at sending the message before yate gives up. Defaults to 3 if <= 0 or not provided.
</dl>
