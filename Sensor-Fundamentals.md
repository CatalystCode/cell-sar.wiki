# Cellular Sensor Fundamentals

The heart of the system is the automation around the bladeRF x40 transceiver. This device acts as the radio hardware for YateBTS to run a cellular site. When the drone flies overhead of a person who is lost and away from sufficient cell phone reception, the lost person's cell phone will see an active, usable signal that is strong enough to negotiate with. The cellular sensor will accept connections from any phone not belonging to the Search and Rescue teams, allowing this cell phone to connect successfully. At this point, the sensor will begin sending polled signal strength data to the drone pilot for the connected phone, which can be used to isolate the person's position for Search and Rescue teams to converge upon.

## Alphabet Soup
This document defines a few acronyms worth knowing:
- *3GPP*: 3rd Generation Partnership Project, a standards body that set the expectations for GSM and other 3G technologies
- *MS*: Mobile Station, also referred to as "handset" in some documentation, but is just a fancy word for the cell phone itself
- *IMSI*: International Mobile Subscriber Identity, the number uniquely identifying the cellular subscriber, which is encoded on the SIM card
- *MCC*: Mobile Country Code, the 3-digit identifier specifying the country where the cell tower is located
- *MNC*: Mobile Network Code, the 3-digit identifier specifying the unique identifier of the network being served by that signal
- *PLMN*: Public Land Mobile Network, any wireless communications system. In this instance, we use the term "PLMN" to describe both the network itself, and the 6-digit code that identifies it, made up of the MCC followed by the MNC
- *HPLMN*: Home Public Land Mobile Network, the network ID associated with the SIM card installed on the phone (first six digits of the IMSI)
- *GSM*: Global System for Mobile communications, the network type used by the cellular sensor to locate phones. This network type is used worldwide and is supported by the majority of cellular phones in use today

## Handshaking with an Anonymous Phone
3GPP specifications roughly dictate the discovery and handshake process in GSM as follows:
> The MS selects and attempts registration on other PLMNs, if available and allowable, in the following order: 
> 1. HPLMN (if not previously selected); 
> 2. each PLMN in the "User Controlled PLMN Selector with Access Technology" data field in the SIM (in priority order); 
> 3. each PLMN in the "Operator Controlled PLMN Selector with Access Technology" data field in the SIM (in priority order); 
> 4. other PLMN/access technology combinations with received high quality signal in random order; 
> 5. other PLMN/access technology combinations in order of decreasing signal quality.
> 
> A high quality signal is defined by 3GPP TS 43.022 (GSM only) as a signal level above ‑85 dBm.

This means that the discovery and handshake process is contingent on 2 factors; the strength of the existing network's cell phone tower, and the preferred list of one or more PLMNs stored on the SIM card. Our use cases for handshaking need to logically be split into:

### "Zero-Signal" Case
The original design for the cellular sensor was to operate in a zero-signal environment; an environment where the lost cell phone cannot find any signal strong enough to attempt a handshake. In this case, the signal from the cellular sensor needs only to be powerful enough to reach the cell phone. It has no special or specific configuration, and as long as the cell phone can only see the signal from the cellular sensor, it will handshake and connect.

### "Weak-Signal" Case
When connected to a preferred tower (PLMN of the tower matches the first 6 digits of the SIM card IMSI, or exists in the preferred networks registered on the SIM card) with signal that is too weak to establish even a voice connection, a cell phone will want to remain connected to that a network it prefers. Therefore, in order to force the cell phone to connect to the cellular sensor, the PLMN must either be known by the pilot ahead of time (by looking up the lost person's cell phone number in a nationwide GSM registry to get the carrier's preferred PLMN) or must be guessed by rotating between local PLMNs for the cell towers around the perimeter of the search area. In this way, one of the PLMNs guessed should match the PLMN that the cell phone is currently connected to, and the phone will prefer the stronger signal being emitted from the cellular sensor.

## Leveraging Weaknesses in GSM
### Authentication
This methodology is based around a core weakness in GSM; a lack of strong bidirectional authentication and encryption. So long as the cellular sensor emits on a frequency supported by the chipset in the MS, the MS *can* connect to it. This is due to the YateBTS software deliberately downgrading the authentication required for the phone, as well as allowing any IMSI (except for known IMSIs belonging to the rescue team) to connect to it. In order to *encourage* the MS to connect, we follow the basic guidelines provided by 3GPP (see above) to provide a stronger signal while otherwise emulating the same broadcast protocol as a standard cellular tower.

### Persistence
After a MS connects to its cell tower, it is exchanging information for a short time before it begins to save battery. Once this happens, our cellular sensor cannot know the signal strength between itself and the MS. In order for this to occur, the user would need to send or receive either an SMS or a voice call. To facilitate this information being readily available, we rely on another 'weakness' in GSM commonly used by law enforcement, called "silent SMS". Silent SMS allows the cellular sensor to send an SMS frame to the MS while not alerting the user of the MS that they have received this SMS data. However, the MS will acknowledge that message and signal strength information can be derived from this successful delivery response. This allows us to continue moving the drone around the search area while collecting this signal strength information, helping to rapidly narrow the search space for the Search and Rescue teams.