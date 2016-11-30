Windows Installation
--------------------

Pre-installation step
---------------------

1.  CoUnSiL needs up-to-date of [Java](https://www.java.com/en/download/) toolkit. Its installation is described at [its webpage](https://www.java.com/en/download/help/download_options.xml).

### Installation using the installer

1.  We prepared the GUI installer for Windows. It is available [here](http://www.sitola.cz/counsil/CoUnSiL-1.5.exe).
2.  Run the installer, it will guide you through the installaciton process (see below)
3.  The installer installs CoUnSiL client to requested folder (default folder is C:/Program Files/counsil). The installation includes also UltraGrid and tools for testing network connections PortQry and iperf.
4.  Follow the guide at [First run](/First_run "wikilink").
5.  CoUnSiL client will ask for an exception for application *C:/ultragrid/uv.exe* on the first run. Confirmation of this exception requires administrators privileges.

*Note: The language of the installer changes according to your systems' default language. Although the following screenshots are in the Czech language, the screens are identical in all language mutations (Czech, Slovak, English).*

**Installer startup phase.**

![win1](./Soubory/win1.png)

![win2](./Soubory/win2.png)

**Introduction screen of the installer**

![win03](./Soubory/win03.png)

**License agreement** (required)

![win04](./Soubory/win04.png)

**Path to the CoUnSiL installation folder**

![win05](./Soubory/win05.png)

**Start menu group creation** (optional)

![win06](./Soubory/win06.png)

**Shortcut creation on the desktop** (optional)

![win07](./Soubory/win07.png)

**Installation process**

![win08](./Soubory/win08.png)

**Final information**

![win09](./Soubory/win09.png)

![win10](./Soubory/win10.png)

### Post-installation - additional configuration of MS Windows

-   Enabling exception on Windows firewall for the **UltraGrid**. (It can be solved during the first run of the CoUnSiL client with the administrator privileges).
-   Additional installation of drivers for frame grabber on teacher's computer (necessary e.g., for Epiphan VGA2USB). This step might be optional, based on used frame grabber method.
-   Setting up **Portable Device Enumerator Service** -- see [guide](http://computerstepbystep.com/portable_device_enumerator_service.html), necessary for correct recognition of USB devices (webcameras, frame grabbers etc.)

Installation on macOS
---------------------

1.  The installation package is available [here](http://www.sitola.cz/counsil/CoUnSiL-1.5.dmg).
2.  Run **CoUnSiL.dmg** file while downloaded.
3.  Move the CoUnSiL icon to the Applications folder.
4.  The CoUnSiL client application will be copied to the Application folder. When finished, the CoUnSiL client is ready to go.
5.  Proceed to the [First run](/First_run "wikilink")

### Installation using the installer

![macos00](./Soubory/macos00.png)

**Move the CoUnSiL icon to the Applications folder**

![macos01](./Soubory/macos01.png)

Installation on Linux OS
------------------------

1.  Download the ZIP archive, available [here](http://www.sitola.cz/counsil/CoUnSiL-1.5.zip).
2.  Unzip its content to the desired folder.
3.  Install the UltraGrid. Use the guide for your Linux distribution available at the [UltraGrid webpage](http://www.ultragrid.cz/installation-and-running/).
4.  Proceed to the [First run](/First_run "wikilink")
