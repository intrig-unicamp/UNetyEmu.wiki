To install **UNetyEmu** and run the first two scenarios, follow the next subsections:
- ***Getting started with Unity*** 
- ***UNetyEmu Basic Setup using Unity*** 

To run the third scenario, follow, in addition to the subsections mentioned above, those related to Mininet-WiFi. In other words, follow the next subsections:

- ***Getting started with Unity*** 
- ***UNetyEmu Basic Setup using Unity***
- ***Getting started with Mininet-WiFi***
- ***UNetyEmu Basic Setup using Mininet-WiFi***. 


## Getting started with Unity

1. Before anything, make sure you create or have access to a Unity account. Unity has free plans for [student (post-secondary and high school)](https://unity.com/products/unity-student) or [personal](https://unity.com/products/unity-personal) use;

2. Download, install, and open [Unity Hub](https://unity.com/download). You will need to `Sign in` with your user account;

![UnityHub](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/UnityHub.png)

![UnityHub](ImagesDoc/UnityHub.png)

3. If this is your first time in `Unity Hub`, you will probably see a recommendation to install the latest version of Unity that we don't need it, therefore, simply select `Skip installation`;

![UnityHubInstall](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/UnityHubInstall.jpeg)

5. Go to `Preferences` and make sure you have [activated your license](https://support.unity.com/hc/en-us/articles/211438683-How-do-I-activate-my-license) to be able to install the correct version of the `Unity Editor` and correctly load the **UNetyEmu** project;

![UnityHubPreferences](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/UnityHubPreferences.png)

6. Now, go to `Installs -> Install Editor -> Archive` and click  on the link `download archive`, this will open a website with all versions of the Unity Editor available for [download](https://unity.com/releases/editor/archive);

![Install](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Install.png)

7. Search for version `2022.3.22f1` and select the `Install` button on the website, this will redirect to `Unity Hub`;

![InstallVersion](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/InstallVersion.png)

8. `Continue` with the installation of the `Unity Editor` and wait for it to finish. Now, you are ready to load the **UNetyEmu** project in `Unity Hub` using the `Unity Editor` just installed. If you had any problems with the installation of the `Unity Editor`, follow the [Unity installation manual](https://unity.com/releases/editor/whats-new/2022.3.22).

![ContinueInstallation](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/ContinueInstallation.jpeg)

![WaitInstallation](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/WaitInstallation.jpeg)



## UNetyEmu Basic Setup using Unity


1. Downloaded the project `UNetyEmu.zip` or cloned the repository:

[https://github.com/intrig-unicamp/UNetyEmu](https://github.com/intrig-unicamp/UNetyEmu)

2. Open `Unity Hub`, go to `Projects -> Add -> Add project from disk`;

![AddProject](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/AddProject.png)

3. Find the `UNetyEmu` folder, and select Open;
> NOTE: `Unity` needs the whole folder named `UNetyEmu` to open the project correctly

![OpenProject](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/OpenProject.png)

4. Once the project has been loaded, select it once to open;

![Open](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Open.png)

5. Wait for Unity to open the project;

![OpenUNetyEmu](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/OpenUNetyEmu.png)

6. If this is the first time you open a `Unity` project, you will notice that `Unity Editor` contains important toolbars and windows. On the left side is the `Hierarchy`, in the center are the `Scene` and `Game` windows, while on the right side is the `Inspector`. Also, at the bottom left are the `Project` folders, and to the right is the `Console` where messages will be displayed during the simulation of the scenarios;
 
>If you find any messages about rebuilding libraries or `.meta` files, don't worry, you can simply disregard them and click on the `Clear` button in the `Console`

![FirstView](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/FirstView.png)

7. In the `Projects` window, find the `Assets / Scenes` folder. Here you will find the three scenarios available in **UNetyEmu**.

![OpenScenarios](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/OpenScenarios.png)



## Getting started with Mininet-WiFi

This setup process consists of performing different configuration steps so that network emulation really happens when communicating `Unity` with `Mininet-WiFi`. Therefore, we will detail what to do on both sides [Windows] and [Mininet-WiFi VM].


### [Windows] Import the Mininet-WiFi VM image

The [Mininet-WiFi VM image](https://drive.google.com/file/d/1R8n4thPwV2krFa6WNP0Eh05ZHZEdhw4W/view?usp=sharing) is around 7.4GB and is currently named as `mn-wifi-vm.ova`. To import it, do the following:

1. Install and open the [Oracle VirtualBox Manager](https://download.virtualbox.org/virtualbox/7.1.4/);

2. Go to `File -> Import Appliance`;

![vm1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/vm1.png)

3. Find and open the `mn-wifi-vm.ova` file. Select `Finish` and wait for the appliance to be imported;

![vm2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/vm2.png)


### [Windows] Configure network adapters in the Mininet-WiFi VM

After we import `mn-wifi-vm.ova`:

4. Select `mn-wifi` VM and go to `Settings -> Network`;

5. Set `Adapter 1` to `Bridged Adapter` and `Promiscous Mode` to `Allow All`;

![vm5](https://hackmd.io/_uploads/HyczrhHjJe.png)

6. Then, add `Adapter 2` as `Host-Only Adapter` and `Promiscuous Mode` to `Allow All`;

![vm6](https://hackmd.io/_uploads/HJKQHhBj1g.png)

> Some users reported there might be a bug in VirtualBox regarding the number of virtual adapters being limited to 1. To fix this, follow this [link](https://superuser.com/questions/732999/virtualbox-cant-add-2nd-adapter-to-network-for-vm). In addition, if the VM is not running and is saved, you will need to start the `mn-wifi` VM. Then, right click on the VM and select `Stop -> Power Off`. You cannot add a network adapter in the saved state

7. Check which network adapter is the Host-Only Network. For instance, in the image below it is `192.168.56.1/24`;

![vm7](https://hackmd.io/_uploads/BkLEr2rokx.png)



### [Windows] Configure persistent rules

8. Given the Host-Only Network's IP, find and run `PowerShell` as administrator. Add a persistent rule to forward traffic directly through `Adapter 1` in the VM. To do this, run the following command:

```
route -p add 10.0.0.0 mask 255.0.0.0 192.168.56.101 metric 1
```

9. Do the same to allow traffic through Docker built-in interface at the VM:

```
route -p add 172.17.0.0 mask 255.0.0.0 192.168.56.101 metric 1
```

10. Make sure your `route print` for IPv4 rules looks like this:

![route](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/route.png)

> NOTE: `192.168.56.101` is the IP of the Host-Only Adapter. Make sure you replace the rules with the correct IP if it differs from the guidelines.


### [Mininet-WiFi VM] Run the VM

11. Start the `mn-wifi` VM. Open a terminal and run the following command:
```
ifconfig
```

12. Identify which interface is *Bridged* and *Host-Only*;

![IP](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/IP.png)

> We already identified the Host-Only Network (Step 7) as `192.168.56.1/24`. Consequently, `enp0s8` is the Host-Only virtual interface (`Adapter 2`) where most of the traffic will go through after we install the routing rules on the Host-side - i.e., where Unity is running -, while `enp0s3` is the Bridge Adapter (`Adapter 1`)


### [Windows] Set the correct adapter to dynamically retrieve the Bridge IP

13. Since `Adapter 1` is the Bridge and `Adapter 2` is the Host-Only, we need to open the C# Script `UNetyEmu/Assets/Scripts/Network/BaseStationMininetWifi.cs` and simply make sure that the `adapterIndex` variable is set to `1` (Adapter 2), because the iteractive messages to `Mininet-WiFi` follow a specific route through this adapter. Also, make sure that the `vmName` variable matches with the virtual machine name;

![BaseStation](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/BaseStation.png)



### [Windows] Configure Windows Firewall

14. Besides the routing configuration at the host (Unity-side), we have to **EITHER** `a.` Disable the firewall, or `b.` Create inbound/outbound rules.


#### [Windows] Option a. Disable the Firewall for private networks

15. Search for: `Windows Defender Firewall with Advanced Security` and click on `Windows Defender Firewall Properties`;

![Firewall1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Firewall1.png)

16. Change the `Firewall state` to `Off`, select `Apply`, and then `Ok`;

![Firewall2](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Firewall2.png)

> NOTE: When you have finished using UNetyEmu, do not forget to re-enable the Firewall

#### [Windows] Option b. Create inbound/outbound rules

15. Search for: `Windows Defender Firewall with Advanced Security`. We are going to create rules for both inbound and outbound, for both TCP and UDP, allowing traffic on all ports;

![Rules1](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Rules1.png)

16. Select `Inbound Rules` and then `New rule`;

![Firewall3](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Firewall3.png)

17. Rule Type as `Port`;

![Port](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/Port.png)
    
18. For simplicity, make all ports available;

![tcp](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/tcp.png)
    
> NOTE: Remember that this process is for both `TCP` and `UDP`, and in both cases `inbound` and `outbound` rules are created


19. Mark to `Allow the connection`;

![conec](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/conec.png)

20. Uncheck Public, and keep Domain and Private checked (for security reasons);

![public](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/public.png)

21. Name the rules as: 

- Allow all TCP from VM (inbound)
- Allow all UDP from VM (inbound)
- Allow all TCP to VM (outbound)
- Allow all UDP to VM (outbound)

![name](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/name.png)

> NOTE: Consider all the steps were made sucessfully in order for the simulation to work!



## UNetyEmu Basic Setup using Mininet-WiFi

Once all the configurations are finished, and you have also completed the installation of all the dependencies, we are going to copy the necessary **UNetyEmu** files inside the `mn-wifi` virtual machine.

1. Copy all scripts from `UNetyEmu\Assets\Scripts\Network\mininet` into a folder in the `mn-wifi` VM;

### In Mininet-WiFi VM:

2. Make sure the script `remove_running_containers.sh`, which is among the copied files, has permission to execute. To do this, run the following command:
```
sudo chmod +x remove_running_containers.sh
```
> Sometimes the substring '\r' ends up being copied along with the script, preventing it from being correctly recognized. To avoid this, you can apply a filter with `sed` by following the command: 
> `sed -i 's/\r$//' remove_running_containers.sh`

3. Run the following command to remove any open containers, if there are any:

```
sudo ./remove_running_containers.sh
```

![mininet](https://raw.githubusercontent.com/intrig-unicamp/UNetyEmu/main/ImagesDoc/mininet.png)

**Congratulations**, **UNetyEmu** is fully installed on both operating systems, and you are ready to run any scenario. 
