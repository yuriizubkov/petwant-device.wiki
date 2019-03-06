# The common format of all UART messages
Petwant PF-103 MCU (ZEN3309A) uses binary UART protocol to communicate with server software hosted on the original OEM IP Camera module.

All messages starting with two bytes `0xFF 0xFF` or sometimes with `0xFF 0xFC` (some kind of timing error?), followed by message header of two bytes, where you can get message type and message data part length, then follows data bytes with length from the header:

For example, common structure for all messages:

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 06 | 06 | 3B 02 06 0E 37 0A
FF FF | 09 | 01 | 00

# Messages
## "Ping" message (MCU -> Camera)
MCU sends this message every 6 seconds or so, you should respond to this message with "Response to 'Ping' message". If you will not respond, it stops sending periodic time messages (low power usage mode?).

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 06 | 01 | AA

## Response to "Ping" message (Camera -> MCU)
MCU sends "Ping" message every 6 seconds or so, you should respond with this message. If you will not respond, MCU stops sending periodic time messages (low power usage mode?).

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 09 | 01 | 00

## Date and Time message (MCU -> Camera; Camera -> MCU to set Date and Time)
New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 06 | 06 | 3B 02 06 0E 37 0A

Where Data part is:
- `0x3B` decimal 59, 1960 + 59 = 2019 year (they decided to count epoch from 1960)
- `0x02` decimal 2, month February
- `0x06` decimal 6, day of the month
- `0x0E` decimal 14, hours
- `0x37` decimal 55, minutes
- `0x0A` decimal 10, seconds

Date and Time in UTC format. You need to send message with that format back to the MCU if you want to set MCU's Date and Time.

## Response to Date and Time message (MCU -> Camera)
MCU sends this message as response to "Date and Time message" to indicate that date and time was set.

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 06 | 01 | 01

## Schedule request message (Camera -> MCU)
New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 02 | 01 | 00

## Response message for one schedule entry (MCU -> Camera)
MCU will send you four of this messages for each of schedule entry as a response on "Schedule request" message.

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 02 | 0A | 00 00 00 07 00 32 00 11 01 0A

Where Data part is:
- `0x00`
- `0x00`
- `0x00` first three bytes of the data part looks like year, month and day of the month. But they don`t use them at all, here is always zeros. Probably that Firmware is also used in some other device with schedule?
- `0x07` hours
- `0x00` minutes
- `0x32` decimal 50, 50 grams of feed (yes they store it like 1 portion = 10 grams of feed). 50 / 10 = 5 portions. 0x00 - for "deleted" entries. Maximum value 0x64 = 100 grams or 10 portions is supported.
- `0x00` always zeros.
- `0x11` entry state. 0x10 - disabled, 0x11 - enabled, 0x01 - for executing without saving, for manual feeding.
- `0x01` entry index. Only four entries available 0x01 - 0x04. 0x00 - for manual feeding without saving entry.
- `0x0A` sound file index. 0x00 - 0x09 possible index values, 0x0A - "no sound" flag.

## How to edit one schedule entry (Camera -> MCU)
So according to the data format above you can edit one schedule entry like that:

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 01 | 0A | 00 00 00 07 00 1E 00 11 01 02

The schedule entry with index 1 will be set to 7:00 (UTC), 3 portion of feed will be dispensed and the file with index 2 will be played. Entry state - enabled.

To disable this entry, send it to MCU like that:

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 01 | 0A | 00 00 00 07 00 1E 00 10 01 02

To "delete" schedule entry with index 1, send the message like that:

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 01 | 0A | 00 00 00 00 00 00 00 10 01 0A

To start manual feeding (right now) without saving schedule entry:

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 01 | 0A | 00 00 00 0D 2B 01 00 01 00 0A

You need to specify your current time in UTC, set the state flag as 0x01) and entry index as 0x00. The example above is written for the current time 13:43 (UTC). One portion of feed will be dispensed.

## Response message to manual feeding command (MCU -> Camera)
MCU always sends back data with which manual feeding command was started.

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 07 | 0A | 00 00 00 0D 2B 01 00 01 00 0A

## Message "Ok" (MCU -> Camera)
MCU sends this message as a response when you editing schedule entries.

New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 01 | 01 | 01

## Warning - No food (MCU -> Camera)
New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 05 | 01 | 02

You can receive it at the end of feeding sequence.

## Motor revolutions counter (MCU -> Camera)
New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 0F | 01 | 03

Where `0x03` (decimal 3) is how many revolutions were made by the motor in the process of dispensing food. You will receive it at the end of feeding sequence.

## Scheduled feeding started (MCU -> Camera)
New message marker | Message type | Message data length |Data
-------------------| -------------|---------------------|-----
FF FF | 0C | 01 | 2A

Where Data part is:
- `0x2A` it is 2 data fields in one byte, you have to read it like that *0x2A >> 4 = 02* (schedule entry index) and *0x2A & 0xF = 10* (sound file index or "no sound" flag 10)

## Unknown messages
I do not use these messages at all, did not understand their purpose. Everything works without them.
### Camera -> MCU
- FF FF 08 01 00
- FF FF 03 01 00

### MCU -> Camera
- FF FF 08 02 0A 00