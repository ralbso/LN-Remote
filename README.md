# LN-Remote

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

`LN-Remote` is a Python-based remote control software for Luigs and Neumann's micromanipulators. It allows the user to interface with the manipulator from a computer to build upon the functionality of the L&N Remote control units.

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Features
- Read the current position of the manipulator
- Gross movement of the manipulator
- Fine, slow traversal to specified depths
- Store pipette depths for each patched cell in a csv file
- Quick action buttons for common tasks, like retracting to the surface, moving away from the sample, etc.

## Requirements

It is written in Python and uses the *PySide6* framework for the GUI. It has been tested on Windows 10 and 11, but should work on Linux and Mac as well.

- Python 3.8 or higher
- PySide6
- PySerial
- qdarkstyle

## Installation

Installation is easy with `conda`:

1. Clone the repository to your local machine, and navigate to the directory.
2. Run `conda env create -n lnremote -f environment.yml` to create a new environment with all the required packages. 
3. Activate the environment with `conda activate lnremote`.
4. Run LN-Remote with `python run.py`.

## Configuration

The software is designed to be used with a Luigs and Neumann manipulator, a L&N control box. The remote control unit (like the SM10<sup>Touch</sup>) is not required after configuration, but highly recommended.

LN-Remote can operate using two communication modes: serial and TCP/IP. Depending on your setup, you might want to adjust this in the `config.ini` file, along with the device's `IP` and `PORT` (for TCP/IP) and `SERIAL` number (for serial). Note that serial mode has not been thoroughly tested, and might not work as expected.

To enable communication between a PC and the manipulator, you must configure the network. In my case, I use an Ethernet switch that links the PC (through a 10G PCIe card), the Remote Control SM-10 Touch, and the SM10 Compact.

### To configure the maniuplator

1. Connect the SM10 Compact to your computer via USB (using a USB-B to USB-A or USB-B to USB-C cable).
2. Connect the SM10 Compact to your computer using an Ethernet cable at the SM10 Remote / LAN ethernet port in the back. If provided by L&N, use the ethernet adapter.
3. Start the proprietary LN-Config_V200.exe program included with your manipulator. If you can't find it, reach out to L&N directly. ![LN-Config](/doc/_static/LN-Config-pic1.png)
4. Open the "Interface selection" window from Options -> Interface selection, activate the Serial Port interface (select "COM") and select the corresponding COM Port from the dropdown.![LN-Config interface](/doc/_static/LN-Config-pic2.png)
5. Open the "SM11 Server Parameter" window from Options -> "SM11 Server Parameter" ![LN-Config parameter](doc/_static/LN-Config-pic3.png)
From here, you can change any field and click "Write Parameter" to overwrite the controller's configuration. For easier setup, I recommend you leave the settings as they are, but ensure DHCP is disabled.
6. Once your edits are done, click "Write Parameter" to overwrite the controller's network settings. Then, switch the controller off and on again. To check if your changes took effect, you can press "Read Parameter", and your new settings should be read from the controller. Close the window by pressing "OK".
7. If everything was configured correctly, you should now *theoretically* be able to establish a network connection with the controller. Open the "Interface selection" window from Options -> Interface selection and select the Network connection. It won't quite work well yet, though...

### To configure the PC (using an ethernet switch)

1. Open Control Panel and navigate through to Network and Internet -> Network and Sharing Center. From here, you must select the correct ethernet port. In my case, there are three ports:
    ![Control-Panel Ethernet Ports](doc/_static/CtrlPanel-pic1.png)
It might take some fiddling to figure out which one is what. In this case, Ethernet 2 is connected the ethernet switch that ultimately reaches the control box; Ethernet 3 connects to a GigE camera.
2. Clicking Ethernet 2 brings up the Status window.
    ![Control-Panel Ethernet Status](doc/_static/CtrlPanel-pic2.png)
3. Click on "Properties" to open the properties specific to that ethernet connection, and select "Internet Protocol Version 4 (TCP/IPv4)". Click on "Properties" below the list to open the IPv4 properties window.
    ![Control-Panel Ethernet Properties](doc/_static/CtrlPanel-pic3.png)
4. The current ethernet configuration will show up, and will need to be edited to enable multiplexing. Click on "Advanced..." to open the advanced settings window.
    ![Control-Panel Advanced Settings](doc/_static/CtrlPanel-pic5.png)

    The first value is the IP address of the network switch, and this is likely the only IP address you will have. DO NOT CHANGE THIS. From here, click "Add..." and enter the IP address Network ID (the first 3 fields) from your SM10 remote followed by a number between 0-255. So, if your SM10 was configured with an IP Address of `192.168.178.30`, then you'd enter the IP Address `192.168.178.10`. The subnet mask can just be `255.255.255.0`.
5. Click "OK" and your ethernet port is now configured!
6. Close all the networking windows and return to LN-Config_V200.exe.
7. Click on Network -> Connect, and then Network -> Test. This will open a dialog window that automatically transfer a very long piece of data to your control box and displays the transmission time for this data.
    ![LN-Config Network dialog](doc/_static/LN-Config-pic4.png)

In case it's useful, here's the current configuration parameters of my Remote (Settings -> Network):

| Parameter | Value |
| :--- | :---: |
| Device Name | LN-SM10rm |
| DHCP | OFF |
| IP-Address | 192.168.178.33 |
| Net Mask | 255.255.255.0 |
| Default Gateway | 192.168.172.20 |
| Primary DNS Server | 194.25.2.129 |
| Secondary DNS Server | 194.25.2.130 |
| Target IP-Address | 192.168.178.30 |
| Target UDP-Port | 1002 |

### Configuring LN-Remote

Now that we've got the ethernet connection going, we can finally configure our GUI. To do this, create a copy of `config.ini.template` and name it `config.ini`. Make sure your config file is set to `CONNECTION = ethernet`. To ensure you have the correct IP and Port values, you can go back to LN-Config_V200.exe and look for IP-Address and Port within the SM11 Ethernet Port TCP/IP panel of the SM11 Server Parameter window. This will likely correspond to the Target IP-Address in your SM10 network configuration (see table above), and Port 1001. Once these three have been set, running the GUI as described below should work.

## Usage

To start the software, run the `run.py` script. The GUI should open up, and automatically connect to the manipulator.

- The current positions of the manipulator axes are displayed in the top left corner, in the 'Position' panel. 
- To grossly move the axes, you must first check the 'Enable' button in the 'Navigation' panel. The dropdown menus to the right allow you to set the speed mode and velocity of the axes. Below, the arrow buttons allow you to move the axes in the positive and negative direction, corresponding to the directional buttons in the SM10<sup>Touch</sup> remote control unit.
- To save the current position of the X axis as a patched cell, click the 'Add' button in the 'Cells' panel followed by the 'Store' button. If the 'Cell' checkbox is clicked, the program will automatically add the pipette/cell number to the 'Pipette' column, along with the current depth of the X axis. The 'Pipette' and 'Depth' columns can be edited manually by double-clicking on the fields. If a row was added by mistake, clicking the 'Del' button will remove the last row. Finally, the '+' button increases the pipette number by 1, and the text within the box is editable.
- Some quick actions are laid out in the 'Controls' panel.
  - 'Approach' allows you to specify an absolute depth to move to pipette to, and the 'Retract' button will move the pipette to the surface.
  - 'Move Away' will move the pipette away from the sample. If the pipette is still in the sample, a dialog box will warn you. Clicking 'Proceed anyway', the pipette will first move to the surface, and then move away from the sample.
  - After exchanging the pipette, 'Return' moves it to Y = 0 and Z = 0, without changing the X axis position. This way, we prevent the pipette from crashing onto the sample if there is a misalignment between the sample and the manipulator.

![LN-Remote GUI](/doc/_static/LN-Remote.jpg)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
