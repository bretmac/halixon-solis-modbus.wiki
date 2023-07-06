## Introduction

There has been so much conflicting information in Facebook groups about what the S3-WIFI-ST WiFi logger actually does, and at what cadence.

The following table documents what has been observed on my system.

This is useful as it will give confirmation of what registers are required by SolisCloud, and therefore any local solution would probably need the same set.  [A dump of the first 157 values from the first 300 registers has pretty much confirmed this, however].

### Approach

![Serial Logger](https://github.com/bretmac/halixon-solis-modbus/assets/44399243/a9364217-fc53-4d01-a448-a137b3423e5c)

Using 2 x FT232 TTL to USB devices and a .NET6 console application to listen to both ports and log received data.


### A Word of Caution

The S3-WIFI-ST is a black box, right?  Only Solis knows its behavior.  This is a snapshot made over a very short period of time, on one inverter model and one WiFi logger, running one particular version of firmware.  It's impossible for me to validate that the behavior would be the same, for example, on a non-hybrid inverter, or a different model, of with different firmware, ...


### A Second Word of Caution

This is not precise-to-the-millisecond analysis.  The timestamps are when the logger application receives the first `DataReceived` event.  As a separate exercise I will hook up the Salae logic analyser to get precise latency timings.

For this exercise though, the timings are fit for purpose.


## Summary

The data logger appears to repeat this cycle every 300 seconds.

The data logger sends some non-compliant modbus data (unless someone can correct me).

The data logger sends WiFi signal information back to the inverter, which gets NAK'd.

The data logger appears to scan for 10 inverters (ID 1 through 10).


## 300 Second Window Analysis

