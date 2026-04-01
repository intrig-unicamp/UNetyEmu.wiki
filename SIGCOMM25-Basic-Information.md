[Wiki Documentation Home](Home) > [SIGCOMM25 Home](SIGCOMM25-Home) > Basic Information

In order to take advantage of all the network features of Mininet-WiFi on `Linux`, and also to take advantage of the compatibility and optimization of Unity on `Windows`, **UNetyEmu** uses both operating systems. 

Thus, the basic `hardware` requirements are as follows:

| Component       | Windows Requirements | Virtual Machine Requirements |
|---------------|-----------------------------|--------------------------------|
| Operating System | Windows 10 or 11 | Lubuntu 20.04 |
| Processor    | Intel Core i7  | Same as Host (using 1 CPU or more, if possible)  |
| RAM          | 16 GB                         | 2 GB or more, if possible       |
| Available Storage      | 10 GB                    | 20 GB                     |
| Graphics Card | GeForce GTX 1650 (tested version) | Virtual Machine Graphics Adapter  |

Additionally, the basic `software` requirements are as follows:

| Component       | Unity on Windows | Mininet-WiFi on Lubuntu  |
|---------------|-----------------------------|--------------------------------|
| Version | 2022.3.22f1 | Latest version available [here](https://github.com/intrig-unicamp/mininet-wifi) |

Continued to Page Dependencies, for a more detailed description of the software required to enable both the simulation in `Unity` and the emulation in `Mininet-WiFi`.

In this first version of **UNetyEmu**, we present three different scenarios. The scenarios include a simple version to discover different features of **UNetyEmu** (such as different types of drones, different sensors, different algorithms), to a complex one covering a logistical packet delivery scenario using the Mininet-WiFi network emulator.