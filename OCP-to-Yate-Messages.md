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
