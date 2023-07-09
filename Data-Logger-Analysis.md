## Introduction

There has been so much conflicting information in Facebook groups about what the S3-WIFI-ST WiFi logger actually does, and at what cadence.

The following table documents what has been observed on my system.

This is useful as it will give confirmation of what registers are required by SolisCloud, and therefore any local solution would probably need the same set.  [A dump of the first 157 values from the first 300 registers has pretty much confirmed this, however].

## Approach

![Serial Logger](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/a9364217-fc53-4d01-a448-a137b3423e5c)

Using 2 x FT232 TTL to USB devices and a .NET6 console application to listen to both ports and log received data.


## A Word of Caution

The S3-WIFI-ST is a black box, right?  Only Solis knows its behavior.  This is a snapshot made over a very short period of time, on one inverter model and one WiFi logger, running one particular version of firmware.  It's impossible for me to validate that the behavior would be the same, for example, on a non-hybrid inverter, or a different model, or with different firmware, ...


## A Second Word of Caution

This is not precise-to-the-millisecond analysis.  The timestamps are when the logger application receives the first `DataReceived` event.  As a separate exercise I will hook up the Salae logic analyser to get precise latency timings.

For this exercise though, the timings are fit for purpose.


## Summary

The data logger appears to repeat this cycle every 300 seconds.

The data logger sends some non-compliant modbus data (unless someone can correct me).

The data logger sends WiFi signal information back to the inverter, which gets NAK'd.

The data logger appears to scan for 10 inverters (ID 1 through 10).


## 300 Second Window Analysis

The time offset was determined by the pattern which appears to be at the start of each 5 minute cycle.

Format: minute:second.millisecond

Notes that are blank are merely repeated packets, but for a different server ID.


Time Offset|Sent By|Data|CRC Status|Notes
---|---|---|---|---
00:00.000|Data Logger|`01 04 88 B8 00 01 9A 4F`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x88BD) - 35000<br />**Quantity of Input Registers:** (0x0001) - 1
00:00.140|Inverter|`01 04 02 20 30 A0 E4`|Pass|Register value: 0x2030 (1 phase low voltage energy storage inverter)
00:00.233|Data Logger|`01 04 80 E8 00 19 98 34`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x80E8) - 33000<br />**Quantity of Input Registers:** (0x0019) - 25
00:00.420|Inverter|`01 04 32 31 02 00 37 00 3D 00 01 36 30 33 31 30 32 30 32 32 37 30 34 30 31 31 36 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 17 00 07 00 06 08 5F`|Pass|25 registers returned
00:00.529|Data Logger|`01 04 81 01 00 19 48 3C`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x8101) - 33025<br />**Quantity of Input Registers:** (0x0019) - 25
00:00.810|Inverter|`01 04 32 00 0F 00 10 00 0A 00 00 00 00 0D 8C 00 00 00 83 00 00 03 14 00 63 00 D7 00 00 0B 5D 00 00 02 2F 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 08 84 6C E2`|Pass|25 registers returned
00:00.966|Data Logger|`01 04 81 1A 00 19 38 3B`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x811A) - 33050<br />**Quantity of Input Registers:** (0x0019) - 25
00:01.214|Inverter|`01 04 32 00 1B 08 50 00 1B 00 00 00 00 00 00 00 00 00 00 04 80 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 08 00 00 0F 20 00 00 09 8F 00 00 56 F7`|Pass|25 registers returned
00:01.354|Data Logger|`01 04 81 33 00 19 E9 F3`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x8133) - 33075<br />**Quantity of Input Registers:** (0x0019) - 25
00:01.636|Inverter|`01 04 32 00 00 00 30 00 00 00 00 00 00 04 2E FF FF FF F6 00 00 04 2E 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 01 01 49 13 81 00 03 F8 2F 00 00 00 08 00 00 33 99`|Pass|25 registers returned
00:01.776|Data Logger|`01 04 81 50 00 19 19 ED`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x8150) - 33104<br />**Quantity of Input Registers:** (0x0019) - 25
00:02.008|Inverter|`01 04 32 2A F8 03 E8 00 00 00 00 00 00 00 00 00 00 00 00 00 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 08 00 00 00 00 00 00 00 00 00 1C 65 7E 09 84 43 9B`|Pass|25 registers returned
00:02.147|Data Logger|`01 04 81 6C 00 19 D9 E1`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x816C) - 33132<br />**Quantity of Input Registers:** (0x0019) - 25
00:02.411|Inverter|`01 04 32 00 01 01 FD 00 14 00 01 0D 3A 09 8F 00 30 00 64 00 64 13 9F 00 0B 00 00 01 F4 00 00 00 00 03 ED 00 00 00 00 00 65 00 00 04 46 00 00 00 00 00 00 00 00 94 FF`|Pass|25 registers returned
00:02.580|Data Logger|`01 04 81 88 00 19 99 D6`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x8188) - 33160<br />**Quantity of Input Registers:** (0x0019) - 25
00:02.908|Inverter|`01 04 32 00 04 00 00 04 20 00 1E 00 1E 00 00 04 CD 00 14 00 2A 00 00 02 FB 00 01 00 04 00 00 04 49 00 08 00 1B 00 00 0D 04 00 53 00 CC 00 00 00 00 0B 9F 00 00 AB A5`|Pass|25 registers returned
00:03.079|Data Logger|`01 04 81 BD 00 19 89 D8`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x81BD) - 33213<br />**Quantity of Input Registers:** (0x0019) - 25
00:03.404|Inverter|`01 04 32 00 11 00 0A 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 0D E2`|Pass|25 registers returned
00:03.575|Data Logger|`01 04 81 D6 00 14 39 C1`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x81D6) - 33238<br />**Quantity of Input Registers:** (0x0019) - 20
00:03.900|Inverter|`01 04 28 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 02 09 84 00 80 00 00 00 00 00 00 00 00 00 00 46 D9`|Pass|20 registers returned
00:04.007|Data Logger|`01 04 81 E2 00 19 B9 CA`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x81E2) - 33250<br />**Quantity of Input Registers:** (0x0019) - 25
00:04.333|Inverter|`01 04 32 00 02 09 84 00 80 00 00 00 00 00 00 00 00 00 00 00 57 00 00 00 00 00 00 00 00 00 00 00 57 00 00 00 8C 00 00 00 00 00 00 00 00 00 00 00 8C 00 00 00 A6 DE 85`|Pass|25 registers returned
00:04.502|Data Logger|`01 04 81 FB 00 19 68 0D`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x81FB) - 33275<br />**Quantity of Input Registers:** (0x0019) - 25
00:04.815|Inverter|`01 04 32 00 00 00 00 00 00 00 00 00 00 00 A6 00 39 13 83 00 01 2A 46 00 01 AC AD 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 1E 00 14 00 64 55 B9`|Pass|25 registers returned
00:05.016|Data Logger|`02 04 88 B8 00 01 9A 7C`|Pass|**ID:** (0x02) - 2<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x88BD) - 35000<br />**Quantity of Input Registers:** (0x0001) - 1<br />No response from inverter.
00:07.024|Data Logger|`02 04 8C A0 00 19 1B 41`|Pass|**ID:** (0x02) - 2<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x8CA0) - 36000<br />**Quantity of Input Registers:** (0x0001) - 1<br />No response from inverter.
00:09.022|Data Logger|`02 04 0B B7 00 19 83 F1`|Pass|**ID:** (0x02) - 2<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x0BB7) - 2999<br />**Quantity of Input Registers:** (0x0001) - 1<br />No response from inverter.
00:11.040|Data Logger|`02 04 80 E8 00 19 98 07`|Pass|**ID:** (0x02) - 2<br />**Function:** (0x04) - Read Input Registers<br />**Starting Address:** (0x80E8) - 33000<br />**Quantity of Input Registers:** (0x0001) - 1<br />No response from inverter.
00:13.059|Data Logger|`7E 02 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A3`|Fail|This does not appear to be a valid modbus packet?
00:16.008|Data Logger|`03 04 88 B8 00 01 9B AD`|Pass
00:18.013|Data Logger|`03 04 8C A0 00 19 1A 90`|Pass
00:20.016|Data Logger|`03 04 0B B7 00 19 82 20`|Pass
00:22.015|Data Logger|`03 04 80 E8 00 19 99 D6`|Pass
00:24.036|Data Logger|`7E 03 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A4`|Fail
00:27.002|Data Logger|`04 04 88 B8 00 01 9A 1A`|Pass
00:29.018|Data Logger|`04 04 8C A0 00 19 1B 27`|Pass
00:31.022|Data Logger|`04 04 0B B7 00 19 83 97`|Pass
00:33.030|Data Logger|`04 04 80 E8 00 19 98 61`|Pass
00:35.029|Data Logger|`7E 04 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A5`|Fail
00:37.997|Data Logger|`05 04 88 B8 00 01 9B CB`|Pass
00:40.012|Data Logger|`05 04 8C A0 00 19 1A F6`|Pass
00:42.029|Data Logger|`05 04 0B B7 00 19 82 46`|Pass
00:44.018|Data Logger|`05 04 80 E8 00 19 99 B0`|Pass
00:46.038|Data Logger|`7E 05 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A6`|Fail
00:49.007|Data Logger|`06 04 88 B8 00 01 9B F8`|Pass
00:51.015|Data Logger|`06 04 8C A0 00 19 1A C5`|Pass
00:53.020|Data Logger|`06 04 0B B7 00 19 82 75`|Pass
00:55.023|Data Logger|`06 04 80 E8 00 19 99 83`|Pass
00:57.030|Data Logger|`7E 06 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A7`|Fail
01:00.016|Data Logger|`07 04 88 B8 00 01 9A 29`|Pass
01:02.012|Data Logger|`07 04 8C A0 00 19 1B 14`|Pass
01:04.020|Data Logger|`07 04 0B B7 00 19 83 A4`|Pass
01:06.025|Data Logger|`07 04 80 E8 00 19 98 52`|Pass
01:08.042|Data Logger|`7E 07 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A8`|Fail
01:11.007|Data Logger|`08 04 88 B8 00 01 9A D6`|Pass
01:13.010|Data Logger|`08 04 8C A0 00 19 1B EB`|Pass
01:15.027|Data Logger|`08 04 0B B7 00 19 83 5B`|Pass
01:17.016|Data Logger|`08 04 80 E8 00 19 98 AD`|Pass
01:19.034|Data Logger|`7E 08 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 A9`|Fail
01:22.005|Data Logger|`09 04 88 B8 00 01 9B 07`|Pass
01:24.006|Data Logger|`09 04 8C A0 00 19 1A 3A`|Pass
01:26.025|Data Logger|`09 04 0B B7 00 19 82 8A`|Pass
01:28.018|Data Logger|`09 04 80 E8 00 19 99 7C`|Pass
01:30.035|Data Logger|`7E 09 A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 AA`|Fail
01:33.016|Data Logger|`0A 04 88 B8 00 01 9B 34`|Pass
01:35.001|Data Logger|`0A 04 8C A0 00 19 1A 09`|Pass
01:37.019|Data Logger|`0A 04 0B B7 00 19 82 B9`|Pass
01:39.013|Data Logger|`0A 04 80 E8 00 19 99 4F`|Pass
01:41.030|Data Logger|`7E 0A A1 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 AB`|Fail
01:44.013|Data Logger|`01 10 AA 52 00 02 04 00 03 00 58 00 17`|Pass|**ID:** (0x01) - 1<br />**Function:** (0x10) -  Write Multiple Registers<br />**Starting Address:** (0xAA52) - 43602<br />**Quantity of Input Registers:** (0x0002) - 1<br />WiFi Status & Signal Strength.
01:44.122|Inverter|`01 90 03 0C 01`|Pass|**ID:** (0x01) - 1<br />NAK<br />**Exception Code:** (0x03) - 3
02:00.001|Data Logger|`01 10 AA 52 00 02 04 00 03 00 58 00 17`|Pass
02:00.128|Inverter|`01 90 03 0C 01`|Pass
03:00.003|Data Logger|`01 10 AA 52 00 02 04 00 03 00 58 00 17`|Pass
03:00.129|Inverter|`01 90 03 0C 01`|Pass
04:00.002|Data Logger|`01 10 AA 52 00 02 04 00 03 00 58 00 17`|Pass
04:00.218|Inverter|`01 90 03 0C 01`|Pass
04:59.996|Data Logger|`01 04 88 B8 00 01 9A 4F`|Pass|Shown here to demonstrate this is the same frame as offset 00:00.000


## Observations

The data required for SolisCloud for my inverter takes just 4.815 seconds from the origin.

The logger spends from 4.815 seconds through to 1:44 looking for IDs 2 thru 10.

The remainder of the tine the logger sends WiFi status & signal strength on the minute, every minute, but not the 5th minute.

My first register dump reads registers in blocks of 50 (100 bytes) which reduces the time required even further.

## Registers Read Summary
Starting Address|Number of Registers|Register Range|Notes
---|---|---|---
0x88B8 (35000)|1|35000
0x80E8 (33000)|25|33000 - 33024|The date is in this block
0x8101 (33025)|25|33025 - 33049|The time is in this block.  Could be problems on midnight rollover?
0x811A (33050)|25|33050 - 33074
0x8133 (33075)|25|33075 - 33099
0x8150 (33104)|25|33104 - 33128|4 registers skipped
0x816C (33132)|25|33132 - 33156|3 registers skipped
0x8188 (33160)|25|33160 - 33184|3 registers skipped
0x81BD (33213)|25|33213 - 33237|28 registers skipped
0x81D6 (33238)|20|33238 - 33257|20 registers in this block
0x81E2 (33250)|25|33250 - 33274|8 registers overlap
0x81FB (33275)|25|33275 - 33299
