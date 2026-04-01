[Wiki Documentation Home](Home) > [SBRC25 Home](SBRC25-Home) > Download Preconfigured Virtual Machines

In this page you can download two Virtual Machines (VM) with `.ova` extension containing both operating systems, one for `Windows` (Unity Editor), and one for `Linux` (Mininet-WiFi). 

These VMs are preconfigured with all the necessary dependencies to be able to run **UNetyEmu** with all its network emulation capabilities, ideal to test the Third Scenario available.

## Download VMs

1. Download the preconfigured Virtual Machine with [Windows + Unity Editor](https://drive.google.com/file/d/1c7oj1ZaByCtYNxLwK3EJuS8JPkcik2IV/view?usp=sharing)
2. Download the preconfigured Virtual Machine with [Linux + Mininet-WiFi](https://drive.google.com/file/d/17_RpYS8yq2N7gjtFKKYiKiTBsVTFD3rW/view?usp=sharing)
3. Download and install [VirtualBox 7.1.4](https://download.virtualbox.org/virtualbox/7.1.4/) (tested version) on your Host PC, in order to load the preconfigured VMs

> NOTE: You need at least 16 Gigas of RAM in the Host PC to be able to open **at the same** time the VM with Windows (8 Gb) and the VM with Linux (2 Gb).

## Import Appliances in Virtual Box

1. Open Virtual Box, select `File -> Import Appliances`. Next, identify and `Open` the VM, and then click `Finish`. Do the same process for both VMs and wait until they finish loading;

![ImportAppliances](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/ImportAppliances.png)

2. Once both VMs are imported, select one of them and click on Settings. Then, go to `Network -> Adapter 1`, and generate a new `MAC address` by clicking on the button as shown by the red arrows in the image below. Do the same for `Adapter 2`. Repeat this process for the other VM, likewise for both network `Adapters`;

![MACVMs](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/MACVMs.png)

3. Select each VM and click on `Start`. Wait until both VMs start successfully.

![WindowsAndLinux](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/WindowsAndLinux.png)

> NOTE: Windows contains one administrator (`UNetyEmu`) and one user account (`UNetyEmuUser`). By default, the Windows VM automatically boots to the `UNetyEmuUser` account. In case you are logged in to the administrator account, log out and log in to the `UNetyEmuUser` account. It is important to run the Unity Editor from a user and not from the administrator, to avoid problems when running scripts


## Identify VM IP addresses

1. On `Linux`, open a terminal and run the following:

```
ifconfig
```

Identify which IP address is assigned on the adapter named `enp0s8`. In this example, the IP assigned to the Linux VM is `192.168.56.103`:

![IPLinux](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/IPLinux.png)

2. On `Windows`, go to `Start`, right click on the `Windows PowerShell` application and run as Administrator. When a message appears to enter the administrator password, simply select `Yes` as there is no administrator password. Once Windows PowerShell is open, run the following command:

```
route print
```

Identify if the persistent routes have the same `IP` address that was assigned to the Linux VM (the one we determined in the previous step). If in your case it matches, skip this step and continue with step 3. If they are not the same, as in this example, we must update the persistent routes removing the route that is now with IP `192.168.56.101` and adding the new route for IP `192.168.56.103`:

![RouteWindows](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/RouteWindows.png)

To change the persistent route, we first delete the current route by executing the following:

```
route delete 10.0.0.0
```

Then, we add the following command: `route -p add 10.0.0.0.0 mask 255.0.0.0 <<IP assigned to the Linux VM>> metric 1`. In this example:

```
route -p add 10.0.0.0 mask 255.0.0.0 192.168.56.103 metric 1
```

Just for checking, we run the command again: `route print`, and we should observe in the persistent routes the correct `IP` assigned to the Linux VM, in our example, the IP `192.168.56.103`

![NewRouteWindows](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/NewRouteWindows.png)

3. Finally, on `Windows`, we open `Visual Studio Code`. By default, it will open in the Script `UNetyEmu/Assets/Scripts/Network/BaseStationMininetWifi.cs`. In line 63, let's verify/correct that the `IP` assigned to the Linux VM is also correct, then save the document with Ctrl+S:

![mmWiFiVMIP](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/mmWiFiVMIP.png)

## Run simulation/emulation of the Third scenario

1. On `Windows`, open `Unity Hub` and click on the `UNetyEmu` project. When it finishes opening, the `First Scenario` will be displayed. Now, double click on the `Third Scenario`;

![OpenUNetyEmuInVM](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/OpenUNetyEmuInVM.png)

![OpenThirdScenarioVM](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/OpenThirdScenarioVM.png)

2. On `Linux`, open `Start -> Programming -> Visual Studio Code`. By default, it will open in the `mininet_topo.py` script. In the terminal run the script using:

```
sudo python mininet_topo.py
```

`Linux` will wait for a Unity connection;

3. On `Windows`, run the `Third Scenario` and wait for the connection to be established.

![StartThirdScenarioVM](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/StartThirdScenarioVM.png)

Once the emulation has been started, `Mininet-WiFi` will create the corresponding nodes and start the network consisting of the base station and the two drones. Then, Observe virtual drones appearing in the VM, with its positioning being dinamically modified as they move at `Unity` side. Here, `ap1` is the base station from `Unity`, represented as an access point object in `Mininet-WiFi`, while `DRO001A` and `DRO002B` are container objects representing the drones.

The third scenario uses Unity and integrates network emulation into a package delivery simulation involving two drones in a city. It includes new static objects in the scene, such as benches, a car, and a base station. The experiment begins with the `mininet_topo.py` script running in the virtual machine. `Unity` then sends the base station and drone positions to `Mininet-WiFi`, which processes the data and returns the coverage radius. After Unity receives the coverage signal from Mininet-WiFi, the drones are notified of their missions and start delivering packages throughout the city.


## Results

Once the two drones have delivered their packages and returned to their starting blue DronePads, you can stop the simulation in `Unity` and end the emulation in `Mininet-WiFi` by entering `Exit` in the command line.

In both `Unity` and `Mininet-WiFi`, relevant information over time is stored. Here is how to display the results:

#### In Mininet-WiFi VM:

1. Go to the main folder where the `mininet_topo.py` file was executed. There, you will find new files created after running the experiment. The files named `DRO001A_rssi_XXXXXX_XXXXXX.csv` and `DRO002B_rssi_XXXXXX_XXXXXX.csv` store the Received Signal Strength Indication (RSSI) of each drone during its packet delivery trajectory;

![results1mf](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results1mf.png)

2. To display this data in a plot over time, open the `generate_rssi_graph.py` file and edit the `csv_filenames` variable to match the names of the `.csv` files that were just created;

![results2mf](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results2mf.png)

3. Run the `generate_rssi_graph.py` Script, and as a result, you will get an image like the one shown below:

![results3mf](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results3mf.png)

#### In Unity:

4. Go to folder `UNetyEmu\Assets\MissionsLogs`. Here, you will see the `MissionsLogs_XXXXXX_XXXXXX.csv` file that contains several indicators over time that were saved, such as Player Name, Current Time, Latitude, Longitude, and Altitude, among others;

![results1un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results1un.png)

5. To display this data, open the `plotMissionsLogsResult.py` file and edit the `csv_filename` variable to match the name of the `.csv` file that were just created;

![results2un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results2un.png)

6. Run the `plotMissionsLogsResult.py` Script, and as a result, you will get the following graphs:

![results3un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results3un.png)

![results4un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results4un.png)

![results5un](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/refs/heads/main/ImagesDoc/results5un.png)

This scenario combines physical simulation with network emulation to enable realistic comparisons and consistent result validation. This reproducibility accelerates research while enhancing reliability and robustness. The work significantly contributes to validating algorithms for future smart cities, particularly in logistics, planning, and air traffic management within 5G-enabled environments.

>If you are interested in looking in more detail all the initial settings of all the scenarios available in **UNetyEmu**, you can refer to Page Experiments.
