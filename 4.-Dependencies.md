The `First` and `Second Scenarios` do not use network emulation, so you simply need to:

- [Unity account](https://unity.com/products) (Free accounts for personal or student use)
    - [Unity Hub](https://unity.com/download)
        - [Unity 2022.3.22f1](https://unity.com/releases/editor/archive) (Tested version of the editor)
- [Python](https://www.python.org/downloads/) (Tested on 3.13.1) or [Python from the Microsoft Store](https://apps.microsoft.com/detail/9pnrbtzxmb4z?hl=en-us&gl=US)
    - [Pip 21.2.3](https://www.liquidweb.com/blog/install-pip-windows/) (or higher) [(Make sure the PATH environment variable knows it)](https://stackoverflow.com/questions/62088784/how-to-install-pip-on-windows)
        - [Pandas] (pip install pandas)
        - [Seaborn] (pip install seaborn)
        - [Matplotlib] (pip install matplotlib)
        - [Numpy] (pip install numpy)

For the `Third Scenario` we show the integration with Mininet-WiFi, so you also need the following:

- [VirtualBox 7.1.4](https://download.virtualbox.org/virtualbox/7.1.4/) (Only tested on Windows)
- [Mininet-WiFi](https://drive.google.com/file/d/1R8n4thPwV2krFa6WNP0Eh05ZHZEdhw4W/view?usp=sharing) (Pre-configured Virtual Machine image)
- [.NET SDK 9.0](https://dotnet.microsoft.com/pt-br/download/dotnet/9.0) (Required for integration with VSCode and Unity libraries)
- [Scapy](https://scapy.readthedocs.io/en/latest/installation.html)
- [Npcap 1.8](https://npcap.com/#download) (or higher)
- [WinPcap](https://www.winpcap.org/install/)

To help understand the algorithms and codes created in **UNetyEmu**, we recommend using:

- [VSCode](https://code.visualstudio.com/download) with the following extensions:
    - Unity
    - C# Dev Kit
    - C#
    - .NET Install Tool
    - Python
    - Pylance
    - Rainbow CSV