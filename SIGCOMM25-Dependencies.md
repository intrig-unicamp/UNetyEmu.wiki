[Wiki Documentation Home](Home) > [SIGCOMM25 Home](SIGCOMM25-Home) > Dependencies

The `First` and `Second Scenarios` do not use network emulation, so you need the following on `Windows`:

- [Unity account](https://unity.com/products) (free accounts for personal or student use)
    - [Unity Hub 3.11.1](https://unity.com/download) (or higher)
        - [Unity 2022.3.22f1](https://unity.com/releases/editor/archive) (tested version of the editor)
- [Python 3.9 from Python.org](https://www.python.org/downloads/) or [Python 3.9 from the Microsoft Store](https://apps.microsoft.com/search/publisher?name=Python+Software+Foundation&hl=en-us&gl=US)
    - [Pip 24.2](https://www.liquidweb.com/blog/install-pip-windows/) (or higher). Make sure the PATH environment variable knows it ([How to install pip on windows](https://stackoverflow.com/questions/62088784/how-to-install-pip-on-windows))
        - [Pandas 2.2.2] (pip install pandas)
        - [Matplotlib 3.9.2] (pip install matplotlib)
        - [Numpy 1.26.4] (pip install numpy)
        - [Seaborn 0.13.2] (pip install seaborn)

For the `Third Scenario` we show the integration with Mininet-WiFi, so you also need the following:

- [VirtualBox 7.1.4](https://download.virtualbox.org/virtualbox/7.1.4/) (tested version of the editor)
    - [Mininet-WiFi last version](https://drive.google.com/file/d/1R8n4thPwV2krFa6WNP0Eh05ZHZEdhw4W/view?usp=sharing) (pre-configured Virtual Machine image)
- [.NET SDK 9.0](https://dotnet.microsoft.com/pt-br/download/dotnet/9.0) (required for integration with VSCode and Unity libraries)
- [Npcap 1.81](https://npcap.com/#download) (or higher)
    - [Scapy 2.6.1](https://scapy.readthedocs.io/en/latest/installation.html)
- [WinPcap 4.1.3](https://www.winpcap.org/install/)

For a better understanding of the code available in **UNetyEmu**, we recommend using on Windows:

- [VSCode](https://code.visualstudio.com/download) with the following extensions:
    - Unity (tested version: 1.1.0)
    - C# Dev Kit (tested version: 1.16.6)
    - C# (tested version: 2.69.22)
    - .NET Install Tool (tested version: 2.2.8)
    - Python (tested version: 2025.2.0)
    - Rainbow CSV (tested version: 3.18.0)

Finally, when using `Mininet-WiFi` in the Virtual Machine, we also recommend installing [VSCode](https://code.visualstudio.com/docs/setup/linux#_snap) using Snap.