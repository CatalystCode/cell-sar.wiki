### There are 4 values in this file that must be changed before the software can be used:

```
; Radio.Band: keyword: The GSM operating band.
; For non-multiband units this value must match the hardware.
; Valid values: 850, 900, 1800, 1900.
; THERE IS NO DEFAULT, YOU MUST SET A VALUE HERE!
Radio.Band=
```
Here, you must specify the GSM band you will be operating on. This is done based on the region the sensor will be operated in.

***

```
; Radio.C0: integer: The C0 ARFCN, also base ARFCN for a multi-ARFCN configuration.
; Valid values depend on the selected Radio.Band:
;  850   (GSM850): 128..251
;  900  (EGSM900): 0..124 or 975..1023
;  1800 (DSC1800): 512..885
;  1900 (PCS1900): 512..810
; THERE IS NO DEFAULT, YOU MUST SET A VALUE HERE!
Radio.C0=
```
This is the ARFCN (specific frequency within the overall band) to operate on. Acceptable values and more information can be found on [Wikipedia](https://en.wikipedia.org/wiki/Absolute_radio-frequency_channel_number).

***

```
; Identity.MCC: string: Mobile Country Code, must have three digits.
; The value 001 is reserved for for test networks.
; Defaults to 001 (Test Network).
;Identity.MCC=001

; Identity.MNC: string: Mobile Network Code, must have two or three digits.
; The value 01 is usual for test networks with a MCC value set on 001.
; Defaults to 01 (Test Network, only in association with Identity.MCC=001).
;Identity.MNC=01
```
These two values together make up the PLMN (Public Land Mobile Network) for the sensor to use. These values can be changed while the sensor is in use to broadcast different identities over time.