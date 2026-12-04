

# --- quick-start-guide.mdx ---

import automateproComponentsImg from './images/quick-start-guide/automatepro-components-1.png';
import automateproDevBoardImg from './images/quick-start-guide/automatepro_dev_board.png';
import automateproCLeavySealImg from './images/quick-start-guide/automatepro_TE_Leavyseal.png';
import connectBreakoutBoard from './mp4/connect-breakout-board.mp4';
import connectFakra from './mp4/connect-fakra.mp4';
import connectEthernet from './mp4/connect-ethernet-cable.mp4';
import connectPowerSupply from './mp4/connect-power-supply.mp4';
import foxgloveInstallation from './mp4/foxglove-installation.mp4';

# Quick Start Guide

Welcome to **AutomatePro**. This guide provides clear, step-by-step instructions to help you set up and begin using your AutomatePro system quickly.

AutomatePro offers two connection options. The production version uses TE Leavyseal connectors for full IP67 protection. The development-board option is intended for prototyping and rapid development, using terminal blocks for easier connectivity.

Both options are interchangeable; however, this Quick Start Guide uses the development-board version for easier prototyping and wiring.

<div style={{ columnCount: 2, columnGap: '150px' }}>
<div>
    <p><strong>AutomatePro with Development Board</strong></p>
    <img
      src={automateproDevBoardImg}
      alt="AutomatePro with development board"
      style={{ width: '100%' }}
    />
  </div>
  <div>
    <p><strong>AutomatePro with TE Leavyseal</strong></p>
    <img
      src={automateproCLeavySealImg}
      alt="AutomatePro with TE Leavyseal"
      style={{ width: '100%' }}
    />
  </div>
</div>

## What's in the Box

The exact contents depend on the configuration ordered. For this guide, assume the following components are included:

- **AutomatePro main unit**
- **Power supply**
- **Ethernet cable**
- **Optional accessories** (varies by configuration)

These are as follows:

<img src={automateproComponentsImg} alt="AutomatePro components" style={{width: '100%'}}/>

## Connecting AutomatePro

### Hardware Connection

Use the provided power supply and Ethernet cable to connect your AutomatePro device, as shown in the illustrations below.

1. **Connect the breakout board, if applicable.**

   If your configuration includes a breakout board, securely attach it to the AutomatePro unit. Ensure all pins are properly aligned before applying pressure to avoid damage.

   <div style={{ display: 'flex', justifyContent: 'center', padding: '20px', margin: '0px 0px 30px 0px' }}>
       <video src={connectBreakoutBoard} controls preload="metadata" playsInline aria-label="Connect breakout board" style={{width: '70%'}}/>
   </div>

2. **Connect FAKRA antennas and cameras.**

   Attach GNSS, Wi-Fi, 5G, and camera FAKRA connectors to their designated ports. The connectors are color-coded for easy identification. Make sure each connector is fully inserted and securely locked to ensure a stable and reliable connection.

   <div style={{ display: 'flex', justifyContent: 'center', padding: '20px', margin: '0px 0px 30px 0px' }}>
       <video src={connectFakra} controls preload="metadata" playsInline aria-label="Connect FAKRA cables" style={{width: '70%'}}/>
   </div>

3. **Connect Ethernet.**

   Use the supplied Ethernet cable to establish a wired network connection. Insert one end into AutomatePro and connect the other end to your router, switch, or development network.

   <div style={{ display: 'flex', justifyContent: 'center', padding: '20px', margin: '0px 0px 30px 0px' }}>
       <video src={connectEthernet} controls preload="metadata" playsInline aria-label="Connect Ethernet cable" style={{width: '70%'}}/>
   </div>

4. **Connect power.**

   Plug the provided power supply into AutomatePro. Ensure the connector polarity aligns with the labeled indicators to prevent improper connection.

   <div style={{ display: 'flex', justifyContent: 'center', padding: '20px', margin: '0px 0px 30px 0px' }}>
       <video src={connectPowerSupply} controls preload="metadata" playsInline aria-label="Connect power supply" style={{width: '70%'}}/>
   </div>

5. **Power on AutomatePro.**

   Once all connections are in place, turn on the power supply to start AutomatePro. The device begins its boot sequence and the status LEDs start blinking. Refer to the [Status LED functions](/automatepro/system-overview#led-functions) for more information on interpreting LED behavior.

### Accessing AutomatePro

Once powered on and connected to the network, AutomatePro receives an IP address from your network's DHCP server. You can identify this IP address by checking the DHCP client list on your router, or by using a network scanning tool such as `nmap` or `arp-scan` to detect connected devices on your network.

After locating the IP address, you can access AutomatePro through either **SSH** for command-line access or **Remote Desktop** for graphical access.

#### SSH (Command-Line Access)

Use SSH for command-line access:

```bash
ssh admin@<ip-address>
```

:::info
Default credentials:

```text
username: admin
password: password
```
:::

:::warning[Important]
Change the default password after the first login.
:::

#### Remote Desktop (Graphical Access)

For graphical access, follow the [Remote Desktop Guide](/automatepro/manual/misc/desktop#remote-desktop).

To configure Wi-Fi, refer to the [Wi-Fi Setup Guide](/automatepro/manual/connectivity/wifi#using-nmcli).

## Verify the System

Run these checks from an SSH session on AutomatePro.

1. Confirm the main services are running:

   ```bash
   systemctl status automatepro-core-driver automatepro-io-agent automatepro-foxglove-bridge
   ```

   Healthy services show `active (running)`. If a service is stopped, inspect logs with:

   ```bash
   sudo journalctl -u automatepro-core-driver -n 100 --no-pager
   ```

2. Confirm ROS 2 can see the driver nodes:

   ```bash
   . /opt/automatepro/scripts/ros-env.sh && automatepro_source_ros
   ros2 node list
   ```

   Depending on the installed hardware options, you should see nodes such as:

   ```text
   /automatepro_gnss_position_node
   /automatepro_gnss_heading_node
   /automatepro_imu_driver
   /automatepro_cam1_node
   /automatepro_cam2_node
   /automatepro_cam3_node
   /automatepro_cam4_node
   ```

   `/automatepro_cam3_node` and `/automatepro_cam4_node` run only on a four-camera board.

3. Confirm common sensor topics are present:

   ```bash
   ros2 topic list | grep -E '/sensor/imu|/sensor/gnss|/camera/.*/camera_info|/io/'
   ```

   Optional hardware only appears when that hardware and its driver are enabled.

:::tip
For service management, configuration paths, package installation, and log commands, see [Software Management](/automatepro/manual/misc/software-services).
:::

## Configurator Installation {#foxglove-interface}

You can monitor and configure AutomatePro from [Foxglove Studio](https://foxglove.dev/), a visualization and observability tool for robotics applications, with the AutomatePro Configurator panel. Foxglove Studio connects to the Foxglove Bridge that `automatepro-foxglove-bridge.service` runs on AutomatePro. Some of the panel's features also need the configurator server, a package you install on AutomatePro.

<div style={{ display: 'flex', justifyContent: 'center', padding: '20px', margin: '0px 0px 30px 0px' }}>
    <video src={foxgloveInstallation} controls preload="metadata" playsInline aria-label="Install the AutomatePro Configurator" style={{width: '70%'}}/>
</div>

1. **Install Foxglove Studio.**

   Download and install Foxglove Studio for your operating system from the [Foxglove download page](https://foxglove.dev/download).

2. **Install the AutomatePro Configurator extension.**

   Download the AutomatePro Configurator extension, the file that ends in `.foxe`, from the latest release of the [automatepro_foxglove](https://github.com/Lemvos/automatepro_foxglove/releases/latest) repository. Drag the file onto an open Foxglove Studio window, or double-click it. You can also open the account menu at the top right, click Extensions, then Install local extension, and select the file.

3. **Install the configurator server on AutomatePro.**

   Run these commands from an SSH session on AutomatePro. They need the AutomatePro package repository, which [Install or Update AutomatePro](./manual/misc/software-services.mdx#install-or-update-automatepro) adds:

   ```bash
   sudo apt update
   sudo apt install ros-humble-automatepro-configurator-server
   ```

   The package installs, enables, and starts the `automatepro-configurator-server` and `automatepro-system-monitor` services. It recommends `automatepro-mediamtx`, the camera gateway that the Camera tab uses, which apt installs with it. Check that both services run:

   ```bash
   systemctl status automatepro-configurator-server automatepro-system-monitor
   ```

   Healthy services show `active (running)`.

4. **Connect Foxglove Studio to AutomatePro.**

   In Foxglove Studio, click Open connection, select Foxglove WebSocket, and enter the IP address of AutomatePro with the Foxglove Bridge port, 8765:

   ```text
   ws://<ip-address>:8765
   ```

   Replace `<ip-address>` with the address you found in [Accessing AutomatePro](#accessing-automatepro).

5. **Open the AutomatePro Configurator.**

   Open the Add panel menu and click AutomatePro Configurator. The panel opens on the Home tab. The light at the top of its left column shows the configurator server: `Server reachable` while the server is active, `Server paused` with a Resume button while it is paused, `No configurator server` while no server answers, and `Server unavailable` once a server that answered stops answering. The panel resumes a paused server while the panel is shown.

:::tip
For the tabs of the AutomatePro Configurator and for letting it save changes on AutomatePro, see [Configurator](manual/configurator/index.mdx).
:::


# --- release-notes.mdx ---

---
description: Which documentation, software, and hardware versions belong together, and what changed in each release.
---

# Release Notes

Each row is a documentation release. The software and hardware columns show the versions that release describes.
"No change" means that column did not move from the previous row.

<table style={{ width: '100%', display: 'table' }}>
  <thead>
    <tr>
      <th>Documentation</th>
      <th>Software</th>
      <th>Hardware</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.1.0</strong>
        <ul>
          <li>Software Changelog page added under Release Notes</li>
          <li>Quick Start Guide, System Overview, Software Management, 5G, Wi-Fi & Bluetooth, CAN Bus, RTK Correction, RTK Positioning, RTK Heading, Configuration GUI, GMSL2 Camera, IMU, and IO Controller pages aligned with the software 3.0.2 layout</li>
          <li>5G configuration and troubleshooting moved to NetworkManager and ModemManager</li>
          <li>Foxglove section of the Quick Start Guide moved to the AutomatePro Configurator</li>
          <li>Manual section for the AutomatePro Configurator added, with a page for each of its tabs and how to enable its configuration writes</li>
          <li>Telit Cinterion FN990A40 named as the optional 5G module in place of the FN990A28</li>
          <li>Configuration paths updated to /etc/opt/automatepro</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>3.0.2</strong>
        <ul>
          <li>Configuration and parameter files moved to /etc/opt/automatepro and kept on upgrade</li>
          <li>NTRIP and SPARTN logins stored in files in /etc/opt/automatepro/secrets</li>
          <li>One RTK correction parameter file and one switch for the NTRIP and SPARTN clients</li>
          <li>Support for four GMSL2 cameras with frame sync, set up by the GMSL2 kernel drivers</li>
          <li>Cellular connectivity moved to NetworkManager and ModemManager</li>
          <li>automatepro-upgrade and automatepro-info commands added</li>
          <li>Heading receiver recovery and IMU calibration checks</li>
          <li>See the <a href="/automatepro/release-notes/software-changelog">Software Changelog</a> for the breaking changes and what each breaks</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>v1.2</strong>
        <ul>
          <li>No change</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.0.4</strong>
        <ul>
          <li>Reference Designs section added, with Small USV and UGV reference designs</li>
          <li>Telit Cinterion FN990A28 added as an optional 5G module</li>
          <li>M12 X-coded Ethernet cable accessory page added</li>
          <li>Dev Breakout Board I/O and CAN counts corrected</li>
          <li>RTK Correction, RTK Positioning, RTK Heading, IMU, Software Management, and CAN Bus pages aligned with software 2.1.0</li>
          <li>GMSL2 camera type change, E-STOP commands, and RTK2go login corrected</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>2.1.0</strong>
        <ul>
          <li>NTRIP client with a timed position refresh and a growing retry delay</li>
          <li>NTRIP client accepts anonymous casters and stops retrying after a refused login or an unknown mountpoint</li>
          <li>GNSS receiver command watchdog</li>
          <li>IMU accelerometer dynamic calibration on by default</li>
          <li>IMU covariances for every orientation mode and for the magnetic field</li>
          <li>can0 bitrate, bus-off restart delay, and transmit queue length configurable in /opt/automatepro/.env</li>
          <li>ROS log directory kept under a size limit</li>
          <li>GNSS and IMU nodes respawn, with a configurable respawn delay per driver group</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>v1.2</strong>
        <ul>
          <li>No change</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.0.3</strong>
        <ul>
          <li>Hardware installation split into mounting and cooling, breakout board, and camera mounting pages</li>
          <li>DIN rail installation rewritten and heat sinking guidance added</li>
          <li>Main connector crimp kit and camera mount accessory pages added</li>
          <li>E-STOP signal-path diagram and GPIO line names added</li>
          <li>Release notes reworked into a documentation, software, and hardware compatibility matrix</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>2.0.0</strong>
        <ul>
          <li>No change</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>v1.2</strong>
        <ul>
          <li>DIN rail mount updated</li>
          <li>Minor camera mounting changes</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.0.2</strong>
        <ul>
          <li>Manual corrected against the software as shipped</li>
          <li>Software Management page added</li>
          <li>IMU, GMSL2 camera, and GNSS pages rewritten, including automatic recovery</li>
          <li>Examples aligned with automatepro_tutorials v1.1.0</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>2.0.0</strong>
        <ul>
          <li>Moved to JetPack 6.2.2, adding support for Jetson Super Mode</li>
          <li>IMU calibration save and reinitialize services, plus magnetometer and accuracy reporting</li>
          <li>GMSL2 camera hardware H.264 encoding</li>
          <li>GNSS receiver recovery through the shared reset line</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>v1.1</strong>
        <ul>
          <li>Minor circuit board changes</li>
          <li>Heat sink updated with a fan to support Jetson Super Mode</li>
          <li>Minor enclosure changes</li>
          <li>CAN and RS485 termination resistors added</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.0.1</strong>
        <ul>
          <li>Configuration paths moved to /opt/automatepro</li>
          <li>GNSS Configuration GUI page added</li>
          <li>Examples linked to automatepro_tutorials</li>
          <li>Release Notes page added</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.2.0</strong>
        <ul>
          <li>Installer for initial setup and updates</li>
          <li>IO controller analog and digital input configuration</li>
          <li>Stability and bug fixes</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>v1.0</strong>
        <ul>
          <li>No change</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.0.0</strong>
        <ul>
          <li>First release</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>1.0.0</strong>
        <ul>
          <li>First release</li>
          <li>Core features implemented</li>
        </ul>
      </td>
      <td style={{ verticalAlign: 'top' }}>
        <strong>v1.0</strong>
        <ul>
          <li>Initial production hardware</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>


# --- system-overview.mdx ---

---
toc_max_heading_level: 5
---

# System Overview

import AutomateProImg from './images/system-overview/AutomatePro_Breakout.png'

AutomatePro is a rugged, all-in-one ROS 2 platform designed for outdoor robotics and automation. It combines critical subsystems such as high-performance computing (with AI/ML acceleration), extensive I/O, an integrated 9-axis IMU and RTK GNSS, and robust IP67-rated housing. With support for 4G/5G, Wi-Fi, Bluetooth, and a wide voltage input range, it provides a reliable and flexible foundation for advanced robotic applications. Pre-configured software tools ensure fast and seamless deployment.

The system’s integrated I/O significantly reduces the need for external components. Features include H-bridges or solid-state switches, digital and analog inputs/outputs, and support for warning systems (lights and sound). For navigation, it supports precise RTK GNSS (3–6 cm accuracy), dead reckoning via wheel inputs, differential heading, and satellite-based RTK correction—ideal for environments where magnetometers are unreliable.

AutomatePro supports a wide range of communication protocols including CAN, Ethernet, RS485, GMSL2, and USB 3.0. This makes it easy to connect with cameras, LIDARs, radars, motor controllers, and remote monitoring systems. Internally, it includes two regulated power outputs (12V and 5V) with voltage and current monitoring to support additional peripherals like sensors or actuators.

Available with three levels of compute based on the NVIDIA [Jetson Orin Series](https://developer.nvidia.com/embedded/jetson-modules) (from Orin Nano 8GB to Orin NX 16GB), AutomatePro comes pre-loaded with JetPack 6.2.2 and ROS 2 drivers for all onboard hardware. These drivers are pre-installed and tested, offered by default in Docker containers for modular updates and maintenance. For advanced users, native host execution is also supported.

An overview of the AutomatePro:

<img src={AutomateProImg} alt="AutomatePro with breakout board" style={{width: '100%'}}/>

### Features

Depending on the configuration, AutomatePro can be equipped with the following features:



<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong>Software:</strong><br />
    - Base ROS 2 drivers for all sensors and IO<br />
    - Linux Ubuntu 22.04<br />
    - JetPack 6.2.2<br /><br />

    <strong>Sensors:</strong><br />
    - 9-axis IMU (3-axis compass, 3-axis gyro, 3-axis accelerometer)<br />
    - GNSS RTK positioning (Wheel tick and direction input optional)<br />
    - GNSS Heading<br />
    - 2x or 4x GMSL2 Camera Inputs with PoC (Power Over Coax)<br /><br />

    <strong>Integrated IO:</strong><br />
    - 10x Digital Inputs<br />
    - 12x Digital Outputs (~500mA)<br />
    - 12x Digital Drive software configurable as half or full-bridge (7A)<br />
    - 14x Analog Inputs (0-10V or 4-20mA (on request))<br />
    - E-STOP Input<br />
    - Warning Light and Buzzer Drivers<br /><br />

    <strong>Connectivity:</strong><br />
    - 5G/4G Connectivity<br />
    - Wi-Fi<br />
    - Bluetooth<br />
    - RS485<br />
    - CAN FD Bus<br />
    - 1GbE Ethernet<br />
    - USB 3.1 with Alt Mode for DisplayPort connection<br /><br />

    <strong>Power System:</strong><br />
    - 15.5V to 58V Supply Voltage Range<br />
    - Extensive power supply monitoring with current and voltage sensing on most onboard power supplies and all external facing supplies<br />
    - 12V 8A Onboard power supply for external systems<br />
    - 5V 3A onboard power supply for external systems<br /><br />

    <strong>Environmental:</strong><br />
    - IP67 water ingress protection<br />
    - Robust keyed connectors to prevent systems from being incorrectly connected<br /><br />

    <strong>Market Ready:</strong><br />
    - Rapid development with dev tool kit
    - Range of supported external sensors and components
  </p>
</div>



## Hardware Architecture

A high-level layout of AutomatePro shows the interconnections between the different systems. Most IO is controlled by the MCU, while high-bandwidth systems such as GMSL, USB3, Wi-Fi, and GbE are fed directly to the Jetson SOM. A communication bridge between the MCU and SOM transfers data and is initiated on startup.

import AutomatePro_Hardware_Diagram_Connection_Overview from './images/system-overview/AutomatePro_Hardware_Diagrams_Connection_Overview.png'

<img src={AutomatePro_Hardware_Diagram_Connection_Overview} alt="AutomatePro hardware connection overview" style={{width: '90%'}}/>
<br/>
<br/>

A simplified layout of AutomatePro's internal power supplies is shown below. This includes only the power supplies that are relevant to external systems and excludes regulators for onboard systems. The diagram also shows onboard current and voltage measurements for the different rails, along with onboard fuses.

import AutomatePro_Hardware_Diagram_PSU from './images/system-overview/AutomatePro_Hardware_Diagram_PSU.png'

<img src={AutomatePro_Hardware_Diagram_PSU} alt="AutomatePro power supply diagram" style={{width: '100%'}}/>
<br/>
<br/>




### Connector Pin Map & Functions
The two primary connectors used on AutomatePro are from the TE Leavyseal connector series. The pin allocation is shown below:

import connector_def from './images/system-overview/Connector_Definition.png'

<img src={connector_def} style={{width: '60%'}}/>

#### Connector A
import ReactTable from './components/sortable_table';

<ReactTable
  columns={[
    {
      Header: 'PIN NO.',
      accessor: 'pinNo',
    },
    {
      Header: 'PIN NAME',
      accessor: 'pinName',
    },
    {
      Header: 'I/O TYPE',
      accessor: 'ioType',
    },
    {
      Header: 'DESCRIPTION',
      accessor: 'description',
    },
  ]}
  data={[
  { pinNo: 'A1', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
  { pinNo: 'A2', pinName: '+12V', ioType: 'Power Out', description: '12V out with 0.75A self-resetting fuse' },
  { pinNo: 'A3', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A4', pinName: 'AIN_01', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A5', pinName: 'E-STOP', ioType: 'Input', description: 'E-Stop button sensor for detecting when E-Stop has been pressed.' },
  { pinNo: 'A6', pinName: '+12V', ioType: 'Power Out', description: '12V out with 0.75A self-resetting fuse' },
  { pinNo: 'A7', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A8', pinName: 'AIN_02', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A9', pinName: 'GND', ioType: 'Ground', description: '' },
  { pinNo: 'A10', pinName: '+12V', ioType: 'Power Out', description: '12V out with 0.75A self-resetting fuse' },
  { pinNo: 'A11', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A12', pinName: 'AIN_03', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A13', pinName: 'RS485_P', ioType: 'Input/Output', description: 'RS485 serial communications' },
  { pinNo: 'A14', pinName: '+12V', ioType: 'Power Out', description: '12V out with 0.75A self-resetting fuse' },
  { pinNo: 'A15', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A16', pinName: 'AIN_04', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A17', pinName: 'RS485_N', ioType: 'Input/Output', description: 'RS485 serial communications' },
  { pinNo: 'A18', pinName: '+12V', ioType: 'Power Out', description: '12V out with 0.75A self-resetting fuse' },
  { pinNo: 'A19', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A20', pinName: 'AIN_05', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A21', pinName: 'GND', ioType: 'Ground', description: '' },
  { pinNo: 'A22', pinName: '+12V', ioType: 'Power Out', description: '12V out with 0.75A self-resetting fuse' },
  { pinNo: 'A23', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A24', pinName: 'AIN_06', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A25', pinName: 'CAN1_L', ioType: 'Input/Output', description: 'CAN channel 1 communications' },
  { pinNo: 'A26', pinName: '+12V', ioType: 'Power Out', description: '12V out with 0.75A self-resetting fuse' },
  { pinNo: 'A27', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A28', pinName: 'AIN_07', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A29', pinName: 'CAN1_H', ioType: 'Input/Output', description: 'CAN channel 1 communications' },
  { pinNo: 'A30', pinName: '+5V', ioType: 'Power Out', description: '5V out with 0.75A self-resetting fuse' },
  { pinNo: 'A31', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A32', pinName: 'AIN_08', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A33', pinName: 'GND', ioType: 'Ground', description: '' },
  { pinNo: 'A34', pinName: '+5V', ioType: 'Power Out', description: '5V out with 0.75A self-resetting fuse' },
  { pinNo: 'A35', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A36', pinName: 'AIN_09', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A37', pinName: 'CAN2_L', ioType: 'Input/Output', description: 'CAN channel 2 communications' },
  { pinNo: 'A38', pinName: '+5V', ioType: 'Power Out', description: '5V out with 0.75A self-resetting fuse' },
  { pinNo: 'A39', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A40', pinName: 'AIN_10', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A41', pinName: 'CAN2_H', ioType: 'Input/Output', description: 'CAN channel 2 communications' },
  { pinNo: 'A42', pinName: '+5V', ioType: 'Power Out', description: '5V out with 0.75A self-resetting fuse' },
  { pinNo: 'A43', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A44', pinName: 'AIN_11', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A45', pinName: 'GND', ioType: 'Ground', description: '' },
  { pinNo: 'A46', pinName: '+5V', ioType: 'Power Out', description: '5V out with 0.75A self-resetting fuse' },
  { pinNo: 'A47', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A48', pinName: 'AIN_12', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A49', pinName: 'NC', ioType: 'N/A', description: 'Do not connect' },
  { pinNo: 'A50', pinName: '+5V', ioType: 'Power Out', description: '5V out with 0.75A self-resetting fuse' },
  { pinNo: 'A51', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A52', pinName: 'AIN_13', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A53', pinName: 'NC', ioType: 'N/A', description: 'Do not connect' },
  { pinNo: 'A54', pinName: '+5V', ioType: 'Power Out', description: '5V out with 0.75A self-resetting fuse' },
  { pinNo: 'A55', pinName: 'GND', ioType: 'Ground', description: 'Sensor Ground' },
  { pinNo: 'A56', pinName: 'AIN_14', ioType: 'Input', description: '0-10V analog input (or 4-20mA on request)' },
  { pinNo: 'A57', pinName: 'ACTU_PWR', ioType: 'Power Input', description: 'Power Supply for all Digital Drives' },
  { pinNo: 'A58', pinName: 'NC', ioType: 'N/A', description: 'Do not connect' },
  { pinNo: 'A59', pinName: 'NC', ioType: 'N/A', description: 'Do not connect' },
  { pinNo: 'A60', pinName: 'ACTU_PWR', ioType: 'Power Input', description: 'Power Supply for all Digital Drives' },
  { pinNo: 'A61', pinName: '+12V_IO_OUT', ioType: 'Power Out', description: '+12V out with 8A self-resetting fuse - Used for any high current applications' },
  { pinNo: 'A62', pinName: 'NC', ioType: 'N/A', description: 'Do not connect' },
  ]}
/>
import AutomateProConnectorA from './images/system-overview/AutomatePro_Connector_A.png'

##### Connector A - Pin map looking top down
<img src={AutomateProConnectorA} alt="AutomatePro connector A pin map" style={{width: '50%'}}/>



#### Connector B

  <ReactTable
  columns = {[
    {
      Header: 'PIN NO.',
      accessor: 'pinNo',
    },
    {
      Header: 'PIN NAME',
      accessor: 'pinName',
    },
    {
      Header: 'I/O TYPE',
      accessor: 'ioType',
    },
    {
      Header: 'DESCRIPTION',
      accessor: 'description',
    },
  ]}

  data = {[
    { pinNo: 'B1', pinName: 'DI_01', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B2', pinName: 'DO_H_01', ioType: 'Output', description: 'Highside Digital Output @12V' },
    { pinNo: 'B3', pinName: 'DD_H_01', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B4', pinName: 'DD_L_01', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B5', pinName: 'DI_02', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B6', pinName: 'DO_H_02', ioType: 'Output', description: 'Highside Digital Output @12V' },
    { pinNo: 'B7', pinName: 'DD_H_02', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B8', pinName: 'DD_L_02', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B9', pinName: 'DI_03', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B10', pinName: 'DO_H_03', ioType: 'Output', description: 'Highside Digital Output @12V' },
    { pinNo: 'B11', pinName: 'DD_H_03', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B12', pinName: 'DD_L_03', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B13', pinName: 'DI_04', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B14', pinName: 'DO_H_04', ioType: 'Output', description: 'Highside Digital Output @12V' },
    { pinNo: 'B15', pinName: 'DD_H_04', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B16', pinName: 'DD_L_04', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B17', pinName: 'DI_05', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B18', pinName: 'DO_H_05', ioType: 'Output', description: 'Highside Digital Output @12V' },
    { pinNo: 'B19', pinName: 'DD_H_05', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B20', pinName: 'DD_L_05', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B21', pinName: 'DI_06', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B22', pinName: 'DO_H_06', ioType: 'Output', description: 'Highside Digital Output @12V' },
    { pinNo: 'B23', pinName: 'DD_H_06', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B24', pinName: 'DD_L_06', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B25', pinName: 'DI_07', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B26', pinName: 'DO_L_01', ioType: 'Sink', description: 'Low side Sink' },
    { pinNo: 'B27', pinName: 'DD_H_07', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B28', pinName: 'DD_L_07', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B29', pinName: 'DI_08', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B30', pinName: 'DO_L_02', ioType: 'Sink', description: 'Low side Sink' },
    { pinNo: 'B31', pinName: 'DD_H_08', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B32', pinName: 'DD_L_08', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B33', pinName: 'DI_09', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B34', pinName: 'DO_L_03', ioType: 'Sink', description: 'Low side Sink' },
    { pinNo: 'B35', pinName: 'DD_H_09', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B36', pinName: 'DD_L_09', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B37', pinName: 'DI_10', ioType: 'Input', description: 'Digital Inputs' },
    { pinNo: 'B38', pinName: 'DO_L_04', ioType: 'Sink', description: 'Low side Sink' },
    { pinNo: 'B39', pinName: 'DD_H_10', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B40', pinName: 'DD_L_10', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B41', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
    { pinNo: 'B42', pinName: 'DO_L_05', ioType: 'Sink', description: 'Low side Sink' },
    { pinNo: 'B43', pinName: 'DD_H_11', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B44', pinName: 'DD_L_11', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B45', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
    { pinNo: 'B46', pinName: 'DO_L_06', ioType: 'Sink', description: 'Low side Sink' },
    { pinNo: 'B47', pinName: 'DD_H_12', ioType: 'Output', description: 'High Current Drive Output' },
    { pinNo: 'B48', pinName: 'DD_L_12', ioType: 'Sink', description: 'High Current Sink' },
    { pinNo: 'B49', pinName: 'WARNING_LIGHT_1', ioType: 'Sink', description: 'High Current Sink for connecting external light' },
    { pinNo: 'B50', pinName: 'WARNING_LIGHT_2', ioType: 'Sink', description: 'High Current Sink for connecting external light' },
    { pinNo: 'B51', pinName: 'WHEEL_TICK', ioType: 'Input', description: 'Non standard. Contact Lemvos for more information' },
    { pinNo: 'B52', pinName: 'WHEEL_DIRECTION', ioType: 'Input', description: 'Non standard. Contact Lemvos for more information' },
    { pinNo: 'B53', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
    { pinNo: 'B54', pinName: 'WARNING_BUZZER', ioType: 'Sink', description: 'High Current Sink for connecting external warning buzzer/alarm' },
    { pinNo: 'B55', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
    { pinNo: 'B56', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
    { pinNo: 'B57', pinName: 'VBATT', ioType: 'Power Input', description: 'Provides Power to the AutomatePro' },
    { pinNo: 'B58', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
    { pinNo: 'B59', pinName: 'GND', ioType: 'Ground', description: 'AutomatePro ground' },
    { pinNo: 'B60', pinName: 'VBATT', ioType: 'Power Input', description: 'Provides Power to the AutomatePro' },
    { pinNo: 'B61', pinName: 'NC', ioType: 'N/A', description: 'Not Connected' },
    { pinNo: 'B62', pinName: 'GND', ioType: 'Ground', description: 'AutomatePro ground' },
  ]}
  />



import AutomateProConnectorB from './images/system-overview/AutomatePro_Connector_B.png'

##### Connector B - Pin map looking top down
<img src={AutomateProConnectorB} alt="AutomatePro connector B pin map" style={{width: '50%'}}/>

### Operating Conditions
The table provides both the absolute maximum and minimum limits, as well as the recommended operating conditions. It is strongly advised that nominal operations remain within the recommended operating values.
  <ReactTable
  columns = {[
    {
      Header: 'DESCRIPTION',
      accessor: 'description',
    },
    {
      Header: 'ABSOLUTE MAX/MINS',
      accessor: 'absoluteMaxMins',
    },
    {
      Header: 'RECOMMENDED OPERATING VALUES',
      accessor: 'recommendedOperatingValues',
    },
    {
      Header: 'UNITS',
      accessor: 'units',
    },
    {
      Header: 'TOLERANCE',
      accessor: 'tolerance',
    },
  ]}

  data = {[  {
    description: 'Main AutomatePro Power Input [VBATT]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Supply Voltage Range',
    absoluteMaxMins: '15.00-60',
    recommendedOperatingValues: '15.5-58',
    units: 'VDC',
    tolerance: '',
  },
  {
    description: 'Expected Power Consumption',
    absoluteMaxMins: '',
    recommendedOperatingValues: '10-200¹',
    units: 'W',
    tolerance: '',
  },
  {
    description: 'Actuator Power Input (Digital Drive) [ACTU_PWR]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Voltage Range',
    absoluteMaxMins: '6-60',
    recommendedOperatingValues: '7-42',
    units: 'VDC',
    tolerance: '',
  },
  {
    description: 'Max Current',
    absoluteMaxMins: '60',
    recommendedOperatingValues: '55',
    units: 'A',
    tolerance: '',
  },
  {
    description: 'IO 5V Supply Output [+5V]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Output Voltage',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '5',
    units: 'VDC',
    tolerance: '0.5',
  },
  {
    description: 'Current Cutoff',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '3',
    units: 'A',
    tolerance: '',
  },
  {
    description: 'IO 12V Supply Output [+12V]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Output Voltage',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '12',
    units: 'VDC',
    tolerance: '0.5',
  },
  {
    description: 'Current Cutoff',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '8',
    units: 'A',
    tolerance: '',
  },
  {
    description: 'Digital Output [DO_H_01-06]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Output Voltage',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '12.0',
    units: 'VDC',
    tolerance: '0.5',
  },
  {
    description: 'Max Current Source',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '600.0',
    units: 'mA',
    tolerance: '',
  },
  {
    description: 'PWM Frequency',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '0.5',
    units: 'kHz',
    tolerance: '',
  },
  {
    description: 'Duty Cycle',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '0-100',
    units: '%',
    tolerance: '',
  },
  {
    description: 'Software Response Rate',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '200.0',
    units: 'ms',
    tolerance: '',
  },
  {
    description: 'Digital Output [DO_L_01-06]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Sink Voltage',
    absoluteMaxMins: '0-60',
    recommendedOperatingValues: '0-42',
    units: 'VDC',
    tolerance: '',
  },
  {
    description: 'Max Current Sink',
    absoluteMaxMins: '1000',
    recommendedOperatingValues: '600.0',
    units: 'mA',
    tolerance: '',
  },
  {
    description: 'PWM Frequency (DO_L_01-04)',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '15.0',
    units: 'kHz',
    tolerance: '',
  },
  {
    description: 'Duty Cycle',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '0-100',
    units: '%',
    tolerance: '',
  },
  {
    description: 'Software Response Rate',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '200.0',
    units: 'ms',
    tolerance: '',
  },
  {
    description: 'Digital Drive [DD_x_xx]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Drive Voltage',
    absoluteMaxMins: '6-60',
    recommendedOperatingValues: '7-42',
    units: 'VDC',
    tolerance: '',
  },
  {
    description: 'Rated Current/Channel',
    absoluteMaxMins: '7',
    recommendedOperatingValues: '5.0',
    units: 'A',
    tolerance: '',
  },
  {
    description: 'PWM Frequency',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '15.0',
    units: 'kHz',
    tolerance: '',
  },
  {
    description: 'Duty Cycle',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '0-100',
    units: '%',
    tolerance: '',
  },
  {
    description: 'Software Response Rate',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '200.0',
    units: 'ms',
    tolerance: '',
  },
  {
    description: 'Warning System',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Drive Voltage',
    absoluteMaxMins: '0-40',
    recommendedOperatingValues: '0-24',
    units: 'VDC',
    tolerance: '',
  },
  {
    description: 'Rated Current/Channel',
    absoluteMaxMins: '5',
    recommendedOperatingValues: '3.0',
    units: 'A',
    tolerance: '',
  },
  {
    description: 'Software Response Rate',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '200.0',
    units: 'ms',
    tolerance: '',
  },
  {
    description: 'Analog Inputs [AIN_xx]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Input Voltage',
    absoluteMaxMins: '0-12',
    recommendedOperatingValues: '0-10',
    units: 'VDC',
    tolerance: '',
  },
  {
    description: 'Sample Rate',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '33.3',
    units: 'Hz',
    tolerance: '',
  },
  {
    description: 'Digital Input [DI_xx]',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Input Voltage Range',
    absoluteMaxMins: '5-30',
    recommendedOperatingValues: '5-24',
    units: 'VDC',
    tolerance: '1',
  },
  {
    description: 'Max Sample Rate',
    absoluteMaxMins: '-',
    recommendedOperatingValues: '33.3³',
    units: 'Hz',
    tolerance: '',
  },
  {
    description: 'Environmental',
    absoluteMaxMins: '',
    recommendedOperatingValues: '',
    units: '',
    tolerance: '',
  },
  {
    description: 'Operational Temperature Range',
    absoluteMaxMins: '',
    recommendedOperatingValues: '-20 to +45²',
    units: '°C',
    tolerance: '',
  },
  {
    description: 'Ingress Protection',
    absoluteMaxMins: '',
    recommendedOperatingValues: 'IP67',
    units: '-',
    tolerance: '',
  },
  {
    description: 'Mass',
    absoluteMaxMins: '',
    recommendedOperatingValues: '2.2',
    units: 'kg',
    tolerance: '',
  },

  ]}
  />
:::info[Info]
<sup>1</sup> Power consumption depends heavily on attached external systems. Without any external systems connected, the maximum consumption is < 30 W (NX 16GB).

<sup>2</sup> Extended-temperature devices exist; contact Lemvos for more information.

<sup>3</sup> The digital inputs are checked every 30 ms. `/io/din` is published only when an input changes, once at startup, and when requested with the `/io/din/request` service.
:::
### LED Functions

import LEDs from './images/system-overview/LEDs.png'

<div style={{ columnCount: 2, columnGap: '20px'}}>
  <p>
    <strong></strong><br />
| LED Designator | LED Color  | Function                                      |
|----------------|------------|-----------------------------------------------|
| L1             | GREEN      | Power good - checks all onboard power supplies   |
| L1             | BLUE       | Wi-Fi - WLAN                                   |
| L1             | RED        | nE-STOP - LED will be off when E-STOP is pressed (E-STOP input low) |
| L2             | BLUE       | Ethernet Link                                 |
| L2             | RED        | Ethernet ACT                                  |
| L3             | GREEN      | SSD Read/Write LED                            |
| L3             | BLUE       | WWAN - 5G RF function is on                   |
| L3             | RED        | Wi-Fi - Bluetooth                              |


    <strong></strong><br />
      <img src={LEDs} style={{width: '30%', paddingTop: '150px'}}/>

    </p>
</div>



### Dimensions

import AMP_GA from './images/system-overview/AMP-100-AMP-ASSY-REV-A.png'

<img src={AMP_GA} style={{width: '100%'}}/>

All dimensions are in millimeters (mm).



### Compute Modules
AutomatePro supports a range of NVIDIA Jetson Orin modules, each catering to different performance and resource requirements.

Supported NVIDIA Jetson Orin modules:
- Jetson Orin Nano 8GB
- Jetson Orin NX 8GB
- Jetson Orin NX 16GB

:::info[Info]
For more information on the performance of the different modules, refer to the [Jetson Orin Series page](https://developer.nvidia.com/embedded/jetson-modules).
:::

## Software Architecture

import SoftwareArchImg from './images/system-overview/software-arch.png'


<div className="image-container">
  <img src={SoftwareArchImg} alt="AutomatePro software architecture"/>
</div>

### OS
AutomatePro operates on Jetson Linux 36.5, which features Linux kernel 5.15 and an Ubuntu 22.04-based root filesystem.
This OS is optimized for the NVIDIA Jetson platform and includes all necessary drivers and libraries pre-installed, ensuring seamless integration and performance.

For more information, refer to the [NVIDIA Developer Guide](https://docs.nvidia.com/jetson/archives/r36.5/DeveloperGuide/index.html).

Jetson Linux 36.5 is part of the [NVIDIA JetPack SDK (ver. 6.2.2)](https://developer.nvidia.com/embedded/jetpack), which provides a comprehensive set of tools and libraries for developing end-to-end accelerated
AI and ML applications on the Jetson platform.

The kernel is configured with the PREEMPT_RT patch to ensure low-latency and high-priority task execution,
which is crucial for real-time robotics applications.
For more information on the PREEMPT_RT patch, refer to the [official documentation](https://wiki.linuxfoundation.org/realtime/start).

AutomatePro is pre-flashed with the compatible OS. If required, the OS can also be flashed manually. Refer to the
[flashing guide](./manual/diagnostics/flashing.mdx) for detailed instructions.

### ROS 2
AutomatePro is ROS 2 native and provides necessary abstractions to interact with the hardware.
Below is a high-level overview of the ROS 2 nodes.


import ROSImg2 from './images/system-overview/ros2-overview2.png'

<div className="image-container">
  <img src={ROSImg2} className="ros-img" alt="ROS 2 node overview"/>
</div>
### Docker
AutomatePro leverages Docker for containerized deployment, enhancing ease of deployment, scalability, and management.

#### Containers
By default, the core driver and IO Agent run in Docker containers, while hardware setup and bridge services run as host-level systemd services.
Advanced deployments can still run ROS 2 nodes directly on the host system if required.

All Docker Compose files are in the `/opt/automatepro` directory. They are further orchestrated using `systemd` services.
- `automatepro-core-driver.service` - Core driver nodes for handling GNSS, IMU, Cameras, etc.
- `automatepro-io-agent.service` - IO agent for handling digital and analog I/Os, warning systems, etc.
- `automatepro-foxglove-bridge.service` - Host-side Foxglove Bridge for remote monitoring.
- `automatepro-viz.service` - Host-side AutomatePro model and IMU transform publishers for visualization.

##### Core Driver
The `automatepro-core-driver` container runs the essential drivers that abstract the hardware to the ROS 2 nodes.

- [RTK Positioning](./manual/sensors/gnss/position.mdx)
- [RTK Heading](./manual/sensors/gnss/heading.mdx)
- [RTK Correction](./manual/sensors/gnss/correction.mdx)
- [IMU](./manual/sensors/imu.mdx)
- [GMSL2 Camera](./manual/sensors/gmsl2-camera.mdx)

##### IO Agent
The `automatepro-io-agent` container is responsible for the communication between ROS 2 and the micro-ROS node running on the MCU, which handles analog and digital I/Os, warning systems, etc.

For more details on IO capabilities, see:
- [Analog Input](./manual/io/analog-in.mdx)
- [Digital Input](./manual/io/digital-in.mdx)
- [Digital Output](./manual/io/digital-out.mdx)
- [Digital Drive Out](./manual/io/digital-drive-out.mdx)
- [Warning Systems](./manual/io/warning-systems.mdx)

For IO controller hardware and firmware diagnostic topics and fields, see [IO Controller](./manual/diagnostics/io-controller.mdx).

<details>
  <summary>Developer Notes: IO Controller firmware</summary>

The IO controller firmware runs on a dedicated MCU as a micro-ROS node named `io_controller`. The firmware uses ROS domain ID `255` on the MCU side and communicates with the compute system through the micro-ROS Agent container started by `automatepro-io-agent.service`.

The packaged IO Agent uses the serial transport path `/dev/serial/by-id/usb-LEMVOS_AMP_IO-Controller_0000000000001-if00`. The upstream micro-ROS Agent also supports other transports such as UDP and TCP, but the AutomatePro service is configured for the serial IO-controller path.

</details>

##### Foxglove Bridge and Visualization
`automatepro-foxglove-bridge.service` starts the Foxglove Bridge used by the [Quick Start Guide](./quick-start-guide.mdx). It runs on the host, loads `/etc/opt/automatepro/automatepro.conf`, and launches the bridge from `/etc/opt/automatepro/ros/foxglove_bridge_launch.xml`. After editing the launch file, restart the bridge:

```bash
sudo systemctl restart automatepro-foxglove-bridge.service
```

`automatepro-viz.service` runs the AutomatePro model and IMU transform publishers on the host for visualization. The base package installs, enables, and starts it.

Production systems that do not need remote visualization can disable the bridge service:

```bash
sudo systemctl disable --now automatepro-foxglove-bridge.service
```


# --- camera-mounting.mdx ---

---
description: Mounting the GMSL2 camera using the camera mount, feed-through and shade.
sidebar_position: 3
---
# Camera Mounting

This procedure covers the [Camera Mount / Feed-Through / Shade](../../accessories/cameras/camera-mount-feedthrough-shade.mdx) (AMP-1011), used with the [GMSL2 Monocular Camera](../../accessories/cameras/gmsl2-camera.mdx) (AMP-1003).

import Camera_Mount_Assembled from '../../accessories/cameras/images/camera-mount-assembled.png'
import Camera_Mount_Exploded from './images/camera-mount-exploded-numbered.png'

The camera mounting assembly is based on the icotek KEL-FG-ER-B4 cable feedthrough.
In addition to the standard icotek component, Lemvos manufactures two custom parts:

- Camera alignment / heat-sinking plate (1)
- Camera shade (2)

<figure style={{ textAlign: 'center' }}>
  <img src={Camera_Mount_Exploded} alt="Exploded view of the camera mounting solution" style={{ width: '48%' }} />
  <figcaption>Exploded view of the camera mounting solution.</figcaption>
</figure>

<figure style={{ textAlign: 'center' }}>
  <img src={Camera_Mount_Assembled} alt="Camera mounting details" style={{ width: '40%' }} />
  <figcaption>Camera mounting details, showing gasket, and 4 x DIN912 M5 mounting bolts.</figcaption>
</figure>

## Installation

When installing the assembly onto a mounting surface, first drill a clearance hole large enough for the camera cable and connector to pass through. Then drill the four mounting holes required to secure the complete assembly.

:::info
The KEL-FG-ER-B4 housing is rated to IP65. However, when used with the specified grommet insert, the overall cable-entry assembly is limited to IP54.
:::


# --- breakout-board-mounting-instructions.mdx ---

---
description: Installing and removing the dev breakout board on the AutomatePro.
sidebar_position: 2
---
# Dev Breakout Board Mounting Instructions

This procedure covers the [Development Breakout Board](../../accessories/development-tools/breakout-board.mdx) (AMP-1004).

import AMP_BREAKOUT_INSTALL from './images/AMP-100-AMP-ASSY-REV-A-BREAKOUT-INSTALL-F.PNG'

<figure style={{ textAlign: 'center' }}>
  <img src={AMP_BREAKOUT_INSTALL} alt="AutomatePro Breakout Installation" style={{ width: '100%' }} />
  <figcaption>AutomatePro Breakout Board Installation</figcaption>
</figure>

## Installation

1. When installing the breakout board, first ensure that the device is powered down and remove the main connectors.

2. Align the connector and carefully push the breakout board onto the AutomatePro. Warning: Only push inside the area highlighted. Push the board down until it comes to a hard stop.

3. By hand, install all four M3 x 30 bolts [1].

4. Begin tightening the bolts in a cross-star pattern. Tighten the bolts until the part comes to a hard stop, as shown in the image.

## Removal

1. Ensure that the device is powered down and remove any external connectors.

2. Using a tool, carefully loosen and remove the four M3 x 30 bolts [1].

3. Once the bolts are removed, carefully lift the breakout board off the AutomatePro. Warning: Only lift from the area highlighted to avoid damaging the connectors.


# --- mechanical.mdx ---

---
description: Mounting, installation and cooling guidance for the AutomatePro.
sidebar_position: 1
---
# AutomatePro Mounting and Cooling
## AutomatePro Installation

import AMP_INSTALL from './images/AMP-INSTALL-GA.PNG'

<figure style={{ textAlign: 'center' }}>
  <img src={AMP_INSTALL} alt="AutomatePro Installation" style={{ width: '60%' }} />
  <figcaption>AutomatePro Nominal Installation</figcaption>
</figure>

1. Install the four provided rubber stand-offs (2) and tighten them until they come to a hard stop. For through-hole installations, secure each stand-off with a nut on the underside before tightening.

2. Position the AutomatePro on top of the stand-offs and secure it using the four provided DIN912-M6x16 socket head cap screws (1).

## DIN Rail Installation

This procedure covers the [DIN Rail Mount](../../accessories/din-rail-mount.mdx) (AMP-1005).

import DIN_Rail_Exploded from './images/din-rail-mount-exploded-numbered.png'
import DIN_Rail_Plate from '../../accessories/images/din-rail-mount-plate.png'

<div style={{ display: 'flex', gap: '20px', justifyContent: 'center', alignItems: 'flex-start' }}>
  <figure style={{ textAlign: 'center', flex: 2 }}>
    <img src={DIN_Rail_Exploded} alt="Exploded view of the DIN rail mounting kit" style={{ width: '80%' }} />
    <figcaption>Exploded view of DIN rail mounting kit (highlighted in blue)</figcaption>
  </figure>
  <figure style={{ textAlign: 'center', flex: 1 }}>
    <img src={DIN_Rail_Plate} alt="DIN rail mounting plate" style={{ width: '70%' }} />
    <figcaption>Mounting plate</figcaption>
  </figure>
</div>

The DIN rail mount is designed to fit a standard 35 mm DIN rail (IEC/EN 60715). The DIN rail mounting kit is supplied complete and includes:

- 4x M6 female-to-female mounting standoffs (1)
- 1x DIN rail clip-on mount (2)
- 3x mounting plates (3)
- All required fasteners

To install the unit, hook the lower spring section of the DIN rail mount onto the rail. Push the upper section of the mount toward the rail and rotate it into position until it clips securely into place.

To remove the unit, reverse the installation procedure.

### General Installation Notes

- In high-vibration environments, use a threadlocker or wedge washers to ensure the fasteners remain secure.
- If custom stand-offs are used, maintain a minimum clearance of 6mm between the bottom of the heat sink and the mounting surface.
- The AutomatePro can be mounted in any orientation; however, mounting the unit with the Y+ axis pointing upward is recommended to prevent water pooling and improve convective cooling.

## Heat Sinking Considerations

import AMP_HEATSINK_FAN from './images/amp-heatsink-fan.png'

<figure style={{ textAlign: 'center' }}>
  <img src={AMP_HEATSINK_FAN} alt="AutomatePro heat sink with fan assembly highlighted" style={{ width: '55%' }} />
  <figcaption>AutomatePro heat sink with fan assembly highlighted.</figcaption>
</figure>

| Configuration            | Lemvos Recommendation                                                                 |
|------------------------------|-------------------------------------------------------------------------------------------|
| Jetson Orin Nano 8GB         | Standard heat sink without fan.                                                           |
| Jetson Orin NX 8GB & 16GB    | 1. Heat sink with mounted fan.<br />2. AutomatePro heat sink mounted to a larger heat-sinking structure. |

:::note
1. The fan mounted to the heat sink is rated to IP55.
2. The fan is controlled by the onboard Jetson thermal controller.
3. When mounting the unit to a larger heat-sinking structure, the standard rubber isolation mounts should be replaced with aluminum blocks to allow heat to be conducted into the structure.
4. These recommendations assume steady state operation at an ambient temperature of 45 °C with maximum CPU and GPU load. If the ambient temperature or CPU/GPU loads are reduced, operation without the fan may be possible.
:::


# --- gnss.mdx ---

---
sidebar_position: 2
description: The GNSS tab of the AutomatePro Configurator, with the position and heading map, the receiver settings and configuration, and the RTK corrections.
---

# GNSS

import configuratorGnss from '../../images/configurator/configurator_gnss.png';

<img src={configuratorGnss} alt="The GNSS tab of the AutomatePro Configurator" style={{width: '100%'}}/>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import to the import block after the H1, for example:
import configuratorGnssReceivers from '../../images/configurator/configurator_gnss_receivers.png';
and replace its comment with:
<img src={configuratorGnssReceivers} alt="..." style={{width: '100%'}}/>
*/}

The GNSS tab shows the position and heading on a map, edits the driver settings and the configuration of the two u-blox receivers, and sets up the RTK corrections. The panel calls the position receiver **Base** and the heading receiver **Heading**. How the two receivers compute the position and the heading is described in [RTK Positioning](../sensors/gnss/position.mdx) and [RTK Heading](../sensors/gnss/heading.mdx).

## Receivers & RTK Corrections

{/* IMAGE: images/configurator/configurator_gnss_receivers.png - the GNSS receivers and RTK corrections cards in the left column */}

The **GNSS receivers** card lists the receivers the configurator server knows, each with its role, `Base` or `Heading`, and a light that is green while its driver node runs. Select a receiver to open its settings on the right. The **RTK corrections** card below it lists the correction client in use, NTRIP or SPARTN; select it to open its settings.

## Position & Heading

{/* IMAGE: images/configurator/configurator_gnss_map.png - the Position and heading map with the position, the dashed track, the heading line, and the compass */}

{/* vale AutomatePro.British = NO */}

The map shows the Base receiver's position as a dot, its recent track as a dashed line, and the robot's heading as a solid line from the position. The compass in the corner shows the robot heading and the course over ground. **Centre** moves the map back to the position, and **Satellite** switches to satellite tiles when a tile URL is set in the panel settings. The map tiles need an internet connection; without them, the position, track, and heading still draw.

{/* vale AutomatePro.British = YES */}

Under the map, four cards:

- **Component information**: the receiver and, once read, its model and firmware.
- **Motion and heading**: the baseline heading, the robot heading, its accuracy, the course over ground while the robot moves, and the heading minus the course.
- **Accuracy**: the position fix, such as `RTK fix`, the heading's baseline solution, the horizontal accuracy the receiver estimates, and the heading accuracy.
- **Data rates**: the navigation rate the receiver is set to and the rates of the position and heading messages received.

## Setup

{/* IMAGE: images/configurator/configurator_gnss_setup.png - the Setup sub-tab of the Configuration card */}

With a receiver selected, the **Setup** sub-tab holds its everyday settings:

- **Publishing**: which messages the driver publishes, such as the heading message (NAV-RELPOSNED), the heading as an IMU message (NAV-HEADING), the hardware and system status, and NMEA sentences.
- **Update rate**: the measurement interval, the measurements per solution, and the resulting solution rate. These are receiver keys: select **Read receiver** first.
- **RTK corrections** (Base receiver): the RTCM 3 and SPARTN inputs on USB and the SPARTN source.
- **Heading rotation** (Heading receiver): how the antennas are mounted relative to the robot's front.

While an update rate is staged, the map draws a ring at each fix the new rate would keep along the real path.

## Advanced

{/* IMAGE: images/configurator/configurator_gnss_advanced.png - the Advanced sub-tab with the Receiver configuration key browser */}

The **Advanced** sub-tab has three sections:

- **Watchdog**: the driver's timeout.
- **Receiver configuration**: every configuration key of the receiver, described below.
- **YAML**: the driver's parameter file in an editor.

## Receiver Configuration

{/* IMAGE: images/configurator/configurator_gnss_receiver_configuration.png - the key browser with a key opened, showing its RAM, BBR, Flash, and default values */}

A u-blox receiver keeps several hundred configuration keys, such as its message rates, its constellations, and its ports, in three layers: **RAM**, the running configuration, lost at a power cycle; **BBR**, the battery-backed RAM, kept while the backup supply lasts; and **Flash**, kept for good. At power-up the receiver starts from the BBR, then the Flash, then its defaults.

**Receiver configuration** reads every key from all three layers and the defaults, and lets you browse, search, and change any of them, as u-blox u-center does, without connecting the receiver to another computer. The keys that the heading needs on each receiver are listed in [Differential Heading Configuration](../sensors/gnss/configuration.mdx#differential-heading-configuration).

1. Select **Read receiver** under **Pending changes**. The driver node stops while the configurator server reads the receiver over its serial port, and starts again afterwards.
2. Browse the keys by **Category**, or type in **Find key**. **Modified** shows only the keys that differ from the defaults, and **Not persisted** only those whose running value would not survive a restart.
3. Select a key to see its type, unit, and the value in each layer and **After restart**. Type a **New value** and select **Stage**.
4. Under **Pending changes**, tick the layers to write, **RAM**, **BBR**, and **Flash**, and select **Apply**, up to 64 keys at a time.

Writing the receiver needs the configurator server and `allow_gnss_apply`, set as in [Enable Configuration Writes](index.mdx#enable-configuration-writes). While the Base receiver is down, the Heading receiver has no valid heading.

## RTK Corrections Settings

{/* IMAGE: images/configurator/configurator_gnss_rtk.png - the RTK client's Setup sub-tab with the caster, position report, and login */}

With the RTK corrections selected, the right column edits the correction client. The clients and the tested correction services are described in [RTK Correction](../sensors/gnss/correction.mdx).

- **Correction source**: none, NTRIP, or SPARTN.
- **Caster**: the host, the mountpoint, the port, and **Encrypted connection (TLS)**.
- **Position report**: how often the client sends the receiver's position to the caster. A Virtual Reference Station caster needs it to keep streaming.
- **Login**: the caster's username and password, written to `/etc/opt/automatepro/secrets` and never to the parameter file. Writing them needs `allow_login_write`.
- **Reconnect** (NTRIP, under Advanced): the waits before the client connects again after a failure.

The client sends its login in HTTP Basic authentication, which only encodes it. Without TLS, anyone who can read the traffic to the caster can read the login. Turn on **Encrypted connection (TLS)**, with the caster's TLS port, wherever the caster offers it. [RTK Correction Services](../sensors/gnss/correction.mdx#rtk-correction-services) gives the host and port of each tested service.

**Apply** writes the login and the client's settings, switches to the chosen client, and starts it.


# --- index.mdx ---

---
description: Monitor and configure AutomatePro with the AutomatePro Configurator panel in Foxglove Studio.
---

# Configurator

import automateproConfigurator from '../../mp4/automatepro-configurator.mp4';

<div style={{ display: 'flex', justifyContent: 'center', padding: '20px', margin: '0px 0px 30px 0px' }}>
    <video src={automateproConfigurator} controls preload="metadata" playsInline aria-label="Use the AutomatePro Configurator" style={{width: '70%'}}/>
</div>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import directly after the H1, for example:
import configuratorOverview from '../../images/configurator/configurator_overview.png';
and replace its comment with:
<img src={configuratorOverview} alt="..." style={{width: '100%'}}/>
*/}

The AutomatePro Configurator is a Foxglove Studio panel that monitors and configures AutomatePro. It shows the live state of the computer, the GNSS receivers, the cameras, the IMU, and the IO controller, and changes their settings on the robot. To install it and connect Foxglove Studio to AutomatePro, follow [Configurator Installation](../../quick-start-guide.mdx#foxglove-interface) in the Quick Start Guide.

Each tab has its own page, listed under [Tabs & Rail](#tabs--rail).

## Before You Start

{/* IMAGE: images/configurator/configurator_overview.png - the panel with the Home tab open, showing the rail, the three columns, and the Log */}

The panel talks to AutomatePro through Foxglove Bridge, `ws://<ip-address>:8765`. It reads topics and node parameters, calls the nodes' services, and publishes the IO controller outputs through it. The configurator server, `automatepro-configurator-server.service`, is installed with the AutomatePro software and adds what the bridge alone cannot do: it reads and writes the parameter files and the GNSS receiver configuration, reports the system information, and runs the camera gateway and the camera frame sync.

| Feature | Panel alone | With the configurator server | With the camera gateway |
|---|:---:|:---:|:---:|
| Live topics, graphs, map, 3D views, diagnostics, IO controller | Yes | Yes | Yes |
| Read and set running parameters, restart the drivers | Yes | Yes | Yes |
| IMU tare and calibration, solving a camera calibration | Yes | Yes | Yes |
| Camera video over H.264 and Raw | Yes | Yes | Yes |
| Parameter files on AutomatePro: compare, write, keep over a restart | No | Yes | Yes |
| GNSS receiver configuration, RTK corrections, and logins | No | Yes | Yes |
| System information, processes, camera frame sync | No | Yes | Yes |
| Camera video over WebRTC and RTSP | No | No | Yes |

As installed, the configurator server reads the parameter files and the receivers but writes neither. To let the panel save changes, follow [Enable Configuration Writes](#enable-configuration-writes).

## Panel Layout

{/* IMAGE: images/configurator/configurator_layout.png - the panel with the rail, the server status, the left, center, and right columns, and the Log labeled */}

### Tabs & Rail

The rail on the left lists the tabs: Home, GNSS, Camera, IMU, IO Controller, Diagnostics, and Parameters. Below them, **Help** opens [Configurator Installation](../../quick-start-guide.mdx#foxglove-interface) in the Quick Start Guide, and **Settings** opens the panel settings in Foxglove's settings sidebar. Turn a tab off under **Tabs** in the panel settings to remove it from the rail.

| Tab | Description |
|---|---|
| [Home](home.mdx) | Shows the AutomatePro identity and software, and the computer's system load, processes, and packages. |
| [GNSS](gnss.mdx) | Shows the position and heading on a map, and edits the receivers' driver settings, their configuration, and the RTK corrections. |
| [Camera](camera.mdx) | Shows each camera's video, edits its driver settings, the camera gateway, and the frame sync, and calibrates its lens. |
| [IMU](imu.mdx) | Shows the IMU attitude on the AutomatePro model, and edits the driver settings, the tare, and the sensor calibration. |
| [IO Controller](io-controller.mdx) | Shows the IO controller diagnostics and inputs, sends its outputs, and edits the input calibration. |
| [Diagnostics](diagnostics.mdx) | Shows every component on the `/diagnostics` topic as a status board. |
| [Parameters](parameters.mdx) | Reads and sets the parameters of any running node and compares them with the node's parameter file. |

### Server Status

{/* IMAGE: images/configurator/configurator_server_status.png - the server status row at the top of the left column, with the Resume button */}

The top of every tab's left column shows the configurator server's state:

| State | Meaning |
|---|---|
| `Server reachable` (green) | The server answers; every feature that needs it works. |
| `Server paused` (gray) | The server runs but serves nothing. Select **Resume** to resume it. |
| `No configurator server` (gray) | The server never answered, or the data source cannot call services. The panel shows what the topics and node parameters provide. |
| `Server unavailable` (red) | The server answered before and has stopped. |

The server starts paused. The panel resumes it while it is shown, and the server pauses itself again 300 s after its last request. A part of a tab that needs the paused server says so and has its own **Resume** button.

Beside the server status, each tab shows the state of its main topic: `Live` with the measured rate, gray `Silent` before the topic's first message, amber `Stale` once its messages stop for longer than the silence timeout (3 s by default), with how long on hover, or red `Offline` while the selected node does not run.

### Columns & Log

The left column holds the devices of the tab and their Lifecycle card, the center column the main view and its information cards, and the right column the configuration and the **Pending changes**. Drag a border between two sections to resize them, and double-click it to reset it.

The **Log** card under the left column lists the last 200 results and errors of every tab, newest first, each with its level, its tab, and its time.

### Status Chips

Chips carry the state of a value: green is normal, amber needs a look, red is a fault, and gray is off or unknown. Hover over a chip for the reason. A card whose data stops keeps its last values and shows `Stale` in its title.

### Pending Changes & Apply

{/* IMAGE: images/configurator/configurator_pending_changes.png - the Pending changes card with two staged values and the Read, Save draft, Apply, and Discard buttons */}

Changing a value on the GNSS, Camera, IMU, or Parameters tab only stages it. The **Pending changes** card lists each staged value as `name old → new`, and nothing reaches AutomatePro until you select **Apply**. Every apply first opens a confirmation that names what changes, and every confirmation can be canceled.

| Button | Effect |
|---|---|
| **Read** | Reads the parameter file and the running values again. |
| **Save draft** | Keeps the staged values in this browser; **Restore local draft** brings them back. |
| **Apply** | Writes the parameter file, loads it onto the node, and restarts the node: its topics stop for a few seconds. |
| **Discard** | Drops the staged values. |
| **Reset to defaults** | Stages the AutomatePro defaults of one section; Apply sets them. |

**Apply saves to**, in each sensor's panel settings, chooses between writing the parameter file and the running node, the default, or the running node only. Writing the file needs the configurator server and `allow_persistent_apply`; the server checks that the file has not changed since it was read, keeps a backup, writes it, and reads it back.

### Lifecycle

{/* IMAGE: images/configurator/configurator_lifecycle.png - the Lifecycle card with the Active chip and the transition buttons */}

The GNSS, Camera, IMU, and Parameters tabs have a **Lifecycle** card for the selected node. It shows the node's state, `Active` in green, and the buttons **Configure**, **Activate**, **Deactivate**, **Cleanup**, and **Shutdown**. Each asks for a confirmation. Deactivate and Cleanup stop the node's topics until it is activated again, and Shutdown stops the node until its process restarts. A node without lifecycle services shows `Not a lifecycle node`.

## Panel Settings

{/* IMAGE: images/configurator/configurator_settings.png - the panel settings in Foxglove's settings sidebar */}

Select **Settings** on the rail to open the panel settings in Foxglove's settings sidebar. The defaults are AutomatePro's; change them only for a robot with other node or topic names. A Foxglove layout saves only the settings changed from their defaults.

| Group | Settings (default) |
|---|---|
| General | Configurator server node, silence timeout (3 s), AutomatePro 3D model, absolute time on graphs |
| Layout | Column widths, Log and bottom row heights, GNSS map height, Reset layout |
| Tabs | Each tab on or off |
| Home | System info topic, load warning (80%), graph history (60 s), watched processes |
| GNSS | Receiver nodes, parameter files, Apply saves to, satellite map, RTK correction clients, topics |
| Camera | Parameter file, Apply saves to, sync check interval (5 min), camera nodes, topics |
| IMU | IMU node, robot description file, model link, driver service prefix, parameter file, Apply saves to, topics |
| IO Controller | IO controller node, services, topics, gauge ranges and colors, calibration slider ranges |
| Diagnostics | Diagnostics topic, stale timeout (5 s) |

## Enable Configuration Writes

As installed, the configurator server does not write the ROS parameter files, the GNSS receiver configuration, or the logins, so the panel cannot save changes to them. To allow it, edit the server's startup policy on AutomatePro.

:::warning[Important]
Foxglove Bridge on AutomatePro listens on every network interface and exposes every ROS 2 service, including the configurator server's, to any computer that can reach port 8765. Enable writes only while AutomatePro is on a trusted network.

The shipped policy already lets any such computer switch the frame sync of the four-camera board, at once and for every later boot (`allow_frame_sync: true`), turn the camera gateway on and off (`allow_mediamtx: true`), and read the system information (`allow_system_info: true`). Where the bridge is reachable from an untrusted network, set these keys to `false` in the policy file and restart the server, as described below.
:::

| Key | Default | Allows |
|---|---|---|
| `allow_persistent_apply` | `false` | Writing the `.yaml` and `.yml` files under `/etc/opt/automatepro/ros`: Apply persistent, the YAML editors, and the sensor tabs' file writes. The server keeps a backup of each file it replaces. |
| `allow_gnss_apply` | `false` | Writing the configuration of the receivers listed under `gnss_devices`. |
| `allow_login_write` | `false` | Writing the NTRIP, SPARTN, and camera gateway logins. |
| `allow_mediamtx` | `true` | Turning the camera gateway on and off. |
| `allow_frame_sync` | `true` | Switching and checking the camera frame sync. |
| `allow_system_info` | `true` | Home's device facts, system information, and packages. |

1. Open the policy file:

   ```bash
   sudoedit /etc/opt/automatepro/configurator-server/config.yaml
   ```

2. Under `automatepro_configurator_server.ros__parameters`, set the keys you need to `true`, for example:

   ```yaml
   allow_persistent_apply: true
   allow_gnss_apply: true
   ```

:::warning[Important]
The server reads the policy only when it starts. Restart it after editing the file:

```bash
sudo systemctl restart automatepro-configurator-server
```
:::

The server does not start when it cannot accept the policy, or when the file is not owned by root or is writable by group or others. Inspect the reason with:

```bash
sudo journalctl -u automatepro-configurator-server -n 100 --no-pager
```

<details>
  <summary>Developer Notes: configurator server and ports</summary>

`/automatepro_configurator_server` is a lifecycle node. It starts inactive, paused, the panel activates it while the panel is shown, and it deactivates itself after `idle_timeout_s` in the policy, 300 s, without a request. `automatepro_system_monitor` publishes the computer's load on `/diagnostics` while the server is active.

The panel uses these ports on AutomatePro:

| Port | Protocol | Description |
|---|---|---|
| 8765 | TCP | Foxglove Bridge WebSocket, served by `automatepro-foxglove-bridge.service`. |
| 8889 | TCP | Camera gateway WebRTC connection setup. |
| 7189 | UDP | Camera gateway WebRTC video. |
| 8554 | TCP | Camera gateway stream for other video players, at `rtsp://<ip-address>:8554/<camera_name>`. |

`mediamtx_webrtc_udp_port` in the policy file sets the UDP port of the WebRTC video, from 1024 to 65535; without it, the gateway uses 7189. A port that another program holds keeps the gateway from starting.

The configurator server starts and stops the camera gateway, `automatepro-mediamtx.service`, as the Camera tab turns it on and off. The gateway is off until you turn it on.

</details>


# --- diagnostics.mdx ---

---
sidebar_position: 6
description: The Diagnostics tab of the AutomatePro Configurator, which shows every component on the /diagnostics topic as a status board.
---

# Diagnostics

import configuratorDiagnostics from '../../images/configurator/configurator_diagnostics.png';

<img src={configuratorDiagnostics} alt="The Diagnostics tab of the AutomatePro Configurator" style={{width: '100%'}}/>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import to the import block after the H1, for example:
import configuratorDiagnosticsComponents from '../../images/configurator/configurator_diagnostics_components.png';
and replace its comment with:
<img src={configuratorDiagnosticsComponents} alt="..." style={{width: '100%'}}/>
*/}

The Diagnostics tab shows every component on the `/diagnostics` topic as a status board. It changes nothing and works without the configurator server.

## Components

{/* IMAGE: images/configurator/configurator_diagnostics_components.png - the Components table with the level filters */}

The **Components** table lists one row per component with its level, `OK`, `WARN`, `ERROR`, or `STALE`, its message, its hardware ID, and the age of its last report. A component that reports nothing for the stale timeout, 5 s by default, counts as `STALE`, and its age turns amber. Type in **Find component**, or select the level chips, to filter the rows. Errors come first.

## Inspector

{/* IMAGE: images/configurator/configurator_diagnostics_inspector.png - the Inspector with a component's values and its changes */}

Select a component to open it in the **Inspector**: its level, message, hardware ID, every value it reports, and its recent changes.


# --- camera.mdx ---

---
sidebar_position: 3
description: The Camera tab of the AutomatePro Configurator, with the camera video, the driver settings, the camera gateway, the frame sync, and the lens calibration.
---

# Camera

import configuratorCamera from '../../images/configurator/configurator_camera.png';

<img src={configuratorCamera} alt="The Camera tab of the AutomatePro Configurator" style={{width: '100%'}}/>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import to the import block after the H1, for example:
import configuratorCameraVideo from '../../images/configurator/configurator_camera_video.png';
and replace its comment with:
<img src={configuratorCameraVideo} alt="..." style={{width: '100%'}}/>
*/}

The Camera tab shows the video of every GMSL2 camera, edits each camera's driver settings, runs the camera gateway and the frame sync, and calibrates the lenses. The strip at the top of the right column switches between **Setup**, **Calibration**, and **Advanced**. The cameras, their topics, and their parameters are described in [GMSL2 Camera](../sensors/gmsl2-camera.mdx).

## Cameras & Video

{/* IMAGE: images/configurator/configurator_camera_video.png - the Video card with All cameras, each tile with its picture, size, rate, and sync label */}

The **Cameras** card lists the camera nodes, each with a light that is green while it runs. The **Video** card opens on **All cameras**, a grid of every camera; select a tile, or **Selected camera**, to show one camera at full size. Each picture's caption shows its size and rate.

The **WebRTC | H.264 | Raw** switch chooses how the picture reaches the panel; a choice is grayed out while the camera does not provide it, with the reason on hover.

| Picture | Path | Available while |
|---|---|---|
| WebRTC | The camera gateway, over UDP: best on slow links | The camera encodes H.264 and sends RTP, and the camera gateway has a login |
| H.264 | The H.264 topic over Foxglove's connection | The camera encodes and publishes H.264 |
| Raw | The `image_raw` topic, uncompressed: high bandwidth | The camera publishes `image_raw` |

Under the video, **Component information** shows the sensor, format, and encoder, and **Data rates** the sensor rate and the bandwidth of the raw and H.264 streams.

## Setup

{/* IMAGE: images/configurator/configurator_camera_setup.png - the Setup sub-tab with Raw image, Video compression, Rotation, and RTP stream */}

The **Setup** sub-tab holds the selected camera's settings:

- **Raw image**: publish `image_raw`, its resolution, and its rate.
- **Video compression**: encode and publish H.264, its resolution, frame rate, bitrate, and keyframe interval, and whether to rectify the lens distortion.
- **Rotation**: turn the picture by a preset or any angle.
- **RTP stream**: send the H.264 stream over RTP, as the camera gateway needs, to its destination and port.

**Apply** restarts the camera's pipeline, which stops its video for a few seconds: change one camera at a time.

## Camera Gateway

{/* IMAGE: images/configurator/configurator_camera_gateway.png - the Camera gateway section with its state chip, the WebRTC and RTSP switches, and the login */}

The camera gateway, `automatepro-mediamtx.service`, serves the cameras over WebRTC to this panel and over RTSP to other video players, at `rtsp://<ip-address>:8554/<camera_name>`. The configurator server starts it only while **Camera gateway on** is set, and the setting needs `allow_mediamtx`, as in [Enable Configuration Writes](index.mdx#enable-configuration-writes).

The gateway serves a camera only while its driver sends its H.264 stream over RTP to `127.0.0.1`, which **RTP stream** sets: `compression.rtp.enable: true` and `compression.rtp.ip: 127.0.0.1` in `camera_params.yaml`, described in [GMSL2 Camera](../sensors/gmsl2-camera.mdx#configuration). RTP is off as shipped. The gateway serves the stream only to a viewer with the camera login, which **Username** and **Password** set; without a login, nobody can watch. The password stays on this computer, and saving the login on AutomatePro needs `allow_login_write`. The video travels unencrypted, so use an encrypted connection to AutomatePro.

After you turn the gateway on, check that it runs:

```bash
systemctl status automatepro-mediamtx
```

A running gateway shows `active (running)`.

## Frame Sync

{/* IMAGE: images/configurator/configurator_camera_frame_sync.png - the Frame sync section with the Check sync table */}

The frame sync exists only on the four-camera GMSL2 board, as described in [Frame Sync on the Four-Camera Board](../sensors/gmsl2-camera.mdx#frame-sync-on-the-four-camera-board). **Turn frame sync on** or **Turn frame sync off** saves the choice for every boot, sets it on the running board, and restarts every running camera. It needs `allow_frame_sync`.

**Check sync** compares the cameras' frame starts for 10 s and lists each camera's rate, drift, and offset. It costs about 0.2 s of CPU and does not touch the streams. While the frame sync is on, the tab checks by itself every sync check interval, 5 min by default. Each picture's caption shows its result:

| Label | Meaning |
|---|---|
| `Reference` | The camera the others are compared to, the lowest port that streamed. |
| `Synced` | On the pulse. |
| `Not synced` | Off the pulse: select **Restart** beside it in the table, and the check runs again once its stream is back. |
| `Not checked` | No frames during the check, or restarted since. |
| `Check failed` | The check did not finish; the reason is on hover. |

## Advanced

{/* IMAGE: images/configurator/configurator_camera_advanced.png - the Advanced sub-tab with Camera name, Watchdog, IPC, and YAML */}

The **Advanced** sub-tab holds the camera name and its `frame_id`, the watchdog, the IPC output to a consumer on AutomatePro, and the camera's parameter file in an editor.

## Calibration

{/* IMAGE: images/configurator/configurator_camera_calibration.png - the Calibration view with the board detected, the coverage bars, and the Proposed values */}

The **Calibration** view solves a camera's lens calibration in the panel, as ROS `camera_calibration` does, from the raw image. Choose **Mono** for one camera or **Stereo** for a pair, and **Pinhole** or **Fisheye** for the lens.

1. Under **Board**, choose **ChArUco** or **Chessboard** and enter its squares and sizes. **Save board image** saves a printable board.
2. Select **Start** and move the board in front of the camera, across the picture, near and far, and tilted, until the **X**, **Y**, **Size**, and **Skew** bars fill.
3. Select **Stop and calibrate**, available from 40 views or once every bar is full.
4. Check the result under **Proposed values**: its RMS error, its focal lengths, its principal point, and its distortion. **Rectified** shows the picture with the distortion removed.
5. Select **Accept** to set the calibration on the camera at once, or to write it to the camera's file, which needs `allow_persistent_apply` and takes effect at the driver's next restart.

For a stereo pair, choose the **Left camera** and the **Right camera**. The panel pairs their frames by timestamp, up to 0.1 s apart, and shows the epipolar error: how far the same board corner lands from the same row in the two rectified pictures.


# --- io-controller.mdx ---

---
sidebar_position: 5
description: The IO Controller tab of the AutomatePro Configurator, with the IO controller diagnostics, the inputs and outputs, and the input calibration.
---

# IO Controller

import configuratorIo from '../../images/configurator/configurator_io.png';

<img src={configuratorIo} alt="The IO Controller tab of the AutomatePro Configurator with the analog inputs" style={{width: '100%'}}/>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import to the import block after the H1, for example:
import configuratorIoSystem from '../../images/configurator/configurator_io_system.png';
and replace its comment with:
<img src={configuratorIoSystem} alt="..." style={{width: '100%'}}/>
*/}

The IO Controller tab shows the IO controller's diagnostics and inputs and sends its outputs. It works without the configurator server. The switch at the top chooses the section: **System**, **Digital drives**, **Digital outputs**, **Digital inputs**, or **Analog inputs**. The IO controller and its topics are described in [IO Controller](../diagnostics/io-controller.mdx) under Diagnostics.

The **IO Controller** card on the left lists the controller's topics, each with a light that is green while it delivers; select a topic to open its section. Numeric readouts are averaged over 5 s.

:::warning[Important]
Every output command is sent only after you confirm it. The confirmation names the output, its value, and the topic it is published on. The controls show the last command sent, not the state of the output.
:::

## System

{/* IMAGE: images/configurator/configurator_io_system.png - the System section with the voltage, current, power, and temperature gauges and the Power good lights */}

**System** shows the battery voltage, the compute power, the IO 12V and 5V rails' voltage, current, and power, and the IO board temperature as gauges, and the **Power good** light of each rail.

## Digital Drives

{/* IMAGE: images/configurator/configurator_io_drives.png - the Digital drives section with the Drive OK lights and the drive units */}

**Digital drives** shows the **Drive OK** light of each drive and one unit per drive output. Choose **Half bridge** to drive its high or low side, or **Full bridge** to drive it forward or in reverse, set the duty cycle, and select **Send**. The drive outputs are described in [Digital Drive Out](../io/digital-drive-out.mdx).

## Digital Outputs

{/* IMAGE: images/configurator/configurator_io_outputs.png - the Digital outputs section with the high-side and low-side outputs and the warning buzzer and lights */}

**Digital outputs** holds the high-side and low-side outputs, each with a duty cycle and **Send**, and the warning buzzer and the two warning lights, each with **ON** and **OFF**. Under each output section, **Channel names** sets your own names for the outputs, saved with the Foxglove layout, and **Breakout pinout** and **Connector pinout** show where each output is wired. The outputs are described in [Digital Out](../io/digital-out.mdx) and [Warning Systems](../io/warning-systems.mdx).

## Digital Inputs & Analog Inputs

{/* IMAGE: images/configurator/configurator_io_inputs.png - the Analog inputs section with its live graph */}

**Digital inputs** shows each input's state over the last 30 s as a timeline, and **Analog inputs** each input's value as a graph. The inputs are described in [Digital In](../io/digital-in.mdx) and [Analog In](../io/analog-in.mdx).

## Input Calibration

{/* IMAGE: images/configurator/configurator_io_calibration.png - the Calibration sub-tab of Analog inputs with the slope, offset, and alpha of each channel */}

The **Calibration** sub-tab of an input section edits the calibration the IO controller applies: for each analog input its slope, offset, and low-pass filter alpha, and for each digital input whether it is inverted. Select **Read** to read the current values, change them, and select **Apply**. The IO controller saves each value in its flash at once.


# --- home.mdx ---

---
sidebar_position: 1
description: The Home tab of the AutomatePro Configurator, with the device identity, the software, and the computer's load, processes, and packages.
---

# Home

import configuratorHome from '../../images/configurator/configurator_home.png';

<img src={configuratorHome} alt="The Home tab of the AutomatePro Configurator" style={{width: '100%'}}/>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import to the import block after the H1, for example:
import configuratorHomeDevice from '../../images/configurator/configurator_home_device.png';
and replace its comment with:
<img src={configuratorHomeDevice} alt="..." style={{width: '100%'}}/>
*/}

Home shows AutomatePro as the panel sees it: the device, its software, and the live load of its computer. It changes nothing on the robot.

## AutomatePro & Documentation

{/* IMAGE: images/configurator/configurator_home_device.png - the AutomatePro and Documentation cards in the left column */}

The **AutomatePro** card shows the server status, the device name, the device ID, the configuration code, the production date, the hardware revision, and the software image, the version of the `automatepro-installer` package. The device facts come from the configurator server; a value it cannot read shows a gray `Unknown` chip with the reason on hover.

## Front View

{/* IMAGE: images/configurator/configurator_home_front.png - the Front view card with the connector photo and the Software, IO controller, and System info cards */}

The **Front view** card holds three cards:

- **Software**: the configurator server's version, the ROS distribution, and the server node.
- **IO controller**: the firmware and hardware versions of `/io_controller`, read from its parameters.
- **System info**: the board, JetPack, L4T, CUDA, operating system, kernel, power mode, uptime, and root filesystem use.

The button in the card's title switches this panel between the light and the dark theme; Foxglove and its other panels keep theirs.

## System Load

{/* IMAGE: images/configurator/configurator_home_load.png - the System load card with the CPU and Memory graphs, Swap, GPU, and the temperature and power gauges */}

The **System load** card shows the computer's load from `automatepro_system_monitor` on `/diagnostics`:

- **CPU** and **Memory** graphs over the last 60 s. The CPU graph draws each core as a thin line under the total; turn a core on in the graph's legend. Drag or scroll to zoom in, and select **Reset view** to return to the live view.
- **Swap** and **GPU** use.
- **Temperatures**: one gauge per thermal zone.
- **Power**: one gauge per power rail.

A value turns amber above the load warning, 80% by default. Without the system monitor, as when the configurator server is paused, the card shows the CPU and memory that Foxglove Bridge publishes on `/foxglove_bridge/sysinfo`.

## Processes

{/* IMAGE: images/configurator/configurator_home_processes.png - the Processes table with Find process */}

The **Processes** table lists the watched processes with their running state, PIDs, kernel state, CPU, memory, and threads. Select a column header to sort by it, and type in **Find process** to filter the list. The panel tells the system monitor which processes to watch: add or remove them under **Home**, **Watched processes**, in the [panel settings](index.mdx#panel-settings).

## Packages

{/* IMAGE: images/configurator/configurator_home_packages.png - the Packages card with the .deb and workspace package tables */}

The **Packages** card lists the installed AutomatePro `.deb` packages and the packages in the configurator server's workspace folders, each with its version.


# --- imu.mdx ---

---
sidebar_position: 4
description: The IMU tab of the AutomatePro Configurator, with the attitude view, the driver settings, the tare, and the sensor calibration.
---

# IMU

import configuratorImu from '../../images/configurator/configurator_imu.png';

<img src={configuratorImu} alt="The IMU tab of the AutomatePro Configurator" style={{width: '100%'}}/>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import to the import block after the H1, for example:
import configuratorImuAttitude from '../../images/configurator/configurator_imu_attitude.png';
and replace its comment with:
<img src={configuratorImuAttitude} alt="..." style={{width: '100%'}}/>
*/}

The IMU tab shows the IMU's attitude on the AutomatePro model, edits the driver settings, tares the IMU, and runs the guided sensor calibration. The strip at the top of the right column switches between **Setup**, **Calibration**, and **Advanced**. The IMU, its topics, and its parameters are described in [IMU](../sensors/imu.mdx) under Sensors.

## Attitude

{/* IMAGE: images/configurator/configurator_imu_attitude.png - the Attitude 3D view with the roll, pitch, and yaw chips */}

The **Attitude** view turns the AutomatePro model, or the robot's own model when **AutomatePro 3D model** is set to **Load from the robot**, by the IMU's orientation, and shows the roll, pitch, and yaw under it. While a mounting change is staged, a see-through model and the staged angles show the attitude the IMU would publish with it.

Under the view, four cards:

- **Component information**: the frame, the transport, and the tare.
- **Motion**: the angular velocity and the linear acceleration.
- **Accuracy**: the orientation's accuracy, its source, and the heading accuracy.
- **Calibration offsets**: the accelerometer, gyroscope, and magnetometer offsets.

## Setup

{/* IMAGE: images/configurator/configurator_imu_setup.png - the Setup sub-tab with Orientation, Publishing, Tare, and Mounting */}

The **Setup** sub-tab holds the IMU's everyday settings:

- **Orientation**: the orientation source and the stabilized orientation.
- **Publishing**: which messages the driver publishes, and their rates.
- **Tare**: **Use persisted tare** and **Tare Now**, which levels the IMU at its current pose and saves the tare in the sensor.
- **Mounting**: how the IMU is mounted on the robot, as roll, pitch, and yaw.

**Apply** sets the values and restarts the driver, which stops the IMU data for a few seconds.

## Calibration

{/* IMAGE: images/configurator/configurator_imu_calibration.png - the Calibration view with the Accelerometer, Gyroscope, and Magnetometer bars */}

The **Calibration** view guides the sensor maker's calibration procedure. Before you start, check the conditions for a calibration in [Orientation Commissioning](../sensors/imu.mdx#orientation-commissioning).

1. Select **Start calibration**. The panel turns on the calibration routines the orientation source needs.
2. Follow the instruction beside each bar: **Accelerometer**, **Gyroscope**, and **Magnetometer**.
3. When every bar shows Medium or High, select **Save calibration**. The panel saves the calibration in the sensor and restores the settings from before the session.

**Cancel** ends the session and restores the settings. **Troubleshooting** lists what to do when a bar does not fill, and **Advanced calibration options** reinitialize the sensor or clear its saved calibration.

## Advanced

{/* IMAGE: images/configurator/configurator_imu_advanced.png - the Advanced sub-tab with Covariance and YAML */}

The **Advanced** sub-tab holds the standard deviations the IMU reports in its covariances, the watchdog, and the IMU's parameter file in an editor.


# --- parameters.mdx ---

---
sidebar_position: 7
description: The Parameters tab of the AutomatePro Configurator, which reads, sets, and compares the parameters of any running node.
---

# Parameters

import configuratorParameters from '../../images/configurator/configurator_parameters.png';

<img src={configuratorParameters} alt="The Parameters tab of the AutomatePro Configurator" style={{width: '100%'}}/>

{/*
IMAGE PLACEHOLDERS: screenshots pending. Each "IMAGE:" comment on this page names its file under docs/docs/images/configurator/.
When a screenshot is in place, add its import to the import block after the H1, for example:
import configuratorParametersNodes from '../../images/configurator/configurator_parameters_nodes.png';
and replace its comment with:
<img src={configuratorParametersNodes} alt="..." style={{width: '100%'}}/>
*/}

The Parameters tab reads and sets the parameters of any running node, and compares them with the parameter file the node loaded. Without the configurator server it reads and sets the running values only.

## Choosing a Node or File

{/* IMAGE: images/configurator/configurator_parameters_nodes.png - the Nodes and Files lists in the left column */}

The **Nodes** list shows every running node; type in **Find node** to filter it. Select a node and it takes the parameter file it loaded. The **Files** list shows the parameter files in the configurator server's folders; select one, or type a path in **YAML file path**, to compare the node with another file. Select **Load**.

## Comparing

{/* IMAGE: images/configurator/configurator_parameters_compare.png - the Configuration editor with the Match, Mismatch, Not declared, and Runtime only chips */}

The **Configuration editor** lists each parameter with its value in the file, its running value, and its status:

| Status | Meaning |
|---|---|
| `Match` | The running value equals the file's. |
| `Mismatch` | The running value differs from the file's. |
| `Not declared` | The file sets a parameter the node does not declare. |
| `Runtime only` | The node has a parameter the file does not set; **Add to file** in **Parameter details** adds it. |

The summary chip above the table opens the list of every difference. Select a parameter to see its description, type, constraints, and range in **Parameter details**.

## Editing and Applying

{/* IMAGE: images/configurator/configurator_parameters_apply.png - the Pending changes card with Set runtime and Apply persistent */}

Edit a value in the table to stage it. Then, under **Pending changes**:

- **Set runtime** sets the running node's values at once. The file is unchanged, and the values last until the node restarts.
- **Apply persistent** writes the file, with a backup. The node takes the new values when it restarts or reconfigures. It needs `allow_persistent_apply`, as in [Enable Configuration Writes](index.mdx#enable-configuration-writes).
- **Save draft** keeps the edits in this browser.


# --- rs485.mdx ---

---
description: Integrated RS485/RS422 serial bus with pinout and termination guidance.
---
# RS485
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import AutomatePro_RS485 from './images/AutomatePro-RS485.png'
import BreakoutBoard_MISC from './images/BreakoutBoard-MISC.png'

## Hardware
One RS485/RS422 bus is integrated into AutomatePro with a max data rate of 500 kbps.



### Connector Pinout
<Tabs>
  <TabItem value="Connector" label="Connector" default>

    <img src={AutomatePro_RS485} style={{width: '100%'}}/>

</TabItem>
  <TabItem value="Development Breakout Board" label="Development Breakout Board">

    <img src={BreakoutBoard_MISC} style={{width: '100%'}}/>

  </TabItem>
</Tabs>

### RS485 Specifications
| Parameter       | Value         |
|-----------------|---------------|
| Transceiver     | THVD1400DR    |
| Data Rate       | 500 kbps      |
| RS485 Standard  | TIA/EIA-485A  |
| Duplex          | Half          |
| Integrated 120 Ω termination resistor | Yes |

## Software

### Serial Port
`/dev/ttyTHS1` is the serial port used for RS485 communication.

## Example

This example sends a two-byte counter every second with `rs485_sender` and prints what `rs485_receiver` reads, on `/dev/ttyTHS1` at 9600 baud, 8 data bits, no parity, 1 stop bit, and no flow control.
The programs are in the `misc` folder of the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run them](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/README.md#rs485).
Run the receiver and the sender in separate terminals, one at each end of the bus.
On a PC with a USB-RS485 adapter, pass the adapter's device as the only argument, for example `python3 rs485_sender.py /dev/ttyUSB0`; on AutomatePro, the `/dev/ttyUSB*` ports belong to the 5G modem.
The Python programs need `pyserial`, and the user needs to be a member of the `dialout` group.

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Sender:** [`rs485_sender.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/rs485_sender.py)

    ```python
    import serial
    import time
    import signal
    import sys

    running = True


    def signal_handler(sig, frame):
        global running
        print("\n[Sender] Stopping...")
        running = False


    signal.signal(signal.SIGINT, signal_handler)


    def main():
        port = sys.argv[1] if len(sys.argv) > 1 else '/dev/ttyTHS1'
        baudrate = 9600

        print(f"[Sender] Opening serial port: {port}")
        try:
            ser = serial.Serial(port, baudrate=baudrate, bytesize=serial.EIGHTBITS,
                                parity=serial.PARITY_NONE, stopbits=serial.STOPBITS_ONE,
                                timeout=1)
        except serial.SerialException as e:
            print(f"[Sender] Failed to open serial port: {e}")
            sys.exit(1)

        print("[Sender] Serial port ready. Press Ctrl+C to stop.")

        counter = 0
        while running:
            data = bytearray([counter & 0xFF, (counter >> 8) & 0xFF])
            ser.write(data)
            print(f"[Sender] Sent Data: {data[0]} {data[1]}")
            counter += 1
            time.sleep(1)

        ser.close()
        print("[Sender] Closed.")


    if __name__ == "__main__":
        main()
    ```

    ```bash
    python3 rs485_sender.py
    ```

    **Receiver:** [`rs485_receiver.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/rs485_receiver.py)

    ```python
    import serial
    import time
    import signal
    import sys

    running = True


    def signal_handler(sig, frame):
        global running
        print("\n[Receiver] Stopping...")
        running = False


    signal.signal(signal.SIGINT, signal_handler)


    def main():
        port = sys.argv[1] if len(sys.argv) > 1 else '/dev/ttyTHS1'
        baudrate = 9600

        print(f"[Receiver] Opening serial port: {port}")
        try:
            ser = serial.Serial(port, baudrate=baudrate, bytesize=serial.EIGHTBITS,
                                parity=serial.PARITY_NONE, stopbits=serial.STOPBITS_ONE,
                                timeout=2)
        except serial.SerialException as e:
            print(f"[Receiver] Failed to open serial port: {e}")
            sys.exit(1)

        print("[Receiver] Serial port ready. Press Ctrl+C to stop.")

        while running:
            data = ser.read(2)
            if len(data) == 2:
                print(f"[Receiver] Received Data: {data[0]} {data[1]}")
            elif len(data) > 0:
                print(f"[Receiver] Partial Data: {list(data)}")
            else:
                print("[Receiver] Timeout - no data")
            time.sleep(0.5)

        ser.close()
        print("[Receiver] Closed.")


    if __name__ == "__main__":
        main()
    ```

    ```bash
    python3 rs485_receiver.py
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Sender:** [`rs485_sender.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/rs485_sender.cpp)

    ```cpp
    #include <iostream>
    #include <cstring>
    #include <thread>
    #include <chrono>
    #include <csignal>
    #include <fcntl.h>
    #include <unistd.h>
    #include <termios.h>

    volatile std::sig_atomic_t running = 1;

    void signal_handler(int) {
        running = 0;
    }

    bool configure_serial_port(int fd) {
        struct termios tty;
        if (tcgetattr(fd, &tty) != 0) {
            perror("[Sender] tcgetattr");
            return false;
        }

        cfsetospeed(&tty, B9600);
        cfsetispeed(&tty, B9600);

        tty.c_cflag = (tty.c_cflag & ~CSIZE) | CS8;
        tty.c_iflag &= ~IGNBRK;
        tty.c_lflag = 0;
        tty.c_oflag = 0;
        tty.c_cc[VMIN]  = 0;
        tty.c_cc[VTIME] = 10;

        tty.c_iflag &= ~(IXON | IXOFF | IXANY);

        tty.c_cflag |= (CLOCAL | CREAD);
        tty.c_cflag &= ~(PARENB | PARODD);
        tty.c_cflag &= ~CSTOPB;
        tty.c_cflag &= ~CRTSCTS;

        if (tcsetattr(fd, TCSANOW, &tty) != 0) {
            perror("[Sender] tcsetattr");
            return false;
        }

        return true;
    }

    int main(int argc, char** argv) {
        signal(SIGINT, signal_handler);

        const char* device = argc > 1 ? argv[1] : "/dev/ttyTHS1";

        std::cout << "[Sender] Opening serial port: " << device << std::endl;

        int fd = open(device, O_RDWR | O_NOCTTY | O_SYNC);
        if (fd < 0) {
            perror("[Sender] open");
            return 1;
        }

        if (!configure_serial_port(fd)) {
            close(fd);
            return 1;
        }

        std::cout << "[Sender] Serial port ready. Press Ctrl+C to stop.\n";

        int counter = 0;
        while (running) {
            uint8_t data[2];
            data[0] = counter & 0xFF;
            data[1] = (counter >> 8) & 0xFF;

            ssize_t bytes_written = write(fd, data, 2);
            if (bytes_written == 2) {
                std::cout << "[Sender] Sent Data: " << static_cast<int>(data[0]) << " " << static_cast<int>(data[1]) << std::endl;
            } else {
                perror("[Sender] Write failed");
            }

            counter++;
            std::this_thread::sleep_for(std::chrono::seconds(1));
        }

        std::cout << "\n[Sender] Stopping...\n";
        close(fd);
        std::cout << "[Sender] Closed.\n";
        return 0;
    }
    ```

    ```bash
    g++ -o rs485_sender rs485_sender.cpp
    ./rs485_sender
    ```

    **Receiver:** [`rs485_receiver.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/rs485_receiver.cpp)

    ```cpp
    #include <iostream>
    #include <cstring>
    #include <thread>
    #include <chrono>
    #include <csignal>
    #include <fcntl.h>
    #include <unistd.h>
    #include <termios.h>

    volatile std::sig_atomic_t running = 1;

    void signal_handler(int) {
        running = 0;
    }

    bool configure_serial_port(int fd) {
        struct termios tty;
        if (tcgetattr(fd, &tty) != 0) {
            perror("[Receiver] tcgetattr");
            return false;
        }

        cfsetospeed(&tty, B9600);
        cfsetispeed(&tty, B9600);

        tty.c_cflag = (tty.c_cflag & ~CSIZE) | CS8;
        tty.c_iflag &= ~IGNBRK;
        tty.c_lflag = 0;
        tty.c_oflag = 0;
        tty.c_cc[VMIN]  = 0;
        tty.c_cc[VTIME] = 10;

        tty.c_iflag &= ~(IXON | IXOFF | IXANY);
        tty.c_cflag |= (CLOCAL | CREAD);
        tty.c_cflag &= ~(PARENB | PARODD);
        tty.c_cflag &= ~CSTOPB;
        tty.c_cflag &= ~CRTSCTS;

        if (tcsetattr(fd, TCSANOW, &tty) != 0) {
            perror("[Receiver] tcsetattr");
            return false;
        }

        return true;
    }

    int main(int argc, char** argv) {
        signal(SIGINT, signal_handler);

        const char* device = argc > 1 ? argv[1] : "/dev/ttyTHS1";
        std::cout << "[Receiver] Opening serial port: " << device << std::endl;

        int fd = open(device, O_RDWR | O_NOCTTY | O_SYNC);
        if (fd < 0) {
            perror("[Receiver] open");
            return 1;
        }

        if (!configure_serial_port(fd)) {
            close(fd);
            return 1;
        }

        std::cout << "[Receiver] Serial port ready. Press Ctrl+C to stop.\n";

        uint8_t buffer[2];
        while (running) {
            ssize_t bytes_read = read(fd, buffer, sizeof(buffer));
            if (bytes_read > 0) {
                std::cout << "[Receiver] Received: ";
                for (ssize_t i = 0; i < bytes_read; ++i) {
                    std::cout << static_cast<int>(buffer[i]) << " ";
                }
                std::cout << std::endl;
            } else {
                std::cout << "[Receiver] No data received.\n";
            }

            std::this_thread::sleep_for(std::chrono::seconds(1));
        }

        std::cout << "\n[Receiver] Stopping...\n";
        close(fd);
        std::cout << "[Receiver] Closed.\n";
        return 0;
    }
    ```

    ```bash
    g++ -o rs485_receiver rs485_receiver.cpp
    ./rs485_receiver
    ```
  </TabItem>
</Tabs>

## Troubleshooting

- **No data is being sent or received**: Check the wiring and termination resistors. Check the user permissions and serial port parameters such as baud rate, etc.


# --- eth.mdx ---

---
description: Onboard 1GbE Ethernet over an M12 X-coded connector.
---
# Ethernet

import amp_lan from './images/AutomatePro-LAN.png'
import m12x from './images/M12x.png'

## Hardware
AutomatePro includes a 1GbE Ethernet port onboard, accessible through an M12x connector. Ethernet cables for the M12x are available [here](/automatepro/category/cables--connectors).

### Connector Location
<img src={amp_lan} style={{width: '50%'}}/>

### Ethernet Specifications
| Parameter        | Value          |
|------------------|----------------|
| Supported Speed  | 10/100/1000 Mbps |
| Connector        | M12x - IP67    |
| PoE              | No             |

### M12x Connector Pinout
<div style={{ columnCount: 2, columnGap: '10px' }}>
  <p>
    <strong></strong>
    | Pin Number | LAN Signal |
    |------------|------------|
    | 1          | MDI0+      |
    | 2          | MDI0-      |
    | 3          | MDI1+      |
    | 4          | MDI1-      |
    | 5          | MDI3+      |
    | 6          | MDI3-      |
    | 7          | MDI2-      |
    | 8          | MDI2+      |



    <strong></strong><br />
    <br />
    <br />
    <br />
    <br />
    <br />
    <img src={m12x} style={{width: '40%'}}/>

  </p>
</div>


# --- 5g.mdx ---

---
description: Optional 5G cellular connectivity over FAKRA D antennas.
---
# 5G
## Hardware
AutomatePro has optional 5G connectivity. To use it, connect an external antenna to the highlighted FAKRA D-coded (Claret Violet) connectors shown below.
### Connector Location
![AutomatePro 5G connector location](images/AutomatePro-5G.png)

### 5G Specifications
AutomatePro ships with the Quectel RM520N-GL 5G module as standard. For applications that require a module from a non-Chinese manufacturer, the [Telit Cinterion FN990A40](#telit-cinterion-fn990a40-option) is available as an option.

| Parameter               | Value                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------|
| Transceiver             | RM520N-GL                                                                                       |
| Max upload data rates   | 550 Mbps (NSA) or 900 Mbps (SA)                                                                 |
| Max download data rates | 3.4 Gbps (NSA) or 2.4 Gbps (SA)                                                                 |
| Frequency               | sub-6 GHz                                                                                       |
| Protocol                | 5G, LTE, WCDMA                                                                                  |
| Coverage                | Worldwide 5G and LTE-A coverage                                                                 |
| NSA Bands               | n1/n2/n3/n5/n7/n8/n12/n14/n20/n25/n28<br />/n30/n38/n40/n41/n48/n66/n71/n77/n78/n79             |
| SA Bands                | n1/n2/n3/n5/n7/n8/n12/n13/n14/n18/n20/n25/n26/n28/n29<br />/n30/n38/n40/n41/n48/n66/n70/n71/n75/n76/n77/n78/n79 |

:::note
The maximum upload and download rates are based on the manufacturer’s specifications for the 5G device. Actual performance may vary depending on the antenna used and the location of the device.
:::

### Telit Cinterion FN990A40 (Option)
The Telit Cinterion FN990A40 is a 5G sub-6 GHz M.2 module based on the Qualcomm Snapdragon X65, and can be fitted in place of the standard RM520N-GL. It uses the same antenna connectors.

| Parameter               | Value                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------|
| Transceiver             | FN990A40                                                                                        |
| Max upload data rates   | 550 Mbps (NSA) or 900 Mbps (SA)                                                                 |
| Max download data rates | 4.9 Gbps (NSA) or 4.1 Gbps (SA)                                                                 |
| Frequency               | sub-6 GHz                                                                                       |
| Protocol                | 5G, LTE, WCDMA                                                                                  |
| Coverage                | Worldwide 5G and LTE coverage                                                                   |
| 5G Bands                | n1/n2/n3/n5/n7/n8/n12/n13/n14/n18/n20/n25/n26/n28/n29<br />/n30/n38/n40/n41/n48/n66/n71/n75/n76/n77/n78/n79 |

For more information, refer to the [Telit Cinterion FN990Axx Product Brief](https://www.telit.com/wp-content/uploads/2025/01/TC_FN990Axx_Product_Brief.pdf).

The configuration and troubleshooting steps on this page are written for the standard RM520N-GL. If your AutomatePro is fitted with the FN990A40, contact Lemvos for the matching configuration.

### External Antenna
The AutomatePro system is compatible with a variety of antennas. More information on compatible antennas can be found [here](/automatepro/category/antennas).

### SIM Card
For devices shipped without a SIM card, you can add one as follows:

#### Installing or Removing the SIM Card

import AMP_SIM_INSTALL from './images/AMP-100-AMP-ASSY-REV-A-SIM.PNG'

<div style={{ display: 'flex', justifyContent: 'center', alignItems: 'center' }}>
  <img src={AMP_SIM_INSTALL} alt="AutomatePro SIM card installation" style={{ width: '100%' }} />
</div>

1. Ensure the device is powered off and disconnect any external connectors. This operation is easiest on a bench with AutomatePro unsecured.
2. Loosen and remove the eight M4x16 socket head cap screws (1).
3. Carefully lift the casing off from the heat sink (2).
4. Using tweezers, carefully install the Nano SIM. To remove it, push the SIM card inward until it ejects.
5. Check the heat sink (4) for sufficient thermal paste.
6. Verify that the O-ring (3) is correctly installed and seated.
7. Reposition the casing onto the heat sink (2) and tighten the eight M4 cap screws in a cross-star pattern. Do not over-torque the screws.




## Configuration

{/* ### eSIM To be added once we have a good solution
*/}

ModemManager and NetworkManager run the cellular connection. ModemManager detects the 5G module and keeps it registered on the network, and NetworkManager starts the connection `wwan` automatically when ModemManager reports the module. The cellular network interface is `wwan0`.

Cellular is the backup uplink. NetworkManager checks every link for internet access every 60 s and moves a link without internet behind the others. The `wwan` connection has the route metric `1000`, above those of Ethernet and Wi-Fi, so traffic leaves over cellular only while neither Ethernet nor Wi-Fi reaches the internet. While Ethernet or Wi-Fi reaches the internet, IPv6 internet traffic does not use cellular.

### APN

The `wwan` connection requests no APN, so the network assigns its default. If your operator requires an APN, set it on the connection, set the same APN as the module's initial EPS bearer, and reconnect:

```bash
sudo nmcli connection modify wwan gsm.apn <apn>
sudo mmcli -m any --3gpp-set-initial-eps-bearer-settings="apn=<apn>,ip-type=ipv4v6"
sudo nmcli connection up wwan
```

Replace `<apn>` with the APN of your operator. Setting the initial EPS bearer restarts the radio, so cellular drops while it runs.

For example, for a SIM whose operator uses the APN `internet.v6.telekom` with IPv4 and IPv6:

```bash
sudo nmcli connection modify wwan gsm.apn internet.v6.telekom
sudo mmcli -m any --3gpp-set-initial-eps-bearer-settings="apn=internet.v6.telekom,ip-type=ipv4v6"
sudo nmcli connection up wwan
```

Show the APN and IP type of the initial EPS bearer the module attaches with:

```bash
mmcli -m any | grep -i 'initial bearer'
```

| Operator requirement | Setting |
|----------------------|---------|
| IPv4 only | `sudo nmcli connection modify wwan ipv6.method disabled`, and `ip-type=ipv4` in the initial EPS bearer command |
| APN with a login | `sudo nmcli connection modify wwan gsm.username <user> gsm.password <password>` |

NetworkManager saves the changed connection in `/etc/NetworkManager/system-connections/wwan.nmconnection`, which package upgrades keep.

### SIM

Show the state of the module and its SIM:

```bash
mmcli -m any
```

A SIM that waits for its PIN shows `state: locked` and `lock: sim-pin`.

Store the PIN in the connection, so that NetworkManager unlocks the SIM at every start:

```bash
sudo nmcli connection modify wwan gsm.pin <pin>
sudo nmcli connection up wwan
```

Replace `<pin>` with the SIM PIN.

To remove the PIN lock from the SIM:

```bash
sudo mmcli -i any --pin=<pin> --disable-pin
```

### Switch Cellular Off or On

Switch the cellular radio off:

```bash
sudo nmcli radio wwan off
```

NetworkManager keeps the radio off across reboots. Switch it on again:

```bash
sudo nmcli radio wwan on
```

Do not run `mmcli --disable`: NetworkManager takes it as a user disconnect and does not enable the module again.

### Cellular Watchdog

The `automatepro-installer-connectivity` package also installs a watchdog for the cellular link, which is off by default. While the `wwan` connection has no internet, the watchdog reconnects it, switches the radio off and on, and then resets and power-cycles the module. It reboots the device only when `REBOOT_ENABLED=true` is set in `/etc/opt/automatepro/connectivity-watchdog.conf`. Enable it:

```bash
sudo systemctl enable --now automatepro-connectivity-watchdog.timer
```

## Troubleshooting

If you encounter issues connecting to 5G, try the following steps:

### Check the Module

List the module that ModemManager detects:

```bash
mmcli -L
```

If no module is listed, restart ModemManager:

```bash
sudo systemctl restart ModemManager.service
```

Show the state, the network registration, and the signal quality (0-100%) of the module:

```bash
mmcli -m any
```

### Check the Connection

Show the state of the cellular connection:

```bash
nmcli -f GENERAL.STATE connection show wwan
```

`activated` means the connection is up. Start it again:

```bash
sudo nmcli connection up wwan
```

### AT Commands (Advanced)

:::warning[Important]
Be cautious when using AT commands. Incorrect AT commands can cause the module to malfunction.
For more information, refer to the [Quectel RG520N&RG525F&RG5x0F&RM5x0N Series AT Commands Manual](https://forums.quectel.com/uploads/short-url/x7O7XpZA1jJboG9xct7VxaeWLXx.pdf).
:::

ModemManager owns the AT ports of the module, so stop it before you open one. Stopping ModemManager drops cellular and any SSH session over it, so connect over Ethernet or Wi-Fi first. If the cellular watchdog is enabled, stop its timer and its service too, because the watchdog restarts ModemManager, and later power-cycles the module, while no module is listed:

```bash
sudo systemctl stop automatepro-connectivity-watchdog.timer automatepro-connectivity-watchdog.service
sudo systemctl stop ModemManager.service
```

Open a serial terminal on the AT interface of the module:

```bash
sudo minicom -D /dev/ttyUSB3
```

Check the SIM status:

```text
AT+CPIN?
```

Output:

```text
+CPIN: READY

OK
```

Check the signal strength:

```text
AT+CSQ
```

Output:

```text
+CSQ: <RSSI>,<ber>

OK
```

| RSSI | dBm Level | Signal Quality  |
|------|-----------------|--------|
| 0    | -113 dBm or less | ▃ (Poor)|
| 1    | -111 dBm | ▃ ▅ (Fair)|
| 2 - 30 | -109 dBm to -53 dBm | ▃ ▅ ▇ (Good)|
| 31   | -51 dBm or greater | ▃ ▅ ▇ ▉ (Excellent)|
| 99   | Not known or not detectable | Signal Fault: Check Antenna Connection |

Use AT commands only to read the state of the module. Change the SIM PIN and the connection with `nmcli` and `mmcli`, as in [SIM](#sim), so ModemManager and NetworkManager keep a matching state.

Exit minicom with Ctrl+A, then X, and start ModemManager again; NetworkManager reconnects `wwan` when ModemManager reports the module:

```bash
sudo systemctl start ModemManager.service
sudo systemctl start automatepro-connectivity-watchdog.timer
```

Start the watchdog timer again only if it was enabled before.

### Collect the Logs

If the problem persists, contact Lemvos and include the output of these commands:

```bash
sudo journalctl -u ModemManager -b
sudo journalctl -u NetworkManager -b
sudo journalctl -u automatepro-connectivity-watchdog.service -b
sudo journalctl -t automatepro-cellular-ipv6-policy -b
```


# --- can-bus.mdx ---

---
description: Integrated CAN FD bus with connector pinout and termination guidance.
---
# CAN Bus
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import breakoutboard from './images/BreakoutBoard-MISC.png'
import automatepro from './images/AutomatePro-CAN.png'

## Hardware
One CAN FD bus is integrated into AutomatePro with a max data rate of 8 Mbps.

### Connector Pinout
<Tabs>
  <TabItem value="Connector" label="Connector" default>

    <img src={automatepro} style={{width: '100%'}}/>

</TabItem>
  <TabItem value="Development Breakout Board" label="Development Breakout Board">

    <img src={breakoutboard} style={{width: '100%'}}/>

  </TabItem>
</Tabs>


### CAN Specifications

| Parameter                                | Value          |
|------------------------------------------|----------------|
| Transceiver                              | TCAN3413DDFR   |
| CAN FD                                   | Yes            |
| Max data rate                            | 8 Mbps         |
| Integrated 120 Ω termination resistor    | Yes            |
| CAN H and L input protection            | < ±58V         |


## Software
`automatepro-can0.service` brings `can0` up when the device appears, at 500 kbps with a transmit queue of 1000 frames by default. To change these, set `CAN0_BITRATE` and `CAN0_TXQUEUELEN` in `/etc/opt/automatepro/automatepro.conf` and restart the service; see [Software Management](/automatepro/manual/misc/software-services). `CAN0_RESTART_MS` sets the delay in milliseconds before the controller restarts itself after bus-off; the default `0` leaves it stopped until the interface is restarted.

To set the interface properties by hand, stop the service first. The kernel refuses bit timing while `can0` is up, and stopping the service takes `can0` down. For instance, to set a bus bit rate of 500 kbps with bus error reporting:
```bash
sudo systemctl stop automatepro-can0.service
sudo ip link set can0 up type can bitrate 500000 berr-reporting on
```
Start the service again to apply the bit rate, restart delay, and transmit queue length from `automatepro.conf`:
```bash
sudo systemctl start automatepro-can0.service
```
Install CAN utilities for testing:
```bash
sudo apt-get install can-utils
```

This command transfers a packet to can0 with CAN ID 123 and data 'abcdabcd':
```bash
cansend can0 123#abcdabcd
```
This command receives packets from any CAN node connected to the bus:
```bash
candump -x any
```
For more information about the use of `cansend`, enter this command:
```bash
cansend --help
```
You can use other tools, such as `cangen`, for different filtering options.

## Example

This example sends a frame with CAN ID `0x123` and a two-byte counter every second with `can_sender` and prints each frame `can_receiver` reads.
The programs are in the `misc` folder of the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run them](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/README.md#can).
Each program takes the interface as its only argument: `can0` on AutomatePro, or a virtual `vcan0` interface to test without a bus.
Run the receiver and the sender in separate terminals.
The Python programs need `python-can`.

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Sender:** [`can_sender.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/can_sender.py)

    ```python
    import can
    import sys
    import time
    import signal

    running = True


    def signal_handler(sig, frame):
        global running
        running = False
        print("\n[Sender] Stopping...")


    signal.signal(signal.SIGINT, signal_handler)


    def main():
        if len(sys.argv) < 2:
            print("Usage: python3 can_sender.py <interface>\nExample: python3 can_sender.py vcan0")
            sys.exit(1)

        interface = sys.argv[1]
        print(f"[Sender] Using interface: {interface}")

        try:
            bus = can.interface.Bus(channel=interface, interface='socketcan')
        except OSError as e:
            print(f"[Sender] Failed to connect to interface {interface}: {e}")
            sys.exit(1)

        counter = 0

        while running:
            data = [counter & 0xFF, (counter >> 8) & 0xFF]
            msg = can.Message(arbitration_id=0x123, data=data, is_extended_id=False)

            try:
                bus.send(msg)
                print(f"[Sender] Sent ID 0x{msg.arbitration_id:X} "
                      f"Data: {' '.join(str(b) for b in msg.data)}")
            except can.CanError as e:
                print(f"[Sender] Send failed: {e}")

            counter += 1
            time.sleep(1)

        bus.shutdown()
        print("[Sender] Closed.")


    if __name__ == "__main__":
        main()
    ```

    ```bash
    python3 can_sender.py can0
    ```

    **Receiver:** [`can_receiver.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/can_receiver.py)

    ```python
    import can
    import sys
    import signal

    running = True


    def signal_handler(sig, frame):
        global running
        running = False
        print("\n[Receiver] Stopping...")


    signal.signal(signal.SIGINT, signal_handler)


    def main():
        if len(sys.argv) < 2:
            print("Usage: python3 can_receiver.py <interface>\nExample: python3 can_receiver.py vcan0")
            sys.exit(1)

        interface = sys.argv[1]
        print(f"[Receiver] Listening on interface: {interface}")

        try:
            bus = can.interface.Bus(channel=interface, interface='socketcan')
        except OSError as e:
            print(f"[Receiver] Failed to connect to interface {interface}: {e}")
            sys.exit(1)

        while running:
            try:
                msg = bus.recv(timeout=1.0)
                if msg:
                    print(f"[Receiver] Received ID 0x{msg.arbitration_id:X} "
                          f"Data: {' '.join(str(b) for b in msg.data)}")
            except can.CanError as e:
                print(f"[Receiver] Receive failed: {e}")

        bus.shutdown()
        print("[Receiver] Closed.")


    if __name__ == "__main__":
        main()
    ```

    ```bash
    python3 can_receiver.py can0
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Sender:** [`can_sender.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/can_sender.cpp)

    ```cpp
    #include <iostream>
    #include <cstring>
    #include <thread>
    #include <chrono>
    #include <csignal>
    #include <cstdlib>
    #include <net/if.h>
    #include <sys/ioctl.h>
    #include <sys/socket.h>
    #include <linux/can.h>
    #include <linux/can/raw.h>
    #include <unistd.h>

    volatile std::sig_atomic_t running = 1;

    void signal_handler(int) {
        running = 0;
    }

    int main(int argc, char** argv) {
        if (argc < 2) {
            std::cerr << "Usage: ./can_sender <interface>\nExample: ./can_sender vcan0\n";
            return 1;
        }

        signal(SIGINT, signal_handler);

        std::string ifname = argv[1];

        int sock = socket(PF_CAN, SOCK_RAW, CAN_RAW);
        if (sock < 0) {
            perror("Sender socket");
            return 1;
        }

        int loopback = 1;
        setsockopt(sock, SOL_CAN_RAW, CAN_RAW_LOOPBACK, &loopback, sizeof(loopback));

        struct ifreq ifr {};
        std::strncpy(ifr.ifr_name, ifname.c_str(), IFNAMSIZ - 1);
        if (ioctl(sock, SIOCGIFINDEX, &ifr) < 0) {
            perror("SIOCGIFINDEX");
            return 1;
        }

        struct sockaddr_can addr {};
        addr.can_family = AF_CAN;
        addr.can_ifindex = ifr.ifr_ifindex;
        if (bind(sock, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
            perror("Bind");
            return 1;
        }

        std::cout << "[Sender] Sending on interface: " << ifname << ". Press Ctrl+C to stop.\n";

        int counter = 0;
        while (running) {
            struct can_frame frame {};
            frame.can_id = 0x123;
            frame.can_dlc = 2;
            frame.data[0] = counter & 0xFF;
            frame.data[1] = (counter >> 8) & 0xFF;

            int bytes_sent = write(sock, &frame, sizeof(frame));
            if (bytes_sent == sizeof(frame)) {
                std::cout << "[Sender] Sent ID 0x" << std::hex << frame.can_id
                          << " Data: " << std::dec << static_cast<int>(frame.data[0])
                          << " " << static_cast<int>(frame.data[1]) << std::endl;
            } else {
                perror("[Sender] Write error");
            }

            ++counter;
            std::this_thread::sleep_for(std::chrono::seconds(1));
        }

        close(sock);
        std::cout << "[Sender] Closed.\n";
        return 0;
    }
    ```

    ```bash
    g++ -o can_sender can_sender.cpp
    ./can_sender can0
    ```

    **Receiver:** [`can_receiver.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/misc/can_receiver.cpp)

    ```cpp
    #include <iostream>
    #include <cstring>
    #include <thread>
    #include <csignal>
    #include <cstdlib>
    #include <net/if.h>
    #include <sys/ioctl.h>
    #include <sys/socket.h>
    #include <linux/can.h>
    #include <linux/can/raw.h>
    #include <unistd.h>
    #include <sys/select.h>

    volatile std::sig_atomic_t running = 1;

    void signal_handler(int) {
        running = 0;
    }

    int main(int argc, char** argv) {
        if (argc < 2) {
            std::cerr << "Usage: ./can_receiver <interface>\nExample: ./can_receiver vcan0\n";
            return 1;
        }

        signal(SIGINT, signal_handler);

        std::string ifname = argv[1];

        int sock = socket(PF_CAN, SOCK_RAW, CAN_RAW);
        if (sock < 0) {
            perror("Receiver socket");
            return 1;
        }

        int loopback = 1;
        setsockopt(sock, SOL_CAN_RAW, CAN_RAW_LOOPBACK, &loopback, sizeof(loopback));

        struct ifreq ifr {};
        std::strncpy(ifr.ifr_name, ifname.c_str(), IFNAMSIZ - 1);
        if (ioctl(sock, SIOCGIFINDEX, &ifr) < 0) {
            perror("SIOCGIFINDEX");
            return 1;
        }

        struct sockaddr_can addr {};
        addr.can_family = AF_CAN;
        addr.can_ifindex = ifr.ifr_ifindex;
        if (bind(sock, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
            perror("Bind");
            return 1;
        }

        std::cout << "[Receiver] Listening on interface: " << ifname << ". Press Ctrl+C to stop.\n";

        struct can_frame frame;
        fd_set read_fds;
        struct timeval timeout;

        while (running) {
            FD_ZERO(&read_fds);
            FD_SET(sock, &read_fds);
            timeout.tv_sec = 1;
            timeout.tv_usec = 0;

            int ret = select(sock + 1, &read_fds, nullptr, nullptr, &timeout);
            if (ret > 0 && FD_ISSET(sock, &read_fds)) {
                int nbytes = read(sock, &frame, sizeof(frame));
                if (nbytes > 0) {
                    std::cout << "[Receiver] Received ID 0x" << std::hex << frame.can_id << " Data: ";
                    for (int i = 0; i < frame.can_dlc; ++i)
                        std::cout << std::dec << static_cast<int>(frame.data[i]) << " ";
                    std::cout << std::dec << std::endl;
                } else {
                    perror("[Receiver] Read error");
                }
            }
        }

        close(sock);
        std::cout << "[Receiver] Closed.\n";
        return 0;
    }
    ```

    ```bash
    g++ -o can_receiver can_receiver.cpp
    ./can_receiver can0
    ```
  </TabItem>
</Tabs>

## Troubleshooting

### Loopback test
You can perform a loopback test to determine whether the controller is working.

Ensure the CAN drivers are loaded. To check whether the drivers are loaded, use the following command:

```bash
lsmod | grep mttcan
```

If the drivers are not loaded, enter this command:

```bash
sudo modprobe mttcan
```

To perform a loopback test, stop the service, which takes `can0` down, and run the following commands:
```bash
sudo systemctl stop automatepro-can0.service
sudo ip link set can0 type can bitrate 500000 loopback on
sudo ip link set can0 up
candump can0 &
cansend can0 123#abcdabcd
```
If the loopback test is successful, the last command displays this:

```bash
can0 123 [4] AB CD AB CD
can0 123 [4] AB CD AB CD
```
The service does not change the loopback mode, so turn loopback off before you start it again:
```bash
sudo ip link set can0 down
sudo ip link set can0 type can loopback off
sudo systemctl start automatepro-can0.service
```
### Other Methods
Additional debugging techniques to consider:

1. If a loopback test shows that the controller is working correctly and you still cannot send or receive packets, try reconnecting the transceiver and confirm that the connections are correct.

2. Check if the `mttcan` driver is loaded.

3. Connect an oscilloscope to analyze the bus signal integrity and verify proper operation.

4. If the device logs a `No buffer space available` message during send, enter this command to use the polling mechanism:
    ```bash
    cangen -L 8 can0 -p 1000
    ```


# --- usb-type-c.mdx ---

---
description: USB Type-C with DisplayPort ALT mode and device reflashing.
---
# USB Type-C

import amp_usb from './images/AutomatePro-USB.png'
import m12x from './images/M12x.png'

## Hardware
AutomatePro features a USB Type-C connector with Alt Mode, enabling it to function as a DisplayPort for connecting external screens.
Mating cables can be [found here](/automatepro/category/cables--connectors).

In addition to connecting to peripheral systems and transferring large amounts of data, the USB-C connector can also be used for reflashing the AutomatePro.

### Connector Location
<img src={amp_usb} style={{width: '70%'}}/>

### USB Specifications
| Parameter        | Value                              |
|------------------|------------------------------------|
| Transceiver      | TUSB546-DCI                        |
| USB Version      | 3.1 Gen 1                          |
| Max data rate    | 5 Gbps                             |
| Alternative Mode | Yes - can be used as a DisplayPort |
| Connector        | M12 USB-C - IP67                   |




# --- wifi.mdx ---

---
description: Wi-Fi and Bluetooth over FAKRA I antennas.
---
# Wi-Fi & Bluetooth
import amp_wifi from './images/AutomatePro-WIFI.png'

## Hardware
To use Wi-Fi/Bluetooth, connect two external antennas to the highlighted FAKRA I-coded (Beige) connectors shown below.

### Connector Location
 <img src={amp_wifi} style={{width: '70%'}}/>

### Wi-Fi & Bluetooth Specifications
| Parameter          | Value                                              |
|--------------------|----------------------------------------------------|
| Transceiver        | AW-CB375NF                                         |
| Frequencies        | 2.4 GHz and 5 GHz                                  |
| Max data rate      | 300 Mbps (@ 2.4 GHz) and 867 Mbps (@ 5 GHz)        |
| WLAN Standard      | IEEE 802.11 a/b/g/n/ac MIMO                        |
| Bluetooth Standard | BT 5.0 standard & compatible with Bluetooth 2.1+EDR|


## Configuration

The Wi-Fi connection can be configured using either NMCLI (NetworkManager Command Line Interface) or Remote Desktop.

### Using NMCLI

1. Open a terminal (using SSH or serial) on the AutomatePro device.
2. List the available Wi-Fi networks to ensure the desired network is available:
   ```bash
   sudo nmcli dev wifi list
   ```
3. Connect to your desired Wi-Fi network:
   ```bash
   sudo nmcli dev wifi connect "YOUR_SSID" password "YOUR_PASSWORD"
   ```
4. Verify the connection:
   ```bash
   nmcli dev status
   ```
   Ensure that the Wi-Fi device shows as connected.
   ```bash
   DEVICE         TYPE      STATE         CONNECTION
   wlP1p1s0       wifi      connected     `your_wifi_network`
   ```
## Troubleshooting
If you encounter issues connecting to Wi-Fi, try the following steps:

- Ensure that the antennas are securely connected to the FAKRA connectors.
- Verify that the Wi-Fi network credentials (SSID and password) are correct.
- If the issue persists, restart the NetworkManager service and try connecting again.
   ```bash
   sudo systemctl restart NetworkManager
   ```

If the problem persists, please contact support for further assistance. When contacting support, include the output of the following command:
   ```bash
   sudo journalctl -u NetworkManager
   ```




# --- gmsl2-camera.mdx ---

---
description: Onboard GMSL2 camera inputs and configuration.
---
# GMSL2 Camera

## Hardware

AutomatePro can be ordered with 0, 2, or 4 GMSL2 (Gigabit Multimedia Serial Link) camera inputs. GMSL2 is a high-speed, low-latency camera link commonly used in automotive applications. It supports cable lengths up to 15 m and Power over Coax (PoC). AutomatePro can supply up to 12 W total to downstream GMSL2 cameras.

Recommended cameras are listed in the [camera accessories](/automatepro/category/cameras). The number of populated FAKRA Z connectors depends on the ordered device configuration. The AutomatePro software supports up to four cameras, `cam1` to `cam4`. A two-camera board has `cam1` and `cam2`; `cam3` and `cam4` exist only on a four-camera board.

![GMSL2 camera connectors](images/AutomatePro_GMSL.png)

### Onboard GMSL2 Specifications

| Parameter | Value |
|-----------|-------|
| Onboard IC | MAX9296AGT (two-camera board)<br/>MAX96712 (four-camera board) |
| Standard | GMSL2 |
| Max cable length | 15 m |
| Max data rate | 4.5 Gbps |
| PoC voltage | 12 VDC |
| FAKRA type | Type Z (Water Blue) |
| Max power | 12 W total |

## ROS API

#### Nodes: `automatepro_cam1_node`, `automatepro_cam2_node`, `automatepro_cam3_node`, `automatepro_cam4_node`

### Publishers

Replace `<camera_name>` with the configured camera name, usually `cam1` to `cam4`.

| Topic | Type | Description |
|-------|------|-------------|
| `/camera/<camera_name>/image_raw` | [`sensor_msgs/msg/Image`](https://docs.ros2.org/latest/api/sensor_msgs/msg/Image.html) | Raw camera frames in the encoding set by `raw.encoding`. Published only when `raw.enable` is `true`; the packaged file sets `false`. |
| `/camera/<camera_name>/camera_info` | [`sensor_msgs/msg/CameraInfo`](https://docs.ros2.org/latest/api/sensor_msgs/msg/CameraInfo.html) | Camera calibration and projection information. |
| `/camera/<camera_name>/h264/video` | [`foxglove_msgs/msg/CompressedVideo`](https://docs.foxglove.dev/docs/visualization/message-schemas/compressed-video) | H.264 compressed video frames. Published when `compression.enable` and `compression.publish` are `true`. |
| `/camera/<camera_name>/h264/calib` | [`foxglove_msgs/msg/CameraCalibration`](https://docs.foxglove.dev/docs/visualization/message-schemas/camera-calibration) | Calibration metadata for the compressed stream. |
| `/camera/<camera_name>/ipc/camera_info` | [`sensor_msgs/msg/CameraInfo`](https://docs.ros2.org/latest/api/sensor_msgs/msg/CameraInfo.html) | Calibration of the frames sent over IPC. Published only when `ipc.enable` is `true`. |
| `/diagnostics` | [`diagnostic_msgs/msg/DiagnosticArray`](https://docs.ros2.org/latest/api/diagnostic_msgs/msg/DiagnosticArray.html) | Camera state and reason, recovery attempts, and the rate of each output. |

## Verify Cameras

Run these checks from AutomatePro over SSH:

```bash
. /opt/automatepro/scripts/ros-env.sh && automatepro_source_ros
ros2 node list | grep automatepro_cam
ros2 topic list | grep '/camera/'
```

For a single-frame check:

```bash
ros2 topic echo /camera/cam1/camera_info --once
```

If camera compression is enabled, verify the H.264 stream:

```bash
ros2 topic hz /camera/cam1/h264/video
```

## Configuration

Each camera is exposed as a V4L2 device with a stable path, `/dev/automatepro/gmsl2-cam1` to `/dev/automatepro/gmsl2-cam4`, that follows the camera's port. The AutomatePro camera driver uses these devices through GStreamer and publishes ROS 2 image and compressed-video topics.

**Driver:** [automatepro_camera_driver](https://github.com/Lemvos/automatepro_camera_driver)<br/>
**Container:** [automatepro-core-driver](https://hub.docker.com/repository/docker/lemvos/automatepro_core_driver/general)

:::info
Runtime ROS configuration is stored in `/etc/opt/automatepro/ros`. Packaged defaults are stored in `/opt/automatepro/defconfig/ros`.
:::

Edit the camera parameter file:

```bash
sudo nano /etc/opt/automatepro/ros/camera_params.yaml
```

Important parameter groups:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `enable` | `true` | Not used by the AutomatePro services; `ROS_DRIVER_CAM_1` to `ROS_DRIVER_CAM_4` in `/etc/opt/automatepro/automatepro.conf` select the camera nodes. |
| `camera_name` | `cam1` to `cam4` | Name used in camera topic namespaces. |
| `frame_id` | `automatepro_cam1` to `automatepro_cam4` | Frame ID stamped on camera messages. |
| `resolution` | `[640, 512]` | ROS output resolution. |
| `scaling_filter` | `5-tap` | Filter used wherever a frame is resized: `nearest`, `bilinear`, `5-tap`, `10-tap`, `smart`, or `nicest`. |
| `rotation.angle_rad` | `0.0` | Turns the picture by this angle in radians, counter-clockwise on screen when positive. Whole quarter turns turn every output; other angles, within 45°, turn only the frames for H.264 and IPC. |
| `rotation.corners` | `crop` | For angles other than whole quarter turns: `crop` zooms to fill the frame, `black` keeps the whole picture. |
| `raw.enable` | `false` | Publishes `image_raw`. `camera_info` is published either way. |
| `raw.encoding` | `bgr8` | Encoding of `image_raw`: `bgr8`, `rgb8`, or `mono8`. |
| `image.qos_history_depth` | `1` | Queue depth for the `image_raw` and `camera_info` publishers. |
| `image.qos_reliability` | `reliable` | QoS reliability of `image_raw` and `camera_info`, either `reliable` or `best_effort`. |
| `image.qos_durability` | `volatile` | QoS durability of `image_raw` and `camera_info`, either `volatile` or `transient_local`. |
| `camera_info.*` | Zeros (uncalibrated) | Calibration values published on `camera_info`. |
| `compression.enable` | `true` | Enables H.264 output. |
| `compression.publish` | `true` | Publishes `h264/video` and `h264/calib`. When `false`, the stream is sent over RTP alone. |
| `compression.rectify` | `false` | Encodes rectified frames. `image_raw` and `camera_info` stay unrectified. |
| `compression.encoder` | `auto` | Selects the encoder: `auto` uses the NVIDIA hardware video encoder (NVENC) when available and falls back to CPU encoding, `nvenc` forces `nvv4l2h264enc` and fails to configure without it, and `x264` forces `x264enc`. |
| `compression.bitrate_kbps` | `2000` | Target bitrate in kbps. Set to `0` for automatic bitrate calculation. |
| `compression.bits_per_pixel` | `0.1` | Used for automatic bitrate calculation when `bitrate_kbps` is `0`. |
| `compression.keyframe_interval_frames` | `30` | Frames between H.264 keyframes. |
| `compression.resolution` | `[640, 512]` | Compressed stream resolution. |
| `compression.frame_rate_hz` | `30` | Compressed stream frame rate. |
| `compression.qos_*` | `1`, `best_effort`, `volatile` | QoS settings for the compressed-video publishers. |
| `compression.rtp.enable` | `false` | Sends the H.264 stream over RTP/UDP when enabled. |
| `compression.rtp.ip` | `127.0.0.1` | RTP destination IP address. |
| `compression.rtp.port` | `5000` to `5003` | RTP destination UDP port, one per camera (`5000` for `cam1`). |
| `ipc.enable` | `false` | Sends NV12 frames to a local consumer over `nvunixfd`. |
| `ipc.rectify` | `false` | Sends rectified frames, made from `camera_info`, which must be this camera's calibration. |
| `ipc.socket_path` | `/run/automatepro/camera/cam1.sock` to `cam4.sock` | Unix socket of the IPC frames. The socket's directory must exist. |
| `supervisor.stall_timeout_s` | `2.0` | Time in seconds without a filled frame before the camera counts as stalled. |
| `supervisor.cycle_time_s` | `0.5` | Interval in seconds at which the supervisor checks the camera. |
| `recovery.healthy_reset_s` | `300` | Seconds of streaming without a stall that restore the recovery attempts. |
| `recovery.max_total_attempts` | `5` | Recovery attempts before the camera node gives up. `0` means unlimited. |
| `recovery.retry_delay_s` | `5` | Seconds between recovery attempts; the first attempt is immediate. |
| `logging.throttle_s` | `10.0` | Throttle period in seconds of repetitive warnings and errors. |
| `logging.gstreamer_debug` | empty | GStreamer debug thresholds in `GST_DEBUG` syntax, for example `"2"`. Empty leaves them untouched. |
| `publish_rate_hz` | `0.0` | Rate limit in Hz of `image_raw` and `camera_info`. `0.0` publishes every frame; H.264 output rate is controlled by `compression.frame_rate_hz`. |
| `sensor.device` | `/dev/automatepro/gmsl2-cam1` to `/dev/automatepro/gmsl2-cam4` | V4L2 device. Normally fixed by hardware. |
| `sensor.resolution` | `[1920, 1536]` | Sensor capture resolution. Normally fixed by hardware. |
| `sensor.frame_rate_hz` | `30` | Sensor capture frame rate. |
| `sensor.format` | `UYVY` | Sensor pixel format. Normally fixed by hardware. |
| `sensor.presence_check.enable` | `true` | Opens the capture device only while the camera's GMSL2 link reports it set up. |
| `sensor.presence_check.timeout_s` | `2.0` | Time in seconds for which a link that is still coming up is read again before the camera counts as absent. |
| `sensor.presence_check.link_state_file` | empty | The camera's `gmsl_link_state` file. Empty finds it from `sensor.device`. |

### Default Config

The default file includes one block for each of the four camera nodes, named with the node's full name, such as `/automatepro_cam1_node`. The most commonly edited values are shown below:

```yaml
/automatepro_cam1_node:
  ros__parameters:
    enable: true
    camera_name: "cam1"
    frame_id: "automatepro_cam1"
    resolution: [640, 512]

    camera_info:
      distortion_model: "plumb_bob"
      d: [0.0, 0.0, 0.0, 0.0, 0.0]
      k: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
      r: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
      p: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]

    raw:
      enable: false
      encoding: "bgr8"

    compression:
      enable: true
      encoder: "auto"
      bitrate_kbps: 2000
      bits_per_pixel: 0.1
      keyframe_interval_frames: 30
      resolution: [640, 512]
      frame_rate_hz: 30

      rtp:
        enable: false
        ip: "127.0.0.1"
        port: 5000

    supervisor:
      stall_timeout_s: 2.0
      cycle_time_s: 0.5

    recovery:
      healthy_reset_s: 300
      max_total_attempts: 5
      retry_delay_s: 5

    publish_rate_hz: 0.0

    # Do not change the sensor block unless Lemvos support instructs you to.
    sensor:
      device: "/dev/automatepro/gmsl2-cam1"
      resolution: [1920, 1536]
      frame_rate_hz: 30
      format: "UYVY"

/automatepro_cam2_node:
  ros__parameters:
    enable: true
    camera_name: "cam2"
    frame_id: "automatepro_cam2"
    resolution: [640, 512]

    # Same structure as cam1. Defaults use /dev/automatepro/gmsl2-cam2 and RTP port 5001.
    sensor:
      device: "/dev/automatepro/gmsl2-cam2"
      resolution: [1920, 1536]
      frame_rate_hz: 30
      format: "UYVY"
```

:::warning[Important]
Restart `automatepro-core-driver` after changing the configuration. Configuration values are loaded when the driver container starts and are only applied after the service restarts.

```bash
sudo systemctl restart automatepro-core-driver
```
:::

### Frame Sync on the Four-Camera Board

The four-camera board can start every camera's frames from one 30 Hz frame-sync pulse. The boot setting is the `frame_sync` value on the `options max96712` line of `/etc/modprobe.d/automatepro-gmsl2.conf`: `0`, the default, leaves each camera on its own timing, and `1` runs the deserializer's frame-sync generator and passes the pulse to every camera. The two-camera board ignores the setting. Edit the value, then reboot:

```bash
sudo nano /etc/modprobe.d/automatepro-gmsl2.conf
sudo reboot
```

To switch frame sync without a reboot, write `1` (on) or `0` (off) to `/sys/bus/i2c/devices/2-0029/frame_sync`, the deserializer's frame-sync file, which only the four-camera board has. Any user can read the file, and only root can write it:

```bash
cat /sys/bus/i2c/devices/2-0029/frame_sync
echo 1 | sudo tee /sys/bus/i2c/devices/2-0029/frame_sync
```

The file reads `1` while frame sync is on and `0` while it is off. After a change, the kernel log (`sudo journalctl -k`) shows `frame sync on by request` or `frame sync off by request`. The switch lasts until the next boot, which takes the value of `/etc/modprobe.d/automatepro-gmsl2.conf` again.

A switch never interrupts a stream. A camera that is not streaming follows it at once. A streaming camera keeps its timing until its stream stops and follows the new setting from its next stream start. To move a streaming camera over at once, reset it, for example with `sudo gmsl2-reset cam2`; its camera node then restarts its pipeline. After a switch to `0`, the pulse keeps running until the last camera streaming on it has stopped. A camera set up later, after it is plugged in again or reset, follows the setting in force. If the write fails with `Input/output error`, the deserializer or a camera did not take the setting; the file keeps the new value, and writing the same value again retries the change.

:::warning[Important]
On a unit that switches frame sync without a reboot, leave the V4L2 control `trig_mode` of every camera at its default. A camera set to trigger mode 2 (external trigger) follows the pulse from each of its stream starts, whatever the setting, and a switch to `0` while it streams can stop the pulse under it and freeze its stream.
:::

## Enable or Disable Camera Drivers

To disable the AutomatePro camera driver and use a different V4L2, OpenCV, GStreamer, or custom camera stack, edit `/etc/opt/automatepro/automatepro.conf`:

```bash
sudo nano /etc/opt/automatepro/automatepro.conf
```

Set the relevant flags to `0`:

```text
ROS_DRIVER_CAM_1=0
ROS_DRIVER_CAM_2=0
```

`ROS_DRIVER_CAM_3` and `ROS_DRIVER_CAM_4` apply only on a four-camera board.

Apply the change:

```bash
sudo systemctl restart automatepro-core-driver
```

Now you can use the cameras through `/dev/automatepro/gmsl2-cam1` to `/dev/automatepro/gmsl2-cam4` with any standard V4L2 driver, OpenCV, GStreamer, or another camera driver. For more details on hardware acceleration and GStreamer, see the NVIDIA Jetson [multimedia documentation](https://docs.nvidia.com/jetson/archives/r36.5/DeveloperGuide/SD/Multimedia.html).

## Troubleshooting

### Camera Topics Are Missing

1. Check whether the camera driver is enabled:

   ```bash
   grep ROS_DRIVER_CAM /etc/opt/automatepro/automatepro.conf
   ```

2. Check the service:

   ```bash
   systemctl status automatepro-core-driver
   ```

3. Check the link state of each camera:

   ```bash
   grep -H . /sys/bus/i2c/devices/*/gmsl_link_state
   ```

   `ready` and `streaming` mean the camera is set up; `empty` means no camera is connected on that link; `locked` means a camera was found and is being set up; `fault` and `unsupported` mean the camera could not be set up.

4. Inspect recent logs:

   ```bash
   sudo journalctl -u automatepro-core-driver -n 100 --no-pager
   ```

### Restart Camera Hardware

If the camera hardware needs to be reinitialized, reset the cameras. Nothing needs to be stopped first; a streaming camera is interrupted and its camera node restarts its pipeline:

```bash
sudo gmsl2-reset
```

On a four-camera board, reset a single camera by name:

```bash
sudo gmsl2-reset cam2
```

A two-camera board resets its cameras only together.

### Automatic Recovery

The camera node supervises each camera. If frames stop arriving for `supervisor.stall_timeout_s`, it resets the camera's pipeline. The GMSL2 kernel drivers check the camera links every 500 ms and set up a camera that appears or comes back by themselves, so a stalled camera needs no service restart. The node waits for a camera that is not connected, or whose link is lost, with the capture device closed and without spending a recovery attempt. The node starts the camera when its link reads `ready`.

With `automatepro-l4t-patches-r36.5.0` installed, the camera source drops the frames that the capture driver flags as failed instead of publishing them as green frames, and never publishes a frame the capture driver did not fill. The camera node counts the dropped frames on `/diagnostics` as `source frames dropped as corrupted`.

How the kernel drivers recover a camera depends on the board:

- On a four-camera board, each camera recovers on its own while the other cameras keep streaming. A camera that comes back is set up alone. A camera whose link reads `fault` while it stays locked is reset alone and set up again up to three times, waiting 5, 10, and 20 s before each attempt. After that, it waits until you reset it by name, for example `sudo gmsl2-reset cam2`, or reconnect it.
- On a two-camera board, the two links share one lock and one reset, so the cameras recover together. A camera plugged in next to a connected camera is found only at the next `sudo gmsl2-reset`. With both cameras connected, both stop while either cable is out; the camera still plugged in is then set up alone, and the other one is found at the next `sudo gmsl2-reset`. A link in `fault` waits until you run `sudo gmsl2-reset` or reconnect the camera.

While no camera is set up and at least one has failed its set-up, both boards switch the power of every camera off and on, up to three times, waiting 5, 10, and 20 s before each power cycle. Each board switches the power of all its cameras at once, so a power cycle never runs while a camera is set up.

After `recovery.max_total_attempts` failed attempts, the camera node stays `unconfigured` and its process keeps running. Configure and activate it again for a fresh attempt budget, without touching the other drivers. Use `/automatepro_cam2_node` to `/automatepro_cam4_node` for the other cameras:

```bash
. /opt/automatepro/scripts/ros-env.sh && automatepro_source_ros
ros2 lifecycle set /automatepro_cam1_node configure
ros2 lifecycle set /automatepro_cam1_node activate
```

<details>
  <summary>Developer Notes: launch and recovery internals</summary>

`automatepro_bringup` starts camera nodes with `core_driver.launch.py`. Cameras 1 to 4 are controlled by the launch arguments `enable_cam1` to `enable_cam4`; the core driver service enables `cam3` and `cam4` only on a board whose device tree has the MAX96712. When a camera process exits, launch starts it again after `core_driver_bringup.respawn_delay_s.camera` seconds, `30.0` by default, set in `core_driver_bringup_params.yaml`; a camera that is absent waits inside its node and does not exit.

The camera node reads each camera's state from the `gmsl_link_state` file of its sensor device and reports its supervisor state on `/diagnostics`: `Starting`, `Streaming`, `RetryPending`, `WaitingForCamera`, `UnsupportedCamera`, `LinkFault`, or `GaveUp`. `WaitingForCamera`, `UnsupportedCamera`, and `LinkFault` spend no recovery attempt.

</details>


# --- imu.mdx ---

---
description: Onboard BNO085 9-axis IMU and its ROS 2 data.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import automateproImag from '@site/docs/manual/sensors/images/IMUaxis.png';

# IMU

## Hardware

AutomatePro includes an onboard BNO085 9-axis MEMS IMU. The IMU combines a 3-axis accelerometer, 3-axis gyroscope, and 3-axis magnetometer. The driver publishes ROS 2 IMU data and, when enabled, magnetic-field, accuracy, tare, and calibration-status data, and reports its health on `/diagnostics`.

The arrows on the device indicate the IMU vector directions:

<img src={automateproImag} alt="AutomatePro IMU axis directions" style={{ maxWidth: '100%', height: 'auto' }} />

### IMU Specifications

| Parameter | Value |
|-----------|-------|
| Sensor | BNO085 |
| Sensing types | 3-axis gyroscope, 3-axis magnetometer, 3-axis accelerometer |
| Rotation vector error (dynamic)<sup>1</sup> | 3.5 deg |
| Accelerometer accuracy<sup>1</sup> | 0.3 m/s<sup>2</sup> |
| Gyroscope accuracy<sup>1</sup> | 3.1 deg/s |
| Magnetometer accuracy<sup>1</sup> | 1.4 uT |
| Default IMU sample rate | 100 Hz |
| Configurable IMU rate | Up to 400 Hz, hardware dependent |

:::info[Info]
<sup>1</sup> Based on IC manufacturer tests. Results on AutomatePro can vary by mounting, calibration, and magnetic environment. See the [BNO080/BNO085 datasheet](https://www.ceva-ip.com/wp-content/uploads/BNO080_085-Datasheet.pdf) for manufacturer details.
:::

## ROS API

#### Node: `automatepro_imu_driver`

### Publishers

| Topic | Type | Description |
|-------|------|-------------|
| `/sensor/imu/data` | [`sensor_msgs/msg/Imu`](https://docs.ros2.org/latest/api/sensor_msgs/msg/Imu.html) | Orientation, angular velocity, and linear acceleration. |
| `/sensor/imu/magnetic_field` | [`sensor_msgs/msg/MagneticField`](https://docs.ros2.org/latest/api/sensor_msgs/msg/MagneticField.html) | Magnetic field data in tesla, when magnetometer publishing is enabled. |
| `/sensor/imu/accuracy` | [`automatepro_imu_driver/msg/ImuAccuracy`](https://github.com/Lemvos/automatepro_imu_driver/blob/master/msg/ImuAccuracy.msg) | Once per second: the active orientation source, the orientation accuracy level, the heading accuracy in radians, the gyroscope and magnetic-field biases the sensor removes, and the vertical accelerometer bias measured at rest. The heading accuracy is NaN in `game_rotation_vector` mode. |
| `/sensor/imu/calibration_status` | [`automatepro_imu_driver/msg/ImuCalibrationStatus`](https://github.com/Lemvos/automatepro_imu_driver/blob/master/msg/ImuCalibrationStatus.msg) | Accuracy levels of the accelerometer, gyroscope, and magnetometer calibration, when `calibration.publish_status` is enabled. |
| `/sensor/imu/tare` | [`geometry_msgs/msg/QuaternionStamped`](https://docs.ros2.org/latest/api/geometry_msgs/msg/QuaternionStamped.html) | Tare in effect, latched and published each time the tare changes. Published only when `publish.tare.enabled` is `true`. |
| `/diagnostics` | [`diagnostic_msgs/msg/DiagnosticArray`](https://docs.ros2.org/latest/api/diagnostic_msgs/msg/DiagnosticArray.html) | IMU health once per second. Published only when `publish.diagnostics.enabled` is `true`. |

### Services

| Service | Type | Description |
|---------|------|-------------|
| `/sensor/imu/save_tare` | `std_srvs/srv/Trigger` | Persists the roll and pitch part of the current tare to sensor flash. Refused while a heading-only tare is active. |
| `/sensor/imu/save_calibration` | `std_srvs/srv/Trigger` | Saves Dynamic Calibration Data (DCD) to sensor flash. The unit must be at rest, and a calibration that fails its checks is refused. |
| `/sensor/imu/clear_calibration` | `std_srvs/srv/Trigger` | Deletes the stored calibration and restarts the sensor without one. The stored tare is kept. |
| `/sensor/imu/reinit` | `std_srvs/srv/Trigger` | Reinitializes the IMU driver and sensor. |

## Verify IMU Data

Run these checks from AutomatePro over SSH:

```bash
. /opt/automatepro/scripts/ros-env.sh && automatepro_source_ros
ros2 node list | grep automatepro_imu_driver
ros2 topic echo /sensor/imu/data --once
```

If accuracy publishing is enabled, check the orientation accuracy:

```bash
ros2 topic echo /sensor/imu/accuracy --once
```

Enable `calibration.publish_status` to publish the accelerometer, gyroscope, and magnetometer accuracy levels on `/sensor/imu/calibration_status`. Accuracy levels use:

| Value | Meaning |
|-------|---------|
| `0` | Unreliable |
| `1` | Low |
| `2` | Medium |
| `3` | High |
| `255` | Unknown |

## Configuration

**Driver:** [automatepro_imu_driver](https://github.com/Lemvos/automatepro_imu_driver)<br/>
**Container:** [automatepro-core-driver](https://hub.docker.com/repository/docker/lemvos/automatepro_core_driver/general)

:::info
Runtime ROS configuration is stored in `/etc/opt/automatepro/ros`. Packaged defaults are stored in `/opt/automatepro/defconfig/ros`.
:::

Edit the IMU parameter file:

```bash
sudo nano /etc/opt/automatepro/ros/imu_params.yaml
```

Important parameters:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `frame_id` | `automatepro_imu_link` | Frame ID stamped on published IMU messages. |
| `rotation_vector_mode` | `game_rotation_vector` | Orientation report type. Use `rotation_vector` for magnetic absolute heading, `game_rotation_vector` for relative heading without magnetometer, or `geomagnetic_rotation_vector` for geomagnetic heading. |
| `rotation_vector_stabilized` | `true` | Publishes the chip's AR/VR-stabilized rotation vector, which does not step when a knock or vibration disturbs the gravity estimate. Applies to `game_rotation_vector` and `rotation_vector`; `geomagnetic_rotation_vector` has no stabilized variant and stays plain, with a warning. |
| `orientation.enabled` | `false` | Applies the fixed mounting of AutomatePro in the published frame, on top of the chip's built-in mounting. When `false`, the driver publishes the AutomatePro frame. |
| `orientation.roll_deg/pitch_deg/yaw_deg` | `0.0/0.0/0.0` | Mounting orientation in degrees, as the roll, pitch, and yaw of a joint in the robot description. Set the mounting here or in the joint of `frame_id` in the robot description, never in both. |
| `tare.on_startup` | `false` | Takes one tare at every configure, once the unit is at rest. Leave disabled after commissioning. |
| `tare.axes` | `xyz` | Tare mode: `xyz` makes the current pose the reference for roll, pitch, and yaw, and `z` zeroes the heading only. No other value is accepted. |
| `tare.persist` | `false` | Saves the roll and pitch part of the tare to flash when enabled. The heading part is never saved. |
| `tare.use_persisted` | `true` | Applies the roll and pitch tare saved in the sensor on top of the orientation. When `false`, the driver ignores the saved tare and uses the orientation alone. A tare saved by the earlier driver holds the whole reorientation: on such a unit, keep `false` and call `/sensor/imu/save_tare` once. |
| `calibration.accelerometer.enabled` | `true` | Enables BNO08x accelerometer dynamic calibration. |
| `calibration.accelerometer.planar` | `false` | Enables planar accelerometer calibration mode. |
| `calibration.gyroscope.enabled` | `false` | Enables BNO08x gyroscope dynamic calibration. |
| `calibration.gyroscope.on_table` | `false` | Enables stationary on-table gyroscope calibration assist. |
| `calibration.magnetic_field.enabled` | `false` | Enables BNO08x magnetometer dynamic calibration. Enable only when magnetic heading is required and the environment is suitable. |
| `calibration.save_dcd` | `false` | Saves Dynamic Calibration Data to flash every 5 seconds while the unit is at rest and the calibration passes its checks, and once on deactivate under the same condition. |
| `calibration.save_unverified` | `false` | Saves the calibration even when it fails its checks, with a warning. Keep `false` unless the checks cannot pass on this installation. |
| `calibration.publish_status` | `false` | Publishes `/sensor/imu/calibration_status`. |
| `i2c.enabled` | `true` | Uses I2C communication. |
| `i2c.bus` | `/dev/i2c-7` | I2C bus path. |
| `i2c.address` | `0x4B` | BNO08x I2C address. |
| `uart.enabled` | `false` | Uses UART communication instead of I2C when enabled and `i2c.enabled` is `false`. |
| `uart.device` | `/dev/ttyACM0` | UART device path when UART transport is enabled. |
| `publish.accuracy.enabled` | `true` | Publishes `/sensor/imu/accuracy`. |
| `publish.tare.enabled` | `true` | Publishes `/sensor/imu/tare`. |
| `publish.diagnostics.enabled` | `true` | Publishes the IMU health on `/diagnostics`. |
| `publish.imu.enabled` | `true` | Publishes `/sensor/imu/data`. |
| `publish.imu.rate_hz` | `100` | Requested IMU report rate in Hz. |
| `publish.magnetic_field.enabled` | `false` | Publishes `/sensor/imu/magnetic_field`. |
| `publish.magnetic_field.rate_hz` | `100` | Requested magnetometer report rate in Hz. |
| `publish.magnetic_field.covariance.stddev_tesla` | `1.4e-6` | Standard deviation of each magnetic field axis in tesla (1.4 uT), squared into the covariance of `/sensor/imu/magnetic_field`. |
| `publish.imu.covariance.game_rotation_vector.orientation_roll_pitch_stddev_rad` | `0.0436332` | Roll and pitch standard deviation in radians (2.5°) in `game_rotation_vector` mode. |
| `publish.imu.covariance.game_rotation_vector.orientation_yaw_drift_radps` | `1.45444e-4` | Yaw drift rate in rad/s (0.5° per minute) in `game_rotation_vector` mode. The yaw variance grows with the time since the last sensor initialization. |
| `publish.imu.covariance.rotation_vector.orientation_stddev_rad` | `0.0610865` | Orientation standard deviation in radians on every axis (3.5°) in `rotation_vector` mode. |
| `publish.imu.covariance.geomagnetic_rotation_vector.orientation_stddev_rad` | `0.0785398` | Orientation standard deviation in radians on every axis (4.5°) in `geomagnetic_rotation_vector` mode. |
| `publish.imu.covariance.angular_velocity_stddev_radps` | `0.0541052` | Angular velocity standard deviation per axis in rad/s (3.1° per second). |
| `publish.imu.covariance.linear_acceleration_stddev_mps2` | `0.3` | Linear acceleration standard deviation per axis in m/s<sup>2</sup>. |

:::warning[Important]
Restart `automatepro-core-driver` after changing the configuration. Configuration values are loaded when the driver container starts and are only applied after the service restarts.

```bash
sudo systemctl restart automatepro-core-driver
```
:::

### Default Configuration Shape

```yaml
/automatepro_imu_driver:
  ros__parameters:
    frame_id: "automatepro_imu_link"
    rotation_vector_mode: "game_rotation_vector"
    rotation_vector_stabilized: true
    orientation:
      enabled: false
      roll_deg: 0.0
      pitch_deg: 0.0
      yaw_deg: 0.0
    tare:
      on_startup: false
      axes: "xyz"
      persist: false
      use_persisted: true
    calibration:
      accelerometer:
        enabled: true
        planar: false
      gyroscope:
        enabled: false
        on_table: false
      magnetic_field:
        enabled: false
      save_dcd: false
      save_unverified: false
      publish_status: false
    i2c:
      enabled: true
      bus: "/dev/i2c-7"
      address: "0x4B"
    uart:
      enabled: false
      device: "/dev/ttyACM0"
    publish:
      accuracy:
        enabled: true
      tare:
        enabled: true
      diagnostics:
        enabled: true
      magnetic_field:
        enabled: false
        rate_hz: 100
        covariance:
          stddev_tesla: 1.4e-6
      imu:
        enabled: true
        rate_hz: 100
        covariance:
          game_rotation_vector:
            orientation_roll_pitch_stddev_rad: 0.0436332
            orientation_yaw_drift_radps: 1.45444e-4
          rotation_vector:
            orientation_stddev_rad: 0.0610865
          geomagnetic_rotation_vector:
            orientation_stddev_rad: 0.0785398
          angular_velocity_stddev_radps: 0.0541052
          linear_acceleration_stddev_mps2: 0.3
```

## Example

This example prints IMU and magnetic field messages, each at most once per second, by subscribing to `/sensor/imu/data` and `/sensor/imu/magnetic_field`; the driver publishes the magnetic field only when `publish.magnetic_field.enabled` is `true`.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`imu.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/sensors/imu.py)

    ```python
    import rclpy
    from rclpy.executors import ExternalShutdownException
    from rclpy.node import Node
    from sensor_msgs.msg import Imu, MagneticField

    LOG_PERIOD_S = 1.0


    class ImuSubscriber(Node):

        def __init__(self):
            super().__init__('imu_subscriber')
            self.imu_subscription = self.create_subscription(
                Imu,
                '/sensor/imu/data',
                self.imu_callback,
                10)
            self.magnetic_field_subscription = self.create_subscription(
                MagneticField,
                '/sensor/imu/magnetic_field',
                self.magnetic_field_callback,
                10)

        def imu_callback(self, msg):
            self.get_logger().info(
                'Received IMU message: orientation=%s, angular_velocity=%s, '
                'linear_acceleration=%s' % (
                    msg.orientation, msg.angular_velocity, msg.linear_acceleration),
                throttle_duration_sec=LOG_PERIOD_S)

        def magnetic_field_callback(self, msg):
            self.get_logger().info(
                'Received MagneticField message: magnetic_field=%s' % msg.magnetic_field,
                throttle_duration_sec=LOG_PERIOD_S)


    def main(args=None):
        rclpy.init(args=args)
        node = ImuSubscriber()
        try:
            rclpy.spin(node)
        except (KeyboardInterrupt, ExternalShutdownException):
            pass
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials imu_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`imu.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/sensors/imu.cpp)

    ```cpp
    #include <rclcpp/rclcpp.hpp>
    #include <sensor_msgs/msg/imu.hpp>
    #include <sensor_msgs/msg/magnetic_field.hpp>

    class ImuSubscriber : public rclcpp::Node
    {
    public:
      ImuSubscriber()
      : Node("imu_subscriber")
      {
        imu_subscription_ = this->create_subscription<sensor_msgs::msg::Imu>(
          "/sensor/imu/data", 10, std::bind(&ImuSubscriber::imu_callback, this, std::placeholders::_1));

        magnetic_field_subscription_ = this->create_subscription<sensor_msgs::msg::MagneticField>(
          "/sensor/imu/magnetic_field", 10,
          std::bind(&ImuSubscriber::magnetic_field_callback, this, std::placeholders::_1));
      }

    private:
      static constexpr int kLogPeriodMs = 1000;

      void imu_callback(const sensor_msgs::msg::Imu::SharedPtr msg)
      {
        RCLCPP_INFO_THROTTLE(
          this->get_logger(),
          *this->get_clock(), kLogPeriodMs,
          "Received IMU message: orientation=[x: %f, y: %f, z: %f, w: %f], "
          "angular_velocity=[x: %f, y: %f, z: %f], linear_acceleration=[x: %f, y: %f, z: %f]",
          msg->orientation.x, msg->orientation.y, msg->orientation.z, msg->orientation.w,
          msg->angular_velocity.x, msg->angular_velocity.y, msg->angular_velocity.z,
          msg->linear_acceleration.x, msg->linear_acceleration.y, msg->linear_acceleration.z);
      }

      void magnetic_field_callback(const sensor_msgs::msg::MagneticField::SharedPtr msg)
      {
        RCLCPP_INFO_THROTTLE(
          this->get_logger(), *this->get_clock(), kLogPeriodMs,
          "Received MagneticField message: magnetic_field=[x: %.3e, y: %.3e, z: %.3e]",
          msg->magnetic_field.x, msg->magnetic_field.y, msg->magnetic_field.z);
      }

      rclcpp::Subscription<sensor_msgs::msg::Imu>::SharedPtr imu_subscription_;
      rclcpp::Subscription<sensor_msgs::msg::MagneticField>::SharedPtr magnetic_field_subscription_;
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      rclcpp::spin(std::make_shared<ImuSubscriber>());
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials imu_node
    ```
  </TabItem>
</Tabs>

## Orientation Commissioning

Use this workflow when the IMU is remounted, when the reference orientation changes, or when a system needs a known rest pose.

:::warning[Important]
Perform tare and calibration only when the device is in its final mounting position and away from motors, steel structures, strong magnets, and current-carrying wires.
:::

1. **Complete dynamic calibration.**

   Gyroscope dynamic calibration is off in the packaged configuration, because slow yaw turns during operation mis-calibrate the gyroscope, and magnetometer calibration is off because the game rotation vector does not use the magnetometer. Accelerometer dynamic calibration stays on. For a calibration session, set `calibration.gyroscope.enabled` to `true`, and `calibration.magnetic_field.enabled` only if magnetic heading is required, then restart the core driver.

   Move the device through several stable orientations for accelerometer calibration, leave it stationary for gyroscope calibration, and perform magnetic rotations only if magnetic-field calibration is enabled. Set the device down still, then save the calibration. The service checks the calibration with the unit at rest and refuses to save one that fails the checks:

   ```bash
   ros2 service call /sensor/imu/save_calibration std_srvs/srv/Trigger
   ```

   Set `calibration.gyroscope.enabled` and `calibration.magnetic_field.enabled` back to `false` and restart the core driver. To start a calibration from scratch, call `/sensor/imu/clear_calibration`, which deletes the stored calibration and keeps the stored tare.

2. **Set mounting orientation.**

   Set `orientation.enabled` to `true` and use `orientation.roll_deg`, `pitch_deg`, and `yaw_deg` to give the mounting of AutomatePro in the published frame. The driver applies it on top of the chip's built-in mounting, and re-applies it on startup and watchdog recovery. Set the mounting either here or in the joint of `frame_id` in the robot description, never in both. A tare is measured on top of `orientation`, so tare again after changing it.

3. **Tare the reference pose (optional).**

   Place AutomatePro in the desired zero orientation, keep it still, and temporarily set:

   ```yaml
   tare:
     on_startup: true
     axes: "xyz"
     persist: true
     use_persisted: true
   ```

   Restart the core driver and wait for `Persisted level tare (roll and pitch)` in the logs:

   ```bash
   sudo systemctl restart automatepro-core-driver
   sudo journalctl -u automatepro-core-driver -f
   ```

   After the tare completes, set `tare.on_startup: false` and `tare.persist: false`. Keep `tare.use_persisted: true`, except on a unit whose saved tare was written by the earlier driver: there, keep `false` and call `/sensor/imu/save_tare` once to overwrite it. The saved tare holds only roll and pitch; the heading is never saved, so after a restart the heading is the sensor's own, magnetic with `rotation_vector` and an arbitrary start value with `game_rotation_vector`. Use `tare.axes: "z"` to zero the heading alone; a heading-only tare is not saved.

4. **Verify the final output.**

   Restart the core driver and verify that the rest pose and motion directions match your robot frame:

   ```bash
   sudo systemctl restart automatepro-core-driver
   ros2 topic echo /sensor/imu/data --field orientation --once
   ```

<details>
  <summary>Developer Notes: rotation modes and persistence</summary>

`rotation_vector_mode` selects which BNO08x SH-2 report is enabled. `game_rotation_vector` does not use the magnetometer and reports relative heading. `rotation_vector` and `geomagnetic_rotation_vector` use magnetic information for heading.

A tare runs at every configure when `tare.on_startup` is enabled, once the unit is at rest. It is not repeated on watchdog recovery or `/sensor/imu/reinit`, which keep a tare in effect: whole with `rotation_vector` and `geomagnetic_rotation_vector`, and only its roll and pitch with `game_rotation_vector`, whose heading starts from an arbitrary value at every sensor start. The fixed mounting orientation is re-applied on every sensor initialization, including watchdog recovery.

</details>

## Troubleshooting

### IMU Topic Is Missing

Check that the driver is enabled:

```bash
grep ROS_DRIVER_IMU /etc/opt/automatepro/automatepro.conf
```

Check logs:

```bash
sudo journalctl -u automatepro-core-driver -n 100 --no-pager
```

### Automatic Recovery

The driver watches the sensor data stream and reinitializes the sensor when no data arrives for two seconds. This is the same action as the `/sensor/imu/reinit` service, and the period and timeout are fixed in the driver.

The mounting orientation configured under `orientation` is applied again on every reinitialization, and a tare in effect is kept, as described in [Orientation Commissioning](#orientation-commissioning).

### Orientation Is Correct After Startup but Wrong After Recovery

Verify `orientation.enabled: true`. The fixed orientation mapping is the part reapplied on every sensor initialization.

### Heading Drifts or Jumps

Check the rotation-vector mode and magnetic environment. If the system does not require magnetic absolute heading, `game_rotation_vector` is less sensitive to magnetic disturbances. If magnetic heading is required, calibrate in the deployment environment and monitor `/sensor/imu/accuracy`.


# --- correction.mdx ---

---
sidebar_position: 3
toc_max_heading_level: 4
description: RTK correction data over cellular, Wi-Fi, or optional L-band reception.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# RTK Correction
## Hardware
The default correction data is received over a cellular or Wi-Fi connection.

:::info[Info]
The AutomatePro offers an optional L-band RTK correction data receiver, which receives correction data from L-Band satellites. This allows the RTK GNSS to function without a cellular connection and provides correction redundancy. For more information, contact Lemvos.
:::
## ROS API

#### Nodes: `automatepro_ntrip_client`, `automatepro_spartn_client`


### Publishers

| Topic | Type | Description |
|-------|------|-------------|
| `/sensor/gnss/correction` | [`rtcm_msgs/msg/Message`](https://github.com/tilk/rtcm_msgs/blob/master/msg/Message.msg) | RTCM or SPARTN correction data. |


### Parameters

Both clients read the file `/etc/opt/automatepro/ros/rtk_params.yaml`. `correction_source` in its `/**` block selects the client that streams, `ntrip` or `spartn`. The packaged file leaves it empty, so both clients stay unconfigured and report an error; any other text has the same effect. Once it names a client, that client streams after it is configured and activated, as [Select the Correction Client](#select-the-correction-client) describes, or after a restart of the core driver. Both publish onto `/sensor/gnss/correction`, so only the selected client streams.

In the Applies column, `on configure` means that the node accepts a value set on the running node, for example with `ros2 param set`, and applies it the next time the node is configured, after a lifecycle `cleanup` and `configure`. A restart reads the parameter file again and drops a value set only on the running node.

#### NTRIP Client

| Parameter | Type | Values | Applies | Description |
|-----------|------|--------|-------------|-------------|
| `use_https` | bool | `true/false` | on configure | Uses HTTPS when set to `true`. |
| `host` | string | | on configure | NTRIP server hostname. Must be set; printable ASCII without spaces. |
| `port` | int | `2101` (1-65535) | on configure | NTRIP server port. |
| `mountpoint` | string | | on configure | Mountpoint to connect to. Must be set; printable ASCII without spaces. |
| `fix_topic` | string | `/sensor/gnss/position/fix` | on configure | Topic whose position is sent to a VRS caster. |
| `gga_interval_s` | double | `30.0` (`0` or ≥10) | on configure | Seconds between the GGA position sentences sent on the open connection, so a VRS caster keeps streaming. `0` sends the position only when connecting. |
| `reconnect_backoff_s` | double | `1.0` (≥0.1) | on configure | Delay in seconds after the first failed connection attempt or a stream the caster closed. It doubles after each further failure, up to `reconnect_backoff_max_s`, and starts over once a connection delivers data. |
| `reconnect_backoff_max_s` | double | `60.0` (≥ `reconnect_backoff_s`) | on configure | Longest delay in seconds between failed connection attempts. |
| `reconnect_backoff_forbidden_max_s` | double | `600.0` | on configure | Longest delay in seconds after the caster answers 403 (forbidden). |

The NTRIP client reads its login from the files `/etc/opt/automatepro/secrets/ntrip_username` and `/etc/opt/automatepro/secrets/ntrip_password`, not from parameters.

With both files empty, the client connects without a login, for casters that need none. With only one of them holding a value, it does not connect and logs an error.

If the caster refuses the login (HTTP 401) or does not offer the mountpoint (HTTP 404, or its source table instead of data), the client stops connecting and logs `Streaming stopped` with the reason every 5 minutes. Correct the login or the mountpoint, then restart the core driver.

The packaged NTRIP block leaves `host` and `mountpoint` empty, so the NTRIP client stays unconfigured and logs `host and mountpoint must both be set; streaming disabled` until you set both.

#### SPARTN Client

| Parameter | Type | Values | Applies | Description |
|-----------|------|--------|-------------|-------------|
| `use_https` | bool | `true/false` | on configure | Uses HTTPS when set to `true`. |
| `host` | string | | on configure | NTRIP server hostname. Must be set; printable ASCII without spaces. |
| `port` | int | `2102` (1-65535) | on configure | NTRIP server port. |
| `mountpoint` | string | | on configure | Mountpoint to connect to. Must be set; printable ASCII without spaces. |
| `gga_interval_s` | double | `10.0` | on configure | Interval, in seconds, for sending GGA position sentences to the caster. `0` sends none. |

The SPARTN client reads its login from the files `/etc/opt/automatepro/secrets/spartn_username` and `/etc/opt/automatepro/secrets/spartn_password`, not from parameters.

If the caster refuses the login (HTTP 401) or does not offer the mountpoint (HTTP 404, or its source table instead of data), the SPARTN client logs the reason once with `streaming stopped until the node is activated again` and makes no further connection attempt. Correct the login or the mountpoint, then restart the core driver.

The installer creates the four login files empty, and AutomatePro ships no default NTRIP or SPARTN login.

Both clients read their parameters and login files each time they are configured. When it starts, the client that `correction_source` names configures and activates itself. A change to `rtk_params.yaml` or to a login file needs no restart; [Select the Correction Client](#select-the-correction-client) describes how to apply it.


## RTK Correction Services

RTK (Real-Time Kinematic) correction service is a technique used to enhance the precision of position data derived from satellite-based positioning systems such as GPS, GLONASS, Galileo, and BeiDou. RTK achieves centimeter-level accuracy by using corrections transmitted from a network of ground-based reference stations to a receiver in real time. AutomatePro supports RTCM and SPARTN correction data over the NTRIP protocol.

If you already have login credentials for the NTRIP caster you want to use, proceed with configuring parameters as shown below. If you would like to set up a new one, follow the instructions below.

:::info
The following services have been tested with AutomatePro. If you use a different service provider, you may need to configure it according to that provider's instructions.
:::


Here are the suggested free and paid correction services:

### u-blox PointPerfect (Paid)

u-blox correction data uses SPARTN format, which is more efficient than RTCM. More details can be found [here](https://www.u-blox.com/en/technologies/ppp-rtk-gnss-correction-services-pointperfect).
Before proceeding to the next step, you should have a `hostname`, `mountpoint`, `username`, and `password`.


The configuration file is:
```text
/etc/opt/automatepro/ros/rtk_params.yaml
```

The file is owned by root, so edit it with `sudo`. It holds the settings of both correction clients. The SPARTN client has its own block:

```yaml
/automatepro_spartn_client:
  ros__parameters:
    use_https: true
    host: "ppntrip.services.u-blox.com"
    port: 2102  # [http: 2101, https: 2102]
    mountpoint: "NEAR-SPARTN"  # From your PointPerfect credentials
    gga_interval_s: 10.0
```

The packaged block already uses TLS on port 2102. Without TLS, the login is sent unencrypted.

Set `correction_source` in the `/**` block of the same file to the client that streams, `spartn` for PointPerfect:

```yaml
/**:
  ros__parameters:
    correction_source: spartn
```

The SPARTN login is not a parameter. Write the PointPerfect user name and password into their files. Type each value and press Enter; the password is not shown as you type it:

```bash
IFS= read -rp 'PointPerfect user name: ' user && printf '%s' "$user" | sudo tee /etc/opt/automatepro/secrets/spartn_username >/dev/null; unset user
IFS= read -rsp 'PointPerfect password: ' pw && printf '%s' "$pw" | sudo tee /etc/opt/automatepro/secrets/spartn_password >/dev/null; unset pw; echo
```

The SPARTN client sends the position receiver's NMEA output to the caster, so keep `publish.nmea: true` in `gnss_position_params.yaml`, the packaged default.


### RTK2go (Free)

RTK2go is a community NTRIP caster that provides free RTK correction service. To use it, select a mountpoint near your location.
You can find the list of available mountpoints [here](http://monitor.use-snip.com/?hostUrl=rtk2go.com&port=2101). Click on **`view-all`** to view mountpoints on the map.

Once you have the mountpoint you would like to connect to, add that to the config file as shown below.

The configuration file is:
```text
/etc/opt/automatepro/ros/rtk_params.yaml
```

The NTRIP client has its own block of this file:

```yaml
/automatepro_ntrip_client:
  ros__parameters:
    use_https: false
    host: rtk2go.com
    port: 2101
    mountpoint: Prittlbach  # Add your mountpoint here
```

Set `correction_source` in the `/**` block of the same file to `ntrip`:

```yaml
/**:
  ros__parameters:
    correction_source: ntrip
```

The NTRIP client reads its credentials from files in `/etc/opt/automatepro/secrets/`, not from the parameter file. RTK2go requires a valid email address as the user name and accepts `none` as the password. Write both into their files. Type your email address and press Enter, then type `none` and press Enter; the password is not shown as you type it:

```bash
IFS= read -rp 'Email address: ' user && printf '%s' "$user" | sudo tee /etc/opt/automatepro/secrets/ntrip_username >/dev/null; unset user
IFS= read -rsp 'Password: ' pw && printf '%s' "$pw" | sudo tee /etc/opt/automatepro/secrets/ntrip_password >/dev/null; unset pw; echo
```


### Select the Correction Client

`ROS_DRIVER_GNSS_RTK_CORRECTION=1` in `/etc/opt/automatepro/automatepro.conf`, the packaged default, starts both clients, and `correction_source` in `rtk_params.yaml` selects the one that streams. Choosing a client needs no restart, since each client reads every parameter and its login files again at each configure. After you edit `rtk_params.yaml` or a login file, load the file into both clients, then configure and activate the client that `correction_source` names, here the NTRIP client:

```bash
. /opt/automatepro/scripts/ros-env.sh && automatepro_source_ros
FILE=/etc/opt/automatepro/ros/rtk_params.yaml   # after setting correction_source: ntrip
ros2 param load /automatepro_ntrip_client "$FILE"
ros2 param load /automatepro_spartn_client "$FILE"
ros2 lifecycle set /automatepro_ntrip_client configure
ros2 lifecycle set /automatepro_ntrip_client activate
```

For SPARTN, configure and activate `/automatepro_spartn_client` instead. To switch from one client to the other, or to apply a change to the client that streams, first take that client down with `ros2 lifecycle set <client> deactivate` and `ros2 lifecycle set <client> cleanup`: between the `activate` of one client and the `deactivate` of the other, both stream onto `/sensor/gnss/correction`. Edit the file, not only the running nodes, because a client that restarts reads the file again.

With `ROS_DRIVER_GNSS_RTK_CORRECTION=0` in `automatepro.conf`, neither client runs. To run them, set it to `1`:

```text
ROS_DRIVER_GNSS_RTK_CORRECTION=1
```

:::warning[Important]
Restart the `automatepro-core-driver` Docker container after changing `automatepro.conf`.
The switch is applied when the container restarts.

```bash
sudo systemctl restart automatepro-core-driver
```
:::


# --- configuration.mdx ---

---
sidebar_position: 4
toc_max_heading_level: 5
description: Configure the u-blox GNSS receiver with the PyGPSClient GUI.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Configuration GUI

The GNSS tab of the AutomatePro Configurator in Foxglove Studio reads and writes the configuration of both receivers, in their RAM, battery-backed RAM, and flash; see [Configurator Installation](../../../quick-start-guide.mdx#foxglove-interface). Writing needs configuration writes enabled, as [Enable Configuration Writes](../../configurator/index.mdx#enable-configuration-writes) describes. Without the Configurator, use PyGPSClient as this page describes.

GNSS configuration can be done through the GUI, which provides extensive options for configuring GNSS receiver settings.

PyGPSClient is a graphical tool for configuring u-blox GNSS receivers. The interface is similar to the official u-blox configuration tools, `u-center` and `u-center2`.

## Identify the USB Device
List connected serial devices to locate your GNSS receiver:
```bash
ls -l /dev/serial/by-id/
```
Example output:
```text
lrwxrwxrwx 1 root root 13 Aug 13 11:13 usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver_F9P-if00 -> ../../ttyACM1
lrwxrwxrwx 1 root root 13 Aug 13 11:13 usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver_F9H-if00 -> ../../ttyACM0
```
Note the device path of each receiver. The `ttyACM` numbers can change when the receivers enumerate again, so identify each receiver by its `/dev/serial/by-id/` name.

## Install PyGPSClient
Install PyGPSClient using pip:
```bash
python3 -m pip install --upgrade pygpsclient
```
For further details, refer to the [PyGPSClient GitHub page](https://github.com/semuconsulting/PyGPSClient).

## Launch the Configuration GUI
Stop the core driver so the receiver serial ports are free:
```bash
sudo systemctl stop automatepro-core-driver
```
Start PyGPSClient:
```bash
pygpsclient
```
Select the appropriate serial port for your GNSS receiver in the GUI.

![PyGPSClient Main Screen](images/pygpsclient_main.png)

The main screen displays location and GNSS status in real time.

## Configure GNSS Receiver Settings
Access the UBX configuration menu for advanced settings:

![UBX Config Menu](images/ubx_config_menu.png)

![UBX Config Window](images/ubx_config.png)

The UBX Configuration window provides full access to all available settings for the connected GNSS receiver. For detailed parameter descriptions, consult the [u-blox F9 HPG interface description](https://content.u-blox.com/sites/default/files/documents/u-blox-F9-HPG-1.32_InterfaceDescription_UBX-22008968.pdf).

## Differential Heading Configuration

The F9P is the moving base and the F9H is the rover. Write each setting to the RAM, BBR, and flash layers so it persists, and keep the UART2 baud rate the same on both receivers.

Stop the core driver first so the receivers' serial ports are free:
```bash
sudo systemctl stop automatepro-core-driver
```

### u-blox ZED-F9P

1. Disable time mode and set a 1 Hz navigation rate:
    ```text
    CFG-TMODE-MODE 0x0
    CFG-RATE-MEAS 1000
    CFG-RATE-NAV 1
    ```
2. Configure UART2 to send RTCM messages to F9H:
    ```text
    CFG-UART2OUTPROT-RTCM3X 0x1
    ```
3. Enable the reference-station, MSM4, and GLONASS code-phase bias messages on UART2:
    ```text
    CFG-MSGOUT-RTCM_3X_TYPE4072_0_UART2 0x1
    CFG-MSGOUT-RTCM_3X_TYPE1074_UART2 0x1
    CFG-MSGOUT-RTCM_3X_TYPE1084_UART2 0x1
    CFG-MSGOUT-RTCM_3X_TYPE1094_UART2 0x1
    CFG-MSGOUT-RTCM_3X_TYPE1124_UART2 0x1
    CFG-MSGOUT-RTCM_3X_TYPE1230_UART2 0x1
    ```
4. Disable the MSM7 and 4072.1 messages on UART2:
    ```text
    CFG-MSGOUT-RTCM_3X_TYPE1077_UART2 0x0
    CFG-MSGOUT-RTCM_3X_TYPE1087_UART2 0x0
    CFG-MSGOUT-RTCM_3X_TYPE1097_UART2 0x0
    CFG-MSGOUT-RTCM_3X_TYPE1127_UART2 0x0
    CFG-MSGOUT-RTCM_3X_TYPE4072_1_UART2 0x0
    ```

### u-blox ZED-F9H

1. Set a 1 Hz navigation rate:
    ```text
    CFG-RATE-MEAS 1000
    CFG-RATE-NAV 1
    ```
2. Configure UART1 and UART2 to receive RTCM messages from F9P:
    ```text
    CFG-UART1INPROT-RTCM3X 0x1
    CFG-UART2INPROT-RTCM3X 0x1
    ```
3. Enable the heading output on USB:
    ```text
    CFG-MSGOUT-UBX_NAV_RELPOSNED_USB 0x1
    ```
4. Disable RTCM input on USB, so the F9H takes its corrections only from the F9P over UART2. Corrections that reach the F9H over USB take it out of moving-base mode:
    ```text
    CFG-USBINPROT-RTCM3X 0x0
    ```

Start the core driver again when you are done:
```bash
sudo systemctl start automatepro-core-driver
```


# --- heading.mdx ---

---
sidebar_position: 2
toc_max_heading_level: 3
description: Integrated dual-antenna RTK GNSS heading for precise bearing.
---

# RTK Heading
## Hardware
AutomatePro can be configured with an integrated RTK GNSS heading sensor, providing precise heading.
This is particularly useful when the onboard IMU’s magnetic bearing accuracy is insufficient or when the
magnetometer is affected by the operational environment, such as around large steel structures.
Depending on antenna placement, the GNSS heading sensor can also measure the robot’s roll or pitch.

The differential heading is provided by the u-blox F9H series. If included, AutomatePro will
feature a blue FAKRA connector for antenna connection, with “GNSS-2” used for position and
“GNSS-1” for heading.

![AutomatePro GNSS connector location](images/AutomatePro_GNSS.png)

### GNSS Heading Specifications
| Parameter               | Value                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------|
| Receiver                | u-blox F9H                                                                                 |
| Connector               | GNSS-1 (FAKRA C - Signal Blue)                                                            |
| Supported Constellation | GPS, Galileo, BeiDou, GLONASS                                                             |
| Heading Accuracy        |  0.4° <sup>1</sup>    (with antenna spacing &gt;1m)                                                  |
| Max Navigation Update Rate     | Default 1Hz (Can be configured up to 5Hz)                                                                                        |
:::info[Info]
<sup>1</sup> Depends on antennas and spacing between the two antennas. [See the datasheet for more information](https://content.u-blox.com/sites/default/files/ZED-F9H-01B_DataSheet_UBX-21025012.pdf).
:::

### External Antenna
The AutomatePro system is compatible with a variety of multi-band high-precision GNSS antennas that have a FAKRA Type C connector (Signal Blue). More information on antennas used with AutomatePro is available [here](/automatepro/category/antennas).

Antenna Separation: Ensure a minimum separation of 1 meter (≥1m) between the two GNSS antennas. Configuration options are heading (Yaw) and pitch or heading (Yaw) and roll.

import PitchYaw from './images/PitchYaw.png';
import YawRoll from './images/YawRoll.png';

<div style={{ columnCount: 2, columnGap: '0px' }}>
  <figure style={{ textAlign: 'center', breakInside: 'avoid', marginTop: 0 }}>
    <img src={PitchYaw} alt="Yaw and pitch antenna configuration" style={{width: '90%'}}/>
    <figcaption>Yaw & Pitch</figcaption>
  </figure>
  <figure style={{ textAlign: 'center', breakInside: 'avoid', marginTop: 0 }}>
    <img src={YawRoll} alt="Yaw and roll antenna configuration" style={{width: '90%', paddingTop: '10px'}}/>
    <figcaption>Yaw & Roll</figcaption>
  </figure>
</div>
<br />

## ROS API

#### Node: `automatepro_gnss_heading_node`

### Publishers

| Topic | Type | Description |
|-------|------|-------------|
| `/sensor/gnss/heading/fix` | [`sensor_msgs/msg/NavSatFix`](https://docs.ros2.org/latest/api/sensor_msgs/msg/NavSatFix.html) | Fix message from the heading receiver. The F9H outputs no position, so latitude, longitude, and altitude are `0`. |
| `/sensor/gnss/heading/fix_velocity` | [`geometry_msgs/msg/`<br/>`TwistWithCovarianceStamped`](https://docs.ros2.org/latest/api/geometry_msgs/msg/TwistWithCovarianceStamped.html) | Velocity from the heading receiver. Published only when `publish.fix_velocity` is `true`; the packaged configuration sets `false`, because the velocity comes from the position receiver. |
| `/sensor/gnss/heading/true_heading` | [`sensor_msgs/msg/Imu`](https://docs.ros2.org/latest/api/sensor_msgs/msg/Imu.html) | Differential heading as an orientation quaternion with covariance. |
| `/sensor/gnss/heading/navrelposned` | [`ublox_msgs/msg/NavRELPOSNED9`](https://github.com/Lemvos/automatepro_gnss_driver/blob/master/ublox_msgs/msg/NavRELPOSNED9.msg) | Detailed differential heading with additional information for calculating either roll or pitch. |
| `/sensor/gnss/heading/monhw` | [`ublox_msgs/msg/MonHW`](https://github.com/Lemvos/automatepro_gnss_driver/blob/master/ublox_msgs/msg/MonHW.msg) | Hardware status of the GNSS heading module. |
| `/sensor/gnss/heading/monsys` | [`ublox_msgs/msg/MonSYS`](https://github.com/Lemvos/automatepro_gnss_driver/blob/master/ublox_msgs/msg/MonSYS.msg) | System monitor status of the GNSS heading module. Published only when `publish.mon.sys` is `true`; the packaged configuration sets it to `false` because the F9H firmware rejects this message. |
| `/diagnostics` | [`diagnostic_msgs/msg/DiagnosticArray`](https://docs.ros2.org/latest/api/diagnostic_msgs/msg/DiagnosticArray.html) | GNSS heading ROS driver diagnostics. |

:::tip[Topic for heading data]
Even though `/sensor/gnss/heading/navrelposned` provides more information, it is not required for normal use cases.
It is recommended to use `/sensor/gnss/heading/true_heading` for your application, which provides heading as a quaternion with covariance.
:::

### Parameters

In the Applies column, `on configure` means that the node accepts a value set on the running node, for example with `ros2 param set`, and applies it the next time the node is configured, after a lifecycle `cleanup` and `configure`. A restart reads the parameter file again and drops a value set only on the running node.

| Parameter | Type | Default | Applies | Description |
|-----------|------|------------------|-------------|-------------|
| `device` | string | `/dev/serial/by-id/usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver_F9H-if00` | on configure | Serial port for the F9H receiver. |
| `frame_id` | string | `automatepro_gnss_heading` | on configure | Frame ID for published messages. |
| `heading_offset_rad` | double | `0.0` | on configure | Yaw in radians of the antenna vector from the F9P to the F9H on the vehicle, counter-clockwise from the forward direction; range -3.14159 to 3.14159. The driver removes it from the receiver heading before publishing `/sensor/gnss/heading/true_heading`. `0.0` means the F9H antenna is forward, `3.14159` aft, `1.5708` to the left, and `-1.5708` to the right. Leave it at `0.0` when your application applies the mounting itself, for example through a static transform. |
| `config_on_startup` | bool | `false` | on configure | Leaves receiver flash configuration unchanged at startup. |
| `rate` | double | `1.0` | on configure | Navigation output rate in Hz that the fix diagnostic expects; it must equal the receiver's rate. |
| `subscribe.rtcm` | bool | `false` | on configure | Subscribes to `/sensor/gnss/correction` and forwards the corrections to the receiver. The F9H takes its corrections from the F9P over UART2, so the packaged configuration sets `false`. When the key is not set, the node uses `false` on HDG firmware and `true` otherwise. |
| `gpio.chipname` | string | `gpiochip0` | on configure | GPIO chip used for receiver reset recovery. |
| `gpio.line_num` | int | `134` | on configure | GPIO line used for receiver reset recovery. |
| `gpio.reset_time_s` | double | `1` | on configure | Reset pulse duration in seconds. |
| `recovery.cycle_time_s` | double | `1` | on configure | Base interval between recovery attempts in seconds; it doubles after each failed attempt up to `recovery.backoff_max_s`. |
| `recovery.backoff_max_s` | double | `60` | on configure | Longest interval between recovery attempts in seconds. |
| `recovery.gpio_pulse_limit` | int | `3` | on configure | Consecutive pulses of the shared reset line before this node stops pulsing. A pulse resets both receivers. |
| `watchdog.timeout_ms` | int | `3000` | on configure | Watchdog timeout in milliseconds. |
| `watchdog.cycle_time_ms` | int | `500` | on configure | Watchdog check interval in milliseconds. |
| `heading_recovery.enable` | bool | `true` | on configure | Resets the heading receiver when it is stuck. `false` keeps the detection and the diagnostic and never resets. |
| `heading_recovery.stuck_timeout_s` | double | `60.0` | on configure | Seconds the receiver must be stuck without a break before a reset. |
| `heading_recovery.holdoff_s` | double | `120.0` | on configure | Seconds after startup or a reset in which no reset runs. |
| `heading_recovery.backoff_s` | double | `120.0` | on configure | Seconds to wait after the first reset; it doubles per reset up to `heading_recovery.backoff_max_s`. |
| `heading_recovery.backoff_max_s` | double | `480.0` | on configure | Longest wait between resets in seconds. |
| `heading_recovery.max_resets` | int | `3` | on configure | Consecutive resets before the driver stops resetting and the diagnostic reports an error. |
| `heading_recovery.clear_after_s` | double | `600.0` | on configure | Seconds of valid heading that restore the reset budget. |
| `heading_recovery.warn_after_s` | double | `5.0` | on configure | Seconds of invalid heading before the heading recovery diagnostic warns. |
| `heading_recovery.error_after_s` | double | `60.0` | on configure | Seconds of invalid heading before that diagnostic reports an error. |
| `command_watchdog.enable` | bool | `true` | on configure | Polls the receiver with UBX-MON-VER to detect unanswered commands. It does not run recovery. |
| `command_watchdog.period_s` | double | `30.0` | on configure | Poll interval in seconds; must be greater than 0. |
| `command_watchdog.max_misses` | int | `3` | on configure | Consecutive unanswered polls before the "Receiver commands" diagnostic reports an error and the receiver input is flushed once; at least 1. |
| `publish.all` | bool | `false` | on configure | Default for `publish.nav.all`, `publish.rxm.all`, `publish.aid.all`, and `publish.mon.all`. Keys set explicitly keep their values. |
| `publish.fix` | bool | `true` | on configure | Enables publishing on `/sensor/gnss/heading/fix`. |
| `publish.fix_velocity` | bool | `false` | on configure | Enables publishing on `/sensor/gnss/heading/fix_velocity`. The packaged configuration keeps it disabled because the velocity comes from the position receiver. |
| `publish.aid.hui` | bool | `false` | on configure | Enables AID-HUI message publishing. |
| `publish.nav.relposned` | bool | `true` | on configure | Enables NavRELPOSNED9 publishing. |
| `publish.nav.heading` | bool | `true` | on configure | Enables heading publishing on `/sensor/gnss/heading/true_heading`. |
| `publish.nmea` | bool | `false` | on configure | Keeps NMEA sentence publishing disabled for the heading receiver. |
| `publish.mon.hw` | bool | `true` | on configure | Enables UBX-MON-HW hardware status publishing. |
| `publish.mon.sys` | bool | `false` | on configure | Enables UBX-MON-SYS system status publishing. |
| `debug` | int | `0` | on configure | Debug verbosity; range `0-4`. |

## Configuration

**Driver**: [automatepro_gnss_driver](https://github.com/Lemvos/automatepro_gnss_driver)
**Container**: [automatepro-core-driver](https://hub.docker.com/repository/docker/lemvos/automatepro_core_driver/general)

:::info
Runtime configuration files are in the `/etc/opt/automatepro/ros` directory.
Packaged defaults are installed in `/opt/automatepro/defconfig/ros`.
The runtime files are mounted into the Docker container and used by the ROS driver.
Environment variables can be set in the `/etc/opt/automatepro/automatepro.conf` file.
:::

The runtime configuration file is:

```bash
/etc/opt/automatepro/ros/gnss_heading_params.yaml
```

The packaged default source is:

```bash
/opt/automatepro/defconfig/ros/gnss_heading_params.yaml
```

### Default Config
```yaml
# Configuration Settings for F9H device in Rover Mode
/automatepro_gnss_heading_node:
  ros__parameters:
    debug: 0                    # Range 0-4 (0 means no debug statements will print)

    device: /dev/serial/by-id/usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver_F9H-if00
    frame_id: automatepro_gnss_heading
    heading_offset_rad: 0.0     # [rad] Yaw of the F9P->F9H antenna vector, counter-clockwise from forward, -pi to pi

    config_on_startup: false    # If false, the node will not override configurations of the device on startup
                                # Device should be configured with u-center and configurations should be saved in flash
                                # Please use the configuration file provided by Lemvos

    rate: 1.0                   # [Hz] Must equal the receiver's navigation output rate

    subscribe:
      rtcm: false               # No /rtcm subscription: the F9H takes its corrections from the F9P over UART2

    # GPIO configuration
    gpio:
      chipname: "gpiochip0"
      line_num: 134
      reset_time_s: 1

    # Recovery configuration
    recovery:
      cycle_time_s: 1
      backoff_max_s: 60
      gpio_pulse_limit: 3

    # Watchdog configuration
    watchdog:
      timeout_ms: 3000
      cycle_time_ms: 500

    # Heading-stuck recovery
    heading_recovery:
      enable: true
      stuck_timeout_s: 60.0   # [s] continuously stuck before a reset
      holdoff_s: 120.0        # [s] no reset this long after startup or a reset
      backoff_s: 120.0        # [s] wait after the first reset; doubles per reset
      backoff_max_s: 480.0    # [s] ceiling for that wait
      max_resets: 3           # consecutive resets before giving up (diagnostic ERROR)
      clear_after_s: 600.0    # [s] valid heading that restores the reset budget
      warn_after_s: 5.0       # [s] invalid heading before the diagnostic warns
      error_after_s: 60.0     # [s] invalid heading before the diagnostic errors

    # Command watchdog configuration
    command_watchdog:
      enable: true
      period_s: 30.0          # Poll period [s], > 0
      max_misses: 3           # Consecutive unanswered polls before ERROR, >= 1

    # Enable u-blox gnss message publishers
    publish:
      all: false
      fix: true
      fix_velocity: false
      aid:
        hui: false
      nav:
        relposned: true
        heading: true
      nmea: false
      mon:
        hw: true
        sys: false
```

:::warning[Important]
Restart the `automatepro-core-driver` Docker container after changing the configuration.
Configuration changes are applied only after the container restarts.

```bash
sudo systemctl restart automatepro-core-driver
```
:::

## Automatic Recovery

The driver watches the data stream from the receiver. It checks every `watchdog.cycle_time_ms` and starts recovery when no fix has arrived for `watchdog.timeout_ms`.

Recovery runs in three steps, the least invasive first:

1. Reopen the serial connection, leaving the receiver untouched.
2. Reset the receiver in software with a UBX `CFG-RST` hot start, which keeps the battery-backed data so re-acquisition is fast.
3. Pulse the hardware reset line. This is a cold start that clears the receiver's stored data.

Each step ends by reopening the connection. The driver waits `recovery.cycle_time_s` between attempts and doubles the wait after each failed attempt, up to `recovery.backoff_max_s`.

:::info
The reset line is shared, so a pulse resets the position and the heading receiver together. Both lose their RTK fix and the heading until they re-converge. Each node stops pulsing after `recovery.gpio_pulse_limit` consecutive pulses, counting the other node's pulses as well, and resumes only once data arrives again.
:::

### Stuck Heading Recovery

The heading receiver can keep streaming data while it is stuck: it has a fix and uses corrections, but it has left moving-base mode and reports no valid heading. The recovery above does not act then, because data keeps arriving. The driver resets the heading receiver itself when it has been stuck for `heading_recovery.stuck_timeout_s` without a break and no reset ran within `heading_recovery.holdoff_s`:

1. The first reset restarts only the GNSS tasks of the receiver. The receiver keeps its configuration and stays connected.
2. Later resets are hot starts of the whole receiver, after which the driver reopens the serial connection.

The wait between resets starts at `heading_recovery.backoff_s` and doubles after each reset, up to `heading_recovery.backoff_max_s`. After `heading_recovery.max_resets` consecutive resets, the driver stops resetting and logs an error until the heading has been valid for `heading_recovery.clear_after_s`. This recovery never pulses the shared reset line. Without a fix, without corrections, or in moving-base mode without a relative position, a reset cannot help, so the driver only reports the state in its diagnostics.

## Example

This example prints the heading, clockwise from north, and its accuracy by subscribing to the `/sensor/gnss/heading/true_heading` topic.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`gnss_heading.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/sensors/gnss_heading.py)

    ```python
    import math

    import rclpy
    from rclpy.executors import ExternalShutdownException
    from rclpy.node import Node
    from sensor_msgs.msg import Imu

    INVALID_HEADING_COVARIANCE = 1000.0


    class GNSSHeadingSubscriber(Node):

        def __init__(self):
            super().__init__('gnss_heading_subscriber')
            self.subscription = self.create_subscription(
                Imu,
                '/sensor/gnss/heading/true_heading',
                self.listener_callback,
                10)

        def listener_callback(self, msg):
            yaw_variance = msg.orientation_covariance[8]
            if yaw_variance >= INVALID_HEADING_COVARIANCE:
                self.get_logger().info('Heading not valid')
                return
            q = msg.orientation
            # Yaw in the ROS ENU convention: counterclockwise from east.
            yaw = math.atan2(2.0 * (q.w * q.z + q.x * q.y), 1.0 - 2.0 * (q.y * q.y + q.z * q.z))
            # Compass heading: clockwise from north, 0 to 360 degrees.
            heading_deg = (90.0 - math.degrees(yaw)) % 360.0
            self.get_logger().info('Heading: %.2f deg, accuracy: %.2f deg' % (
                heading_deg, math.degrees(math.sqrt(yaw_variance))))


    def main(args=None):
        rclpy.init(args=args)
        node = GNSSHeadingSubscriber()
        try:
            rclpy.spin(node)
        except (KeyboardInterrupt, ExternalShutdownException):
            pass
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials gnss_heading_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`gnss_heading.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/sensors/gnss_heading.cpp)

    ```cpp
    #include <cmath>
    #include <functional>
    #include <memory>

    #include <rclcpp/rclcpp.hpp>
    #include <sensor_msgs/msg/imu.hpp>

    class GNSSHeadingSubscriber : public rclcpp::Node
    {
    public:
      GNSSHeadingSubscriber()
      : Node("gnss_heading_subscriber")
      {
        subscription_ = this->create_subscription<sensor_msgs::msg::Imu>(
          "/sensor/gnss/heading/true_heading",
          10,
          std::bind(&GNSSHeadingSubscriber::listener_callback, this, std::placeholders::_1));
      }

    private:
      static constexpr double kInvalidHeadingCovariance = 1000.0;
      static constexpr double kRadToDeg = 180.0 / M_PI;

      void listener_callback(const sensor_msgs::msg::Imu::SharedPtr msg) const
      {
        const double yaw_variance = msg->orientation_covariance[8];
        if (yaw_variance >= kInvalidHeadingCovariance) {
          RCLCPP_INFO(this->get_logger(), "Heading not valid");
          return;
        }
        const auto & q = msg->orientation;
        // Yaw in the ROS ENU convention: counterclockwise from east.
        const double yaw = std::atan2(
          2.0 * (q.w * q.z + q.x * q.y),
          1.0 - 2.0 * (q.y * q.y + q.z * q.z));
        // Compass heading: clockwise from north, 0 to 360 degrees.
        double heading_deg = std::fmod(90.0 - yaw * kRadToDeg, 360.0);
        if (heading_deg < 0.0) {
          heading_deg += 360.0;
        }
        RCLCPP_INFO(
          this->get_logger(), "Heading: %.2f deg, accuracy: %.2f deg",
          heading_deg, std::sqrt(yaw_variance) * kRadToDeg);
      }

      rclcpp::Subscription<sensor_msgs::msg::Imu>::SharedPtr subscription_;
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<GNSSHeadingSubscriber>();
      rclcpp::spin(node);
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials gnss_heading_node
    ```
  </TabItem>
</Tabs>


# --- position.mdx ---

---
sidebar_position: 1
description: RTK GNSS positioning hardware, setup, and ROS 2 position output.
---
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import AutomatePro_GNSS_WHEEL_IN from './images/AutomatePro_GNSS_WHEEL_IN.png'
import automatepro_gnss from './images/AutomatePro_GNSS.png'
import automatepro_breakoutboard_wheelspeed from './images/BreakoutBoard_MISC.png'

# RTK Positioning

## Hardware
AutomatePro offers an optional RTK GNSS position sensor, giving it cm-level positional accuracy. This is based on the u-blox F9P and R series devices and includes positional accuracy down to 1 cm with RTCM corrections from a nearby base station. If the option is included, there will be a blue FAKRA connector for antenna connection. "GNSS-2" is used for position and "GNSS-1" is used for [heading](./heading.mdx).

![AutomatePro GNSS connector location](images/AutomatePro_GNSS.png)

### GNSS Position Specifications
| Parameter               | Value                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------|
| Receiver                | u-blox F9P or F9R ([see Wheel Speed & Direction Input](#wheel-speed--direction-input))                          |
| Connector               | GNSS-2 (FAKRA C - Signal Blue)                                                                                    |
| Supported Constellation | GPS, Galileo, BeiDou, GLONASS                                                             |
| Positional Accuracy     | Down to 1 cm <sup>1</sup>. Using u-blox PointPerfect correction &lt;6 cm                                      |
| Max Navigation Update Rate | Default 1 Hz (can be configured up to 7 Hz, or 5 Hz as the moving base for heading)                                                               |
:::info[Info]
<sup>1</sup> Depends on antenna, distance to base station, or correction service. [See the receiver datasheet for more information](https://content.u-blox.com/sites/default/files/ZED-F9P-04B_DataSheet_UBX-21044850.pdf).
:::

### External Antenna
The AutomatePro system is compatible with a variety of multi-band high-precision GNSS antennas that have a FAKRA Type C connector (Signal Blue). More information on antennas used with AutomatePro is available [here](/automatepro/category/antennas).

### Wheel Speed & Direction Input
The AutomatePro provides options for both wheel speed and direction input for applications requiring dead reckoning.
<details>
  <summary> Connection Details </summary>
  |Pin Name & Number | Function | Description  |
|---------|---------|---------|
|WHEEL TIC / PIN 51 | Tachometer input | 5-24VDC input range (with respect to the common GND) |
|WHEEL DIR / PIN 52 | Wheel rotation direction input | 5-24VDC input range (with respect to the common GND) |

  <Tabs>
    <TabItem value="Connector" label="Connector" default>

      <img src={AutomatePro_GNSS_WHEEL_IN} style={{width: '100%'}}/>

  </TabItem>
    <TabItem value="Development Breakout Board" label="Development Breakout Board">

      <img src={automatepro_breakoutboard_wheelspeed} style={{width: '100%'}}/>

    </TabItem>
  </Tabs>
</details>

:::warning[Important]
This is a non-standard option. Contact Lemvos for more information.
:::

## ROS API

#### Node: `automatepro_gnss_position_node`

### Publishers

| Topic | Type | Description |
|-------|------|-------------|
| `/sensor/gnss/position/fix` | [`sensor_msgs/msg/NavSatFix`](https://docs.ros2.org/latest/api/sensor_msgs/msg/NavSatFix.html) | GNSS position data (navigation satellite fix). |
| `/sensor/gnss/position/fix_velocity` | [`geometry_msgs/msg/`<br/>`TwistWithCovarianceStamped`](https://docs.ros2.org/latest/api/geometry_msgs/msg/TwistWithCovarianceStamped.html) | Velocity in local ENU frame. |
| `/sensor/gnss/position/monhw` | [`ublox_msgs/msg/MonHW`](https://github.com/Lemvos/automatepro_gnss_driver/blob/master/ublox_msgs/msg/MonHW.msg) | Hardware status of the GNSS position module. |
| `/sensor/gnss/position/monsys` | [`ublox_msgs/msg/MonSYS`](https://github.com/Lemvos/automatepro_gnss_driver/blob/master/ublox_msgs/msg/MonSYS.msg) | System monitor status of the GNSS position module. |
| `/sensor/gnss/position/nmea` | [`nmea_msgs/msg/Sentence`](https://docs.ros.org/en/ros2_packages/humble/api/nmea_msgs/interfaces/msg/Sentence.html) | Raw NMEA messages. |
| `/diagnostics` | [`diagnostic_msgs/msg/`<br/>`DiagnosticArray`](https://docs.ros2.org/latest/api/diagnostic_msgs/msg/DiagnosticArray.html) | GNSS position ROS driver diagnostics. |

### Subscribers
|Topic | Type | Description  |
|---------|---------|---------|
| `/sensor/gnss/correction` | [`rtcm_msgs/msg/Message`](https://github.com/tilk/rtcm_msgs/blob/master/msg/Message.msg) | RTCM or SPARTN Correction data |

### Parameters

In the Applies column, `on configure` means that the node accepts a value set on the running node, for example with `ros2 param set`, and applies it the next time the node is configured, after a lifecycle `cleanup` and `configure`. A restart reads the parameter file again and drops a value set only on the running node.

| Parameter | Type | Default | Applies | Description |
|-----------|------|------------------|-------------|-------------|
| `device` | string | `/dev/serial/by-id/usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver_F9P-if00` | on configure | Serial port for the F9P receiver. |
| `frame_id` | string | `automatepro_gnss_position` | on configure | Frame ID for published messages. |
| `config_on_startup` | bool | `false` | on configure | Leaves receiver flash configuration unchanged at startup. |
| `rate` | double | `1.0` | on configure | Navigation output rate in Hz that the fix diagnostic expects; it must equal the receiver's rate. |
| `subscribe.rtcm` | bool | `true` | on configure | Forwards the corrections on `/sensor/gnss/correction` to the receiver. When the key is not set, the node uses `false` on HDG firmware and `true` otherwise. |
| `gpio.chipname` | string | `gpiochip0` | on configure | GPIO chip used for receiver reset recovery. |
| `gpio.line_num` | int | `134` | on configure | GPIO line used for receiver reset recovery. |
| `gpio.reset_time_s` | double | `1` | on configure | Reset pulse duration in seconds. |
| `recovery.cycle_time_s` | double | `1` | on configure | Base interval between recovery attempts in seconds; it doubles after each failed attempt up to `recovery.backoff_max_s`. |
| `recovery.backoff_max_s` | double | `60` | on configure | Longest interval between recovery attempts in seconds. |
| `recovery.gpio_pulse_limit` | int | `3` | on configure | Consecutive pulses of the shared reset line before this node stops pulsing. A pulse resets both receivers. |
| `watchdog.timeout_ms` | int | `3000` | on configure | Watchdog timeout in milliseconds. |
| `watchdog.cycle_time_ms` | int | `500` | on configure | Watchdog check interval in milliseconds. |
| `command_watchdog.enable` | bool | `true` | on configure | Polls the receiver with UBX-MON-VER to detect unanswered commands. It does not run recovery. |
| `command_watchdog.period_s` | double | `30.0` | on configure | Poll interval in seconds; must be greater than 0. |
| `command_watchdog.max_misses` | int | `3` | on configure | Consecutive unanswered polls before the "Receiver commands" diagnostic reports an error and the receiver input is flushed once; at least 1. |
| `publish.all` | bool | `false` | on configure | Default for `publish.nav.all`, `publish.rxm.all`, `publish.aid.all`, and `publish.mon.all`. Keys set explicitly keep their values. |
| `publish.fix` | bool | `true` | on configure | Enables publishing on `/sensor/gnss/position/fix`. |
| `publish.fix_velocity` | bool | `true` | on configure | Enables publishing on `/sensor/gnss/position/fix_velocity`. |
| `publish.nav.all` | bool | `false` | on configure | Default for the `publish.nav.*` keys. Keys set explicitly keep their values. |
| `publish.aid.hui` | bool | `false` | on configure | Enables AID-HUI message publishing. |
| `publish.nav.posllh` | bool | `false` | on configure | Enables NAV-POSLLH message publishing. |
| `publish.nav.posecef` | bool | `false` | on configure | Enables NAV-POSECEF message publishing. |
| `publish.nav.relposned` | bool | `false` | on configure | Keeps relative-position heading messages disabled for the position receiver. |
| `publish.nmea` | bool | `true` | on configure | Enables NMEA sentence publishing. |
| `publish.mon.hw` | bool | `true` | on configure | Enables UBX-MON-HW hardware status publishing. |
| `publish.mon.sys` | bool | `true` | on configure | Enables UBX-MON-SYS system status publishing. |
| `debug` | int | `0` | on configure | Debug verbosity; range `0-4`. |

## Configuration

**Driver**: [automatepro_gnss_driver](https://github.com/Lemvos/automatepro_gnss_driver)
**Container**: [automatepro-core-driver](https://hub.docker.com/repository/docker/lemvos/automatepro_core_driver/general)

:::info
Runtime configuration files are in the `/etc/opt/automatepro/ros` directory.
Packaged defaults are installed in `/opt/automatepro/defconfig/ros`.
The runtime files are mounted into the Docker container and used by the ROS driver.
Environment variables can be set in the `/etc/opt/automatepro/automatepro.conf` file.
:::

The runtime configuration file is:

```bash
/etc/opt/automatepro/ros/gnss_position_params.yaml
```

The packaged default source is:

```bash
/opt/automatepro/defconfig/ros/gnss_position_params.yaml
```

### ROS Configuration
```yaml
# Configuration Settings for F9P device in Moving Base Mode
/automatepro_gnss_position_node:
  ros__parameters:
    debug: 0                    # Range 0-4 (0 means no debug statements will print)

    device: /dev/serial/by-id/usb-u-blox_AG_-_www.u-blox.com_u-blox_GNSS_receiver_F9P-if00
    frame_id: automatepro_gnss_position

    config_on_startup: false    # If false, the node will not override configurations of the device on startup
                                # Device should be configured with u-center and configurations should be saved in flash
                                # Please use the configuration file provided by Lemvos

    rate: 1.0                   # [Hz] Must equal the receiver's navigation output rate

    subscribe:
      rtcm: true                # Forward the corrections on /rtcm (NTRIP, SPARTN) to the receiver

    # GPIO configuration
    gpio:
      chipname: "gpiochip0"
      line_num: 134
      reset_time_s: 1

    # Recovery configuration
    recovery:
      cycle_time_s: 1
      backoff_max_s: 60
      gpio_pulse_limit: 3

    # Watchdog configuration
    watchdog:
      timeout_ms: 3000
      cycle_time_ms: 500

    # Command watchdog configuration
    command_watchdog:
      enable: true
      period_s: 30.0          # Poll period [s], > 0
      max_misses: 3           # Consecutive unanswered polls before ERROR, >= 1

    # Enable u-blox gnss message publishers
    publish:
      all: false
      fix: true
      fix_velocity: true
      aid:
        hui: false
      nav:
        all: false
        posllh: false
        posecef: false
        relposned: false
      nmea: true
      mon:
        hw: true
        sys: true
```

:::warning[Important]
Restart the `automatepro-core-driver` Docker container after changing the configuration.
Configuration changes are applied only after the container restarts.

```bash
sudo systemctl restart automatepro-core-driver
```
:::

### Device Configuration
This section describes the configuration of the GNSS device. To explore the capabilities of the GNSS device,
refer to the [u-blox documentation](https://www.u-blox.com/en/product-resources?legacy=Current) for more details.

Check the [configuration](./configuration.mdx) section for more details.

## Automatic Recovery

The driver watches the data stream from the receiver. It checks every `watchdog.cycle_time_ms` and starts recovery when no fix has arrived for `watchdog.timeout_ms`.

Recovery runs in three steps, the least invasive first:

1. Reopen the serial connection, leaving the receiver untouched.
2. Reset the receiver in software with a UBX `CFG-RST` hot start, which keeps the battery-backed data so re-acquisition is fast.
3. Pulse the hardware reset line. This is a cold start that clears the receiver's stored data.

Each step ends by reopening the connection. The driver waits `recovery.cycle_time_s` between attempts and doubles the wait after each failed attempt, up to `recovery.backoff_max_s`.

:::info
The reset line is shared, so a pulse resets the position and the heading receiver together. Both lose their RTK fix and the heading until they re-converge. Each node stops pulsing after `recovery.gpio_pulse_limit` consecutive pulses, counting the other node's pulses as well, and resumes only once data arrives again.
:::

## Example

This example prints the latitude, longitude, and altitude by subscribing to the `/sensor/gnss/position/fix` topic.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`gnss_position.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/sensors/gnss_position.py)

    ```python
    import rclpy
    from rclpy.executors import ExternalShutdownException
    from rclpy.node import Node
    from sensor_msgs.msg import NavSatFix


    class GNSSPositionSubscriber(Node):

        def __init__(self):
            super().__init__('gnss_position_subscriber')
            self.subscription = self.create_subscription(
                NavSatFix,
                '/sensor/gnss/position/fix',
                self.listener_callback,
                10)

        def listener_callback(self, msg):
            self.get_logger().info('Latitude: %f' % msg.latitude)
            self.get_logger().info('Longitude: %f' % msg.longitude)
            self.get_logger().info('Altitude: %f' % msg.altitude)


    def main(args=None):
        rclpy.init(args=args)
        node = GNSSPositionSubscriber()
        try:
            rclpy.spin(node)
        except (KeyboardInterrupt, ExternalShutdownException):
            pass
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials gnss_position_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`gnss_position.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/sensors/gnss_position.cpp)

    ```cpp
    #include <rclcpp/rclcpp.hpp>
    #include <sensor_msgs/msg/nav_sat_fix.hpp>

    class GNSSPositionSubscriber : public rclcpp::Node
    {
    public:
      GNSSPositionSubscriber()
      : Node("gnss_position_subscriber")
      {
        subscription_ = this->create_subscription<sensor_msgs::msg::NavSatFix>(
          "/sensor/gnss/position/fix",
          10,
          std::bind(&GNSSPositionSubscriber::listener_callback, this, std::placeholders::_1));
      }

    private:
      void listener_callback(const sensor_msgs::msg::NavSatFix::SharedPtr msg)
      {
        RCLCPP_INFO(this->get_logger(), "Latitude: %f", msg->latitude);
        RCLCPP_INFO(this->get_logger(), "Longitude: %f", msg->longitude);
        RCLCPP_INFO(this->get_logger(), "Altitude: %f", msg->altitude);
      }
      rclcpp::Subscription<sensor_msgs::msg::NavSatFix>::SharedPtr subscription_;
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<GNSSPositionSubscriber>();
      rclcpp::spin(node);
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials gnss_position_node
    ```
  </TabItem>
</Tabs>


# --- analog-in.mdx ---

---
sidebar_position: 1
description: 14 analog inputs for automotive and industrial sensors, with pinout and specifications.
---
# Analog In
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import AutomatePro_AIN from './images/AutomatePro_AnalogINs.png'
import BreakoutBoard_AIN from './images/Breakout_Board_Analog_Ins.png'

## Hardware
AutomatePro comes with 14x analog inputs for measuring a range of different analog sensor types, such as automotive or industrial sensors.
### Connector Pinout

<Tabs>
  <TabItem value="Connector" label="Connector" default>

    <img src={AutomatePro_AIN} style={{width: '100%'}}/>

</TabItem>
  <TabItem value="Development Breakout Board" label="Development Breakout Board">

    <img src={BreakoutBoard_AIN} style={{width: '100%'}}/>

  </TabItem>
</Tabs>

### Analog Input Specifications
| Parameter       | Value         |
|-----------------|---------------|
| Voltage Input Range       | 0-10V (optional 4-20mA input or integrated automotive 5V pull-up on request)      |
| Sample Rate  | 33 Hz  |
| Measurement Resolution | 2.489 mV/increment (12-bit)  |
| Number of Inputs        | 14          |


## ROS API

### Publishers

| Topic | Type | Description |
|-------|------|-------------|
|`/io/ain` | [`automatepro_interfaces/msg/AnalogIn`](https://github.com/Lemvos/automatepro_interfaces/blob/master/msg/AnalogIn.msg) | Contains the states of the analog inputs. AutomatePro supports 14 analog input pins. Each input pin is referred to as `ain_XX`, where `XX` is the pin number, ranging from `01` to `14`. <br/> <br/> Input Pins: `ain_01 - ain_14` <br/> DataType: `int16` <br/> Unit: `user-defined` (default: `mV`) <br/> Min: `-32768` <br/> Max: `32767` <br/> Sample Rate: `33 Hz` |

:::tip
Each message includes a timestamp in the header, indicating when the IO-Controller collected the data.
It is recommended to use this timestamp for any time-sensitive data processing, as it ensures that transport
delays are accounted for, providing accurate timing for downstream operations.
:::

## Configuration
Analog input channels can be configured with gain, offset, and filter parameters via the IO Config service for precise scaling, calibration, and signal smoothing.
:::info
**Default Configuration:**
Unless reconfigured, all analog inputs use the following defaults:
- **Gain:** 1.0
- **Offset:** 0.0
- **Filter Coefficient:** 1.0 (no filtering)

Raw millivolt (mV) values are published without any signal processing applied.
:::

### Services

|Service | Type | Description  |
|---------|---------|---------|
|`/io/config` | [`automatepro_interfaces/srv/IOConfig`](https://github.com/Lemvos/automatepro_interfaces/blob/master/srv/IOConfig.srv) | Configure analog input parameters including gain, offset, and exponential moving average filter. Written values are saved to the IO controller flash and persist across power cycles. <br/> <br/> **Request Parameters:** <br/> `flag`: <br/> DataType: `uint8` <br/> `0` for read, `1` for write <br/> `key`: <br/> DataType: `uint16` <br/> Key associated with the value to be changed (0-65535) <br/> `val`: <br/> DataType: `float32` <br/> Corresponding value for the key <br/> <br/> **Response Parameters:** <br/> `ret_code`: <br/> DataType: `uint16` <br/> `0` on success, `1` on failure or an invalid key or flag <br/> `ret_val`: <br/> DataType: `float32` <br/> Returns the set value if successful |

### Configuration Keys

The analog input configuration uses keys in the format `1XXY` where:
- `XX` is the analog input index (01-14)
- `Y` is the parameter type:
  - `0` for gain (m)
  - `1` for offset (c)
  - `2` for exponential moving average filter
  - `9` to reset the input to the default configuration

#### Configuration Parameters

**Set Gain (m):**
- Key: `1XX0` where XX is the AIN index (01-14)
- Value: Desired gain value as float
- Example: Key `1010` sets gain for AIN_01

**Set Offset (c):**
- Key: `1XX1` where XX is the AIN index (01-14)
- Value: Desired offset value as float
- Example: Key `1011` sets offset for AIN_01

**Set Exponential Moving Average Filter:**
- Key: `1XX2` where XX is the AIN index (01-14)
- Value: Filter coefficient (0.0 - 1.0)
  - `1.0` = No filtering
  - Lower values = More filtering (slower response)
- Example: Key `1012` sets filter for AIN_01

**Reset to Defaults:**
- Key: `1XX9` where XX is the AIN index (01-14)
- Resets gain, offset, and filter of that input to the default configuration and saves it
- Example: Key `1019` resets AIN_01

:::tip[**Signal Processing Formula**]

1. **Scaling and Calibration:**
   ```
   Scaled_Value = (Raw_Value × Gain) + Offset
   ```

2. **Exponential Moving Average Filter:**
   ```
   Final_Value = Previous_Value × (1 - α) + Scaled_Value × α
   ```
   Where `α` (alpha) is the filter coefficient (0.0 - 1.0)
:::

:::warning
The final calculated value `(Raw_Value * Gain) + Offset` must not exceed the `int16` range (-32768 to 32767).
Results above 32767 are clamped to 32767.
:::
### Configuration Example

<Tabs>
  <TabItem value="CLI" label="CLI" default>
    ```bash
    # Set gain for AIN_01 to 2.0
    ros2 service call /io/config automatepro_interfaces/srv/IOConfig "{flag: 1, key: 1010, val: 2.0}"

    # Set offset for AIN_01 to 100.0
    ros2 service call /io/config automatepro_interfaces/srv/IOConfig "{flag: 1, key: 1011, val: 100.0}"

    # Set filter coefficient for AIN_01 to 0.9
    ros2 service call /io/config automatepro_interfaces/srv/IOConfig "{flag: 1, key: 1012, val: 0.9}"
    ```
  </TabItem>
</Tabs>

## Example

This example prints the analog input values at most once per second by subscribing to the `/io/ain` topic.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`analog_in.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/io/analog_in.py)

    ```python
    import rclpy
    from rclpy.executors import ExternalShutdownException
    from rclpy.node import Node
    from automatepro_interfaces.msg import AnalogIn

    LOG_PERIOD_S = 1.0


    class AnalogInSubscriber(Node):

        def __init__(self):
            super().__init__('analog_in_subscriber')
            self.subscription = self.create_subscription(
                AnalogIn,
                '/io/ain',
                self.subscriber_callback,
                10)

        def subscriber_callback(self, msg):
            self.get_logger().info(
                f'Received AnalogIn message:\n'
                f'AIN_01: {msg.ain_01}\nAIN_02: {msg.ain_02}\nAIN_03: {msg.ain_03}\n'
                f'AIN_04: {msg.ain_04}\nAIN_05: {msg.ain_05}\nAIN_06: {msg.ain_06}\n'
                f'AIN_07: {msg.ain_07}\nAIN_08: {msg.ain_08}\nAIN_09: {msg.ain_09}\n'
                f'AIN_10: {msg.ain_10}\nAIN_11: {msg.ain_11}\nAIN_12: {msg.ain_12}\n'
                f'AIN_13: {msg.ain_13}\nAIN_14: {msg.ain_14}',
                throttle_duration_sec=LOG_PERIOD_S)


    def main(args=None):
        rclpy.init(args=args)
        node = AnalogInSubscriber()
        try:
            rclpy.spin(node)
        except (KeyboardInterrupt, ExternalShutdownException):
            pass
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials analog_in_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`analog_in.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/io/analog_in.cpp)

    ```cpp
    #include <rclcpp/rclcpp.hpp>
    #include <automatepro_interfaces/msg/analog_in.hpp>

    class AnalogInSubscriber : public rclcpp::Node
    {
    public:
      AnalogInSubscriber()
      : Node("analog_in_subscriber")
      {
        subscription_ = this->create_subscription<automatepro_interfaces::msg::AnalogIn>(
          "/io/ain", 10,
          std::bind(&AnalogInSubscriber::listener_callback, this, std::placeholders::_1));
      }

    private:
      static constexpr int kLogPeriodMs = 1000;

      void listener_callback(const automatepro_interfaces::msg::AnalogIn::SharedPtr msg)
      {
        RCLCPP_INFO_THROTTLE(
          this->get_logger(), *this->get_clock(), kLogPeriodMs,
          "Received AnalogIn message:\n"
          "AIN_01: %d\nAIN_02: %d\nAIN_03: %d\n"
          "AIN_04: %d\nAIN_05: %d\nAIN_06: %d\n"
          "AIN_07: %d\nAIN_08: %d\nAIN_09: %d\n"
          "AIN_10: %d\nAIN_11: %d\nAIN_12: %d\n"
          "AIN_13: %d\nAIN_14: %d",
          msg->ain_01, msg->ain_02, msg->ain_03,
          msg->ain_04, msg->ain_05, msg->ain_06,
          msg->ain_07, msg->ain_08, msg->ain_09,
          msg->ain_10, msg->ain_11, msg->ain_12,
          msg->ain_13, msg->ain_14);
      }

      rclcpp::Subscription<automatepro_interfaces::msg::AnalogIn>::SharedPtr subscription_;
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      rclcpp::spin(std::make_shared<AnalogInSubscriber>());
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials analog_in_node
    ```
  </TabItem>
</Tabs>


# --- warning-systems.mdx ---

---
sidebar_position: 5
description: Drive outputs for warning lights and a buzzer/horn, with pinout and control.
---

# Warning Systems

## Hardware
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import AutomatePro_DOut from './images/AutomatePro_DOut.png'
import BreakoutBoard_DOut from '../connectivity/images/BreakoutBoard-MISC.png'

Warning system outputs are configured to control standard components such as warning lights and buzzers.
Two drivers are allocated for the lighting system, and one driver is designated for a warning buzzer/horn.

### Connector Pinout

<Tabs>
  <TabItem value="Connector" label="Connector" default>

    <img src={AutomatePro_DOut} style={{width: '100%'}}/>

</TabItem>
  <TabItem value="Development Breakout Board" label="Development Breakout Board">

    <img src={BreakoutBoard_DOut} style={{width: '100%'}}/>

  </TabItem>
</Tabs>

import WarningLight from './images/Warning_System.svg';
import WarningBuzzer from './images/Warning_Buzzer.svg';

### Warning Systems Specifications
<div style={{ columnCount:3, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | Parameter       | Value         |
    |-----------------|---------------|
    | On-state     | Sinks up to 24V |
    | Drive Current      | 2A  |
    | Controllability  | ON/OFF  |
    | Number of Sinks | 3          |

    <strong></strong><br />
<WarningBuzzer style={{width: 'auto', height: '270px', paddingTop: '20px'}} />
  <WarningLight style={{width: 'auto', height: '340px',paddingBottom: '10px'}}/>

  </p>
</div>
<br />


## ROS API

### Subscribers

| Topic | Type | Description |
|-------|------|-------------|
| `/io/warning_system_out` | [`automatepro_interfaces/msg/WarningSystems`](https://github.com/Lemvos/automatepro_interfaces/blob/master/msg/WarningSystems.msg) | Publish the desired states for the warning system to this topic. <br/> <br/> Inputs:<br/> `warning_system_id`: <br/> Data type: `uint8` <br/> _(Use ENUM constants defined in the message definition. Options: `WarningSystems.WARNING_BUZZER`, `WarningSystems.WARNING_LIGHT_01`, `WarningSystems.WARNING_LIGHT_02`)_ <br/> <br/> `state`: <br/> Data type: `bool` <br/> _(Use ENUM constants defined in the message definition. Options: `WarningSystems.ON`, `WarningSystems.OFF`)_ <br/> <br/> Response rate: `200 ms` |


## Example

This example switches the warning buzzer on and off every second by publishing to the `/io/warning_system_out` topic.
The IO controller keeps the last command it receives, so the example switches the buzzer off when you stop it with Ctrl+C; a node that is killed or crashes leaves the output in its last state.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`warning_system_out.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/io/warning_system_out.py)

    ```python
    import signal

    import rclpy
    from rclpy.duration import Duration
    from rclpy.node import Node
    from rclpy.signals import SignalHandlerOptions
    from automatepro_interfaces.msg import WarningSystems


    class WarningSystemsPublisher(Node):

        def __init__(self):
            super().__init__('warning_systems_publisher')
            self.publisher = self.create_publisher(WarningSystems, '/io/warning_system_out', 10)
            self.timer = self.create_timer(1.0, self.timer_callback)
            self.state = False

        def timer_callback(self):
            msg = WarningSystems()
            msg.warning_system_id = WarningSystems.WARNING_BUZZER
            msg.state = self.state
            self.publisher.publish(msg)
            self.get_logger().info(
                'Publishing WarningSystems: warning_system_id=%d, state=%d' %
                (msg.warning_system_id, msg.state))
            self.state = not self.state

        def switch_off(self):
            msg = WarningSystems()
            msg.warning_system_id = WarningSystems.WARNING_BUZZER
            msg.state = WarningSystems.OFF
            self.publisher.publish(msg)
            if self.publisher.get_subscription_count() == 0:
                self.get_logger().warn(
                    'WARNING_BUZZER off command not delivered: no subscriber on %s'
                    % self.publisher.topic_name)
                return
            if self.publisher.wait_for_all_acked(Duration(seconds=4)):
                self.get_logger().info('Switched WARNING_BUZZER off')
            else:
                self.get_logger().warn('WARNING_BUZZER off command not acknowledged')


    def main(args=None):
        # The IO controller keeps the last command, so switch the buzzer off before exiting.
        rclpy.init(args=args, signal_handler_options=SignalHandlerOptions.NO)
        signal.signal(signal.SIGTERM, signal.default_int_handler)
        node = WarningSystemsPublisher()
        try:
            rclpy.spin(node)
        except KeyboardInterrupt:
            signal.signal(signal.SIGINT, signal.SIG_IGN)
            signal.signal(signal.SIGTERM, signal.SIG_IGN)
            node.switch_off()
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials warning_system_out_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`warning_system_out.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/io/warning_system_out.cpp)

    ```cpp
    #include <chrono>
    #include <memory>
    #include <mutex>

    #include <rclcpp/rclcpp.hpp>
    #include <automatepro_interfaces/msg/warning_systems.hpp>

    class WarningSystemsPublisher : public rclcpp::Node
    {
    public:
      WarningSystemsPublisher()
      : Node("warning_systems_publisher"), state_(false)
      {
        publisher_ = this->create_publisher<automatepro_interfaces::msg::WarningSystems>(
          "/io/warning_system_out", 10);
        timer_ = this->create_wall_timer(
          std::chrono::seconds(1),
          std::bind(&WarningSystemsPublisher::timer_callback, this));
      }

      void switch_off()
      {
        std::lock_guard<std::mutex> lock(mutex_);
        stopped_ = true;
        timer_->cancel();
        auto msg = automatepro_interfaces::msg::WarningSystems();
        msg.warning_system_id = automatepro_interfaces::msg::WarningSystems::WARNING_BUZZER;
        msg.state = automatepro_interfaces::msg::WarningSystems::OFF;
        publisher_->publish(msg);
        if (publisher_->get_subscription_count() == 0) {
          RCLCPP_WARN(
            this->get_logger(), "WARNING_BUZZER off command not delivered: no subscriber on %s",
            publisher_->get_topic_name());
          return;
        }
        if (publisher_->wait_for_all_acked(std::chrono::seconds(4))) {
          RCLCPP_INFO(this->get_logger(), "Switched WARNING_BUZZER off");
        } else {
          RCLCPP_WARN(this->get_logger(), "WARNING_BUZZER off command not acknowledged");
        }
      }

    private:
      void timer_callback()
      {
        std::lock_guard<std::mutex> lock(mutex_);
        if (stopped_) {
          return;
        }
        auto msg = automatepro_interfaces::msg::WarningSystems();
        msg.warning_system_id = automatepro_interfaces::msg::WarningSystems::WARNING_BUZZER;
        msg.state = state_;
        publisher_->publish(msg);
        RCLCPP_INFO(
          this->get_logger(), "Publishing WarningSystems: warning_system_id=%d, state=%d",
          msg.warning_system_id, msg.state);
        state_ = !state_;
      }

      rclcpp::Publisher<automatepro_interfaces::msg::WarningSystems>::SharedPtr publisher_;
      rclcpp::TimerBase::SharedPtr timer_;
      bool state_;
      std::mutex mutex_;
      bool stopped_{false};
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<WarningSystemsPublisher>();
      // The IO controller keeps the last command, so switch the buzzer off before shutdown.
      std::weak_ptr<WarningSystemsPublisher> weak_node = node;
      rclcpp::contexts::get_global_default_context()->add_pre_shutdown_callback(
        [weak_node]() {
          if (auto locked_node = weak_node.lock()) {
            locked_node->switch_off();
          }
        });
      rclcpp::spin(node);
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials warning_system_out_node
    ```
  </TabItem>
</Tabs>


# --- digital-drive-out.mdx ---

---
sidebar_position: 4
description: 24 solid-state switches configurable as PWM full-bridge or half-bridge drive outputs.
---

# Digital Drive Out

## Hardware
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import AutomatePro_DDOut from './images/AutomatePro_DDOut.png'
import BreakoutBoard_DDOut from './images/Breakout_Board_Digital_Drive.png'

AutomatePro features 24 controllable solid-state switches, configurable via software as
either 6x PWM-controlled full-bridge drives or 12x half-bridges, or any combination thereof
(e.g., 2x half-bridges and 5x full-bridges, or 10x half-bridges and 1x full-bridge). The drive voltage is
configurable by setting the two ACTU_PWR pins to the desired voltage source, allowing the user to select
the voltage for the downstream actuators.
Digital drives are disabled when the E-STOP input is low. This means that when the E-STOP is activated,
all digital drive outputs will be disabled until the E-STOP signal is restored.






### Connector Pinout

<Tabs>
  <TabItem value="Connector" label="Connector" default>

    <img src={AutomatePro_DDOut} style={{width: '100%'}}/>

</TabItem>
  <TabItem value="Development Breakout Board" label="Development Breakout Board">

    <img src={BreakoutBoard_DDOut} style={{width: '100%'}}/>

  </TabItem>
</Tabs>

import Fullbridge from './images/Fullbridge.svg';
import Halfbridge from './images/Halfbridge.svg';
import FullDriveSystem from './images/Full_Drive_System.svg';


### Digital Drive Power
All digital drive outputs are powered via the ACTU_PWR pins (A57 and A60) on Connector A.
These pins must be connected to a power supply capable of sourcing the appropriate current
for the application, with a voltage range of 6-42 VDC. The voltage bus is distributed across all
digital drive outputs, requiring uniform voltage tolerance for all downstream actuators.
Each ACTU_PWR pin is rated at 40A, allowing single-pin use if the current remains below 40A.
The GND power connections on pins B59 and B62 should match the current rating of the ACTU_PWR pins.
The onboard fuses are non-resettable and limited to a maximum of 60A.

The diagram below shows the internal configuration of the Digital Drives.

<FullDriveSystem style={{width: '700px', height: 'auto'}}/>


:::warning[Important]
The breakout board is limited to 40A on ACTU_PWR and should not exceed this.
:::
### Digital Drive Full-Bridge Specifications
The digital drives full-bridge can be configured as 6x H-bridges, enabling bidirectional control of up to 6 DC motors. These are PWM-controllable with a 0-100% duty cycle range.
<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong>
    | Parameter       | Value         |
    |-----------------|---------------|
    | Voltage Range (Set by ACTU_PWR)     | 6-42V |
    | Drive Current Max      | 5A |
    | PWM controllable      | All Outputs  <br/>FULL_BRIDGE_DRIVE_01 <br/> FULL_BRIDGE_DRIVE_02 <br/> FULL_BRIDGE_DRIVE_03 <br/> FULL_BRIDGE_DRIVE_04 <br/> FULL_BRIDGE_DRIVE_05 <br/> FULL_BRIDGE_DRIVE_06  |
    | PWM Switching Frequency  | 15 kHz  |
    | Number of Full-bridges        | 6          |

    <strong></strong><br />


  <Fullbridge style={{width: '400px', height: 'auto'}}/>

  </p>
</div>
<br />

:::warning[Important]
1. Ensure ACTU_PWR is connected to an external power supply, or wire +12V_IO_OUT (pin A61) to the ACTU_PWR pin to use the onboard 12V supply.

2. Ensure that E-STOP input is high to enable digital drives. You can check this via the AutomatePro LEDs.
:::

### Digital Drive Half-Bridge Specifications
The half-bridge allows PWM controllability on all low-side drives. The first 6 high-side switches also offer PWM control,
while the remaining 7-12 function as on/off switches only.
<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong>
    | Parameter       | Value         |
    |-----------------|---------------|
    | Voltage Range (Set by ACTU_PWR)     | 6-42V |
    | Drive Current      | 5A  |
    | PWM controllable      | HALF_BRIDGE_DRIVE_01<br /> HALF_BRIDGE_DRIVE_02<br /> HALF_BRIDGE_DRIVE_03<br />HALF_BRIDGE_DRIVE_04<br />HALF_BRIDGE_DRIVE_05<br />HALF_BRIDGE_DRIVE_06 <br />HALF_BRIDGE_DRIVE_07 (only low-side switch)<br />HALF_BRIDGE_DRIVE_08 (only low-side switch)<br />HALF_BRIDGE_DRIVE_09 (only low-side switch)<br />HALF_BRIDGE_DRIVE_10 (only low-side switch)<br />HALF_BRIDGE_DRIVE_11 (only low-side switch)<br />HALF_BRIDGE_DRIVE_12 (only low-side switch)  |
    | PWM Switching Frequency  | 15 kHz  |
    | Number of Half-bridges        | 12         |

    <strong></strong><br />
  <Halfbridge style={{width: '300px', height: 'auto'}}/>

  </p>
</div>
<br />
:::warning[Important]
1. Ensure ACTU_PWR is connected to an external power supply, or wire +12V_IO_OUT (pin A61) to the ACTU_PWR pin to use the onboard 12V supply.

2. Ensure that E-STOP input is high to enable digital drives. You can check this via the AutomatePro LEDs.

:::




## ROS API

### Subscribers

| Topic | Type | Description |
|-------|------|-------------|
| `/io/digital_drive_out` | [`automatepro_interfaces`<br/>`/msg/DigitalDriveOut`](https://github.com/Lemvos/automatepro_interfaces/blob/master/msg/DigitalDriveOut.msg) | Publish the desired digital drive states to this topic. Digital drives can be configured in the modes described in the [Hardware](#hardware) section. <br/> Each digital drive output is referred to as `FUNCTION_XX`, where `FUNCTION` is the configured mode. Options are `FULL_BRIDGE_DRIVE`, `HALF_BRIDGE_DRIVE`, `LOW_SIDE_DRIVE`, and `HIGH_SIDE_DRIVE`. `XX` is the output number; ranges for each mode are listed below. <br/> <br/> `LOW_SIDE_DRIVE` and `HIGH_SIDE_DRIVE` require hardware changes. Contact support to use them. <br/> <br/> Inputs:<br/> `d_drive_pin_id`: <br/> Data type: `uint8` <br/> _(Use ENUM constants defined in the message definition. <br/> `DigitalDriveOut.FULL_BRIDGE_DRIVE_XX`: `01-06` <br/> `DigitalDriveOut.HALF_BRIDGE_DRIVE_XX`: `01-12` <br/> `DigitalDriveOut.LOW_SIDE_DRIVE_XX`: `01-12` <br/> `DigitalDriveOut.HIGH_SIDE_DRIVE_XX`: `01-12`)_  <br/> <br/> `direction`:<br/>Data type: `bool` <br/> _(Use ENUM constants defined in the message definition. <br/> `DigitalDriveOut.FORWARD` for forward <br/> `DigitalDriveOut.REVERSE` for reverse)_ <br/> <br/> `duty_cycle_percent`: <br/> Data type: `uint8` <br/> Min: `0` in percentage `%` <br/> Max: `100` in percentage `%` <br/> <br/> Response rate: `200 ms` |



## Example

This example switches `HALF_BRIDGE_DRIVE_01` between 0% and 100% duty cycle every second by publishing to the `/io/digital_drive_out` topic.
The IO controller keeps the last command it receives, so the example sets `HALF_BRIDGE_DRIVE_01` to 0% when you stop it with Ctrl+C; a node that is killed or crashes leaves the output in its last state.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`digital_drive_out.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/io/digital_drive_out.py)

    ```python
    import signal

    import rclpy
    from rclpy.duration import Duration
    from rclpy.node import Node
    from rclpy.signals import SignalHandlerOptions
    from automatepro_interfaces.msg import DigitalDriveOut


    class DigitalDriveOutPublisher(Node):

        def __init__(self):
            super().__init__('digital_drive_out_publisher')
            self.publisher = self.create_publisher(DigitalDriveOut, '/io/digital_drive_out', 10)
            self.timer = self.create_timer(1.0, self.timer_callback)
            self.duty_cycle = 0

        def timer_callback(self):
            msg = DigitalDriveOut()
            msg.d_drive_pin_id = DigitalDriveOut.HALF_BRIDGE_DRIVE_01
            msg.direction = DigitalDriveOut.FORWARD
            msg.duty_cycle_percent = self.duty_cycle
            self.publisher.publish(msg)
            self.get_logger().info(
                'Publishing DigitalDriveOut: d_drive_pin_id=%d, direction=%d, '
                'duty_cycle_percent=%d' %
                (msg.d_drive_pin_id, msg.direction, msg.duty_cycle_percent))
            self.duty_cycle = 100 if self.duty_cycle == 0 else 0

        def switch_off(self):
            msg = DigitalDriveOut()
            msg.d_drive_pin_id = DigitalDriveOut.HALF_BRIDGE_DRIVE_01
            msg.direction = DigitalDriveOut.FORWARD
            msg.duty_cycle_percent = 0
            self.publisher.publish(msg)
            if self.publisher.get_subscription_count() == 0:
                self.get_logger().warn(
                    'HALF_BRIDGE_DRIVE_01 off command not delivered: no subscriber on %s'
                    % self.publisher.topic_name)
                return
            if self.publisher.wait_for_all_acked(Duration(seconds=4)):
                self.get_logger().info('Switched HALF_BRIDGE_DRIVE_01 off')
            else:
                self.get_logger().warn('HALF_BRIDGE_DRIVE_01 off command not acknowledged')


    def main(args=None):
        # The IO controller keeps the last command, so switch the output off before exiting.
        rclpy.init(args=args, signal_handler_options=SignalHandlerOptions.NO)
        signal.signal(signal.SIGTERM, signal.default_int_handler)
        node = DigitalDriveOutPublisher()
        try:
            rclpy.spin(node)
        except KeyboardInterrupt:
            signal.signal(signal.SIGINT, signal.SIG_IGN)
            signal.signal(signal.SIGTERM, signal.SIG_IGN)
            node.switch_off()
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials digital_drive_out_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`digital_drive_out.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/io/digital_drive_out.cpp)

    ```cpp
    #include <chrono>
    #include <memory>
    #include <mutex>

    #include <rclcpp/rclcpp.hpp>
    #include <automatepro_interfaces/msg/digital_drive_out.hpp>

    class DigitalDriveOutPublisher : public rclcpp::Node
    {
    public:
      DigitalDriveOutPublisher()
      : Node("digital_drive_out_publisher"), duty_cycle_(0)
      {
        publisher_ = this->create_publisher<automatepro_interfaces::msg::DigitalDriveOut>(
          "/io/digital_drive_out", 10);
        timer_ = this->create_wall_timer(
          std::chrono::seconds(1),
          std::bind(&DigitalDriveOutPublisher::timer_callback, this));
      }

      void switch_off()
      {
        std::lock_guard<std::mutex> lock(mutex_);
        stopped_ = true;
        timer_->cancel();
        auto msg = automatepro_interfaces::msg::DigitalDriveOut();
        msg.d_drive_pin_id = automatepro_interfaces::msg::DigitalDriveOut::HALF_BRIDGE_DRIVE_01;
        msg.direction = automatepro_interfaces::msg::DigitalDriveOut::FORWARD;
        msg.duty_cycle_percent = 0;
        publisher_->publish(msg);
        if (publisher_->get_subscription_count() == 0) {
          RCLCPP_WARN(
            this->get_logger(), "HALF_BRIDGE_DRIVE_01 off command not delivered: no subscriber on %s",
            publisher_->get_topic_name());
          return;
        }
        if (publisher_->wait_for_all_acked(std::chrono::seconds(4))) {
          RCLCPP_INFO(this->get_logger(), "Switched HALF_BRIDGE_DRIVE_01 off");
        } else {
          RCLCPP_WARN(this->get_logger(), "HALF_BRIDGE_DRIVE_01 off command not acknowledged");
        }
      }

    private:
      void timer_callback()
      {
        std::lock_guard<std::mutex> lock(mutex_);
        if (stopped_) {
          return;
        }
        auto msg = automatepro_interfaces::msg::DigitalDriveOut();
        msg.d_drive_pin_id = automatepro_interfaces::msg::DigitalDriveOut::HALF_BRIDGE_DRIVE_01;
        msg.direction = automatepro_interfaces::msg::DigitalDriveOut::FORWARD;
        msg.duty_cycle_percent = duty_cycle_;
        publisher_->publish(msg);
        RCLCPP_INFO(
          this->get_logger(),
          "Publishing DigitalDriveOut: d_drive_pin_id=%d, direction=%d, duty_cycle_percent=%d",
          msg.d_drive_pin_id, msg.direction, msg.duty_cycle_percent);
        duty_cycle_ = (duty_cycle_ == 0) ? 100 : 0;
      }

      rclcpp::Publisher<automatepro_interfaces::msg::DigitalDriveOut>::SharedPtr publisher_;
      rclcpp::TimerBase::SharedPtr timer_;
      int duty_cycle_;
      std::mutex mutex_;
      bool stopped_{false};
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<DigitalDriveOutPublisher>();
      // The IO controller keeps the last command, so switch the output off before shutdown.
      std::weak_ptr<DigitalDriveOutPublisher> weak_node = node;
      rclcpp::contexts::get_global_default_context()->add_pre_shutdown_callback(
        [weak_node]() {
          if (auto locked_node = weak_node.lock()) {
            locked_node->switch_off();
          }
        });
      rclcpp::spin(node);
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials digital_drive_out_node
    ```
  </TabItem>
</Tabs>


# --- digital-out.mdx ---

---
sidebar_position: 3
description: Digital output channels with pinout and specifications.
---

# Digital Out

## Hardware
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import AutomatePro_DOut from './images/AutomatePro_DOut.png'
import BreakoutBoard_DOut from './images/Breakout_Board_Digital_Outs.png'


AutomatePro comes with 12x digital outputs for controlling external systems, from small solenoids to LEDs or small DC motors.
Two different digital outputs are available. One is set up as a high-side output (DO_H_0x), which PWMs the onboard 12V as an output.
The second is a low-side sink (DO_L_0x), which sinks up to 36V. The first four low-side channels are PWM controllable, and the final two are binary on/off switches.

### Connector Pinout

<Tabs>
  <TabItem value="Connector" label="Connector" default>

    <img src={AutomatePro_DOut} style={{width: '100%'}}/>

</TabItem>
  <TabItem value="Development Breakout Board" label="Development Breakout Board">

    <img src={BreakoutBoard_DOut} style={{width: '100%'}}/>

  </TabItem>
</Tabs>

import DOx_Highside from './images/DO_H_x.svg';
import DOx_Lowside from './images/DO_L_x.svg';

### Digital Output High-Side (DO_H_x) Specifications
There are 6x high-side digital outputs, all of which are PWM-controllable switches.
<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | Parameter       | Value         |
    |-----------------|---------------|
    | Output Voltage (On-state)     | +12V (from on-board 12V)  |
    | Drive Current      | 500mA  |
    | PWM Controllable  | All (DO_H_01 - DO_H_06)  |
    | PWM Switching Frequency  | 500Hz  |
    | Number of Outputs        | 6          |

    <strong></strong><br />
  <DOx_Highside style={{width: '400px', height: 'auto'}}/>

  </p>
</div>
<br />

### Digital Output Low-Side (DO_L_x) Specifications
There are 6x low-side digital outputs. The first four are PWM-controllable, while the final two are binary on/off switches.
<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | Parameter       | Value         |
    |-----------------|---------------|
    | On-state     | Sinks up to 36V |
    | Drive Current      |  500mA |
    | PWM Controllable  | DO_L_01 <br/>DO_L_02 <br/>DO_L_03 <br/>DO_L_04 <br/> *DO_L_05 & DO_L_06 are On/Off switches*|
    | PWM Switching Frequency  | 15 kHz  |
    | Number of Outputs        | 6          |

    <strong></strong><br />
  <DOx_Lowside style={{width: '400px', height: 'auto'}}/>

  </p>
</div>
<br />

## ROS API

### Subscribers

| Topic | Type | Description |
|-------|------|-------------|
| `/io/digital_out` | [`automatepro_interfaces/msg/DigitalOut`](https://github.com/Lemvos/automatepro_interfaces/blob/master/msg/DigitalOut.msg) | Publish the desired digital output states to this topic. AutomatePro supports 12 digital output pins (6 high-side and 6 low-side). Each output pin is referred to as `DIGITAL_OUT_H_XX` or `DIGITAL_OUT_L_XX`, where `H/L` refers to `High Side/Low Side` and `XX` is the pin number, ranging from `01` to `06`. <br/> <br/> `d_out_pin_id`: <br/> Data type: `uint8` <br/> (Use ENUM constants defined in the message definition. `DigitalOut.DIGITAL_OUT_H_XX`: `01-06` <br/> `DigitalOut.DIGITAL_OUT_L_XX`: `01-06`) <br/> <br/> `duty_cycle_percent`: <br/> Data type: `uint8` <br/> Min: `0` in percentage `%` <br/> Max: `100` in percentage `%` <br/> `DIGITAL_OUT_H_03` to `DIGITAL_OUT_H_06` and `DIGITAL_OUT_L_01` to `DIGITAL_OUT_L_04` cap at `99`; `DIGITAL_OUT_L_05` and `DIGITAL_OUT_L_06` switch fully on for any value above `0`. <br/> <br/> Response rate: `200 ms` |


## Example

This example steps the duty cycle of Digital Out 01 through 0%, 50%, 100%, and 50%, one step per second, by publishing to the `/io/digital_out` topic.
The IO controller keeps the last command it receives, so the example sets Digital Out 01 to 0% when you stop it with Ctrl+C; a node that is killed or crashes leaves the output in its last state.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`digital_out.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/io/digital_out.py)

    ```python
    import signal

    import rclpy
    from rclpy.duration import Duration
    from rclpy.node import Node
    from rclpy.signals import SignalHandlerOptions
    from automatepro_interfaces.msg import DigitalOut


    class DigitalOutPublisher(Node):

        def __init__(self):
            super().__init__('digital_out_publisher')
            self.publisher = self.create_publisher(DigitalOut, '/io/digital_out', 10)
            self.timer = self.create_timer(1.0, self.timer_callback)
            self.duty_cycle_sequence = [0, 50, 100, 50]
            self.sequence_index = 0

        def timer_callback(self):
            msg = DigitalOut()
            msg.d_out_pin_id = DigitalOut.DIGITAL_OUT_H_01
            msg.duty_cycle_percent = self.duty_cycle_sequence[self.sequence_index]
            self.publisher.publish(msg)
            self.get_logger().info('Publishing: "%s"' % msg)
            self.sequence_index = (self.sequence_index + 1) % len(self.duty_cycle_sequence)

        def switch_off(self):
            msg = DigitalOut()
            msg.d_out_pin_id = DigitalOut.DIGITAL_OUT_H_01
            msg.duty_cycle_percent = 0
            self.publisher.publish(msg)
            if self.publisher.get_subscription_count() == 0:
                self.get_logger().warn(
                    'DIGITAL_OUT_H_01 off command not delivered: no subscriber on %s'
                    % self.publisher.topic_name)
                return
            if self.publisher.wait_for_all_acked(Duration(seconds=4)):
                self.get_logger().info('Switched DIGITAL_OUT_H_01 off')
            else:
                self.get_logger().warn('DIGITAL_OUT_H_01 off command not acknowledged')


    def main(args=None):
        # The IO controller keeps the last command, so switch the output off before exiting.
        rclpy.init(args=args, signal_handler_options=SignalHandlerOptions.NO)
        signal.signal(signal.SIGTERM, signal.default_int_handler)
        node = DigitalOutPublisher()
        try:
            rclpy.spin(node)
        except KeyboardInterrupt:
            signal.signal(signal.SIGINT, signal.SIG_IGN)
            signal.signal(signal.SIGTERM, signal.SIG_IGN)
            node.switch_off()
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials digital_out_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`digital_out.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/io/digital_out.cpp)

    ```cpp
    #include <chrono>
    #include <memory>
    #include <mutex>
    #include <vector>

    #include <rclcpp/rclcpp.hpp>
    #include <automatepro_interfaces/msg/digital_out.hpp>

    class DigitalOutPublisher : public rclcpp::Node
    {
    public:
      DigitalOutPublisher()
      : Node("digital_out_publisher"),
        duty_cycle_sequence_{0, 50, 100, 50},
        sequence_index_(0)
      {
        publisher_ = this->create_publisher<automatepro_interfaces::msg::DigitalOut>(
          "/io/digital_out",
          10);
        timer_ = this->create_wall_timer(
          std::chrono::seconds(1),
          std::bind(&DigitalOutPublisher::timer_callback, this));
      }

      void switch_off()
      {
        std::lock_guard<std::mutex> lock(mutex_);
        stopped_ = true;
        timer_->cancel();
        auto msg = automatepro_interfaces::msg::DigitalOut();
        msg.d_out_pin_id = automatepro_interfaces::msg::DigitalOut::DIGITAL_OUT_H_01;
        msg.duty_cycle_percent = 0;
        publisher_->publish(msg);
        if (publisher_->get_subscription_count() == 0) {
          RCLCPP_WARN(
            this->get_logger(), "DIGITAL_OUT_H_01 off command not delivered: no subscriber on %s",
            publisher_->get_topic_name());
          return;
        }
        if (publisher_->wait_for_all_acked(std::chrono::seconds(4))) {
          RCLCPP_INFO(this->get_logger(), "Switched DIGITAL_OUT_H_01 off");
        } else {
          RCLCPP_WARN(this->get_logger(), "DIGITAL_OUT_H_01 off command not acknowledged");
        }
      }

    private:
      void timer_callback()
      {
        std::lock_guard<std::mutex> lock(mutex_);
        if (stopped_) {
          return;
        }
        auto msg = automatepro_interfaces::msg::DigitalOut();
        msg.d_out_pin_id = automatepro_interfaces::msg::DigitalOut::DIGITAL_OUT_H_01;
        msg.duty_cycle_percent = duty_cycle_sequence_[sequence_index_];
        publisher_->publish(msg);
        RCLCPP_INFO(
          this->get_logger(), "Publishing: d_out_pin_id=%d, duty_cycle_percent=%d", msg.d_out_pin_id,
          msg.duty_cycle_percent);

        sequence_index_ = (sequence_index_ + 1) % duty_cycle_sequence_.size();
      }

      rclcpp::Publisher<automatepro_interfaces::msg::DigitalOut>::SharedPtr publisher_;
      rclcpp::TimerBase::SharedPtr timer_;
      std::vector<int> duty_cycle_sequence_;
      size_t sequence_index_;
      std::mutex mutex_;
      bool stopped_{false};
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<DigitalOutPublisher>();
      // The IO controller keeps the last command, so switch the output off before shutdown.
      std::weak_ptr<DigitalOutPublisher> weak_node = node;
      rclcpp::contexts::get_global_default_context()->add_pre_shutdown_callback(
        [weak_node]() {
          if (auto locked_node = weak_node.lock()) {
            locked_node->switch_off();
          }
        });
      rclcpp::spin(node);
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials digital_out_node
    ```
  </TabItem>
</Tabs>


# --- digital-in.mdx ---

---
sidebar_position: 2
description: Digital input channels with pinout and specifications.
---

# Digital In

## Hardware
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';
import AutomatePro_DIN from './images/AutomatePro_DigitalIn.png'
import BreakoutBoard_DIN from './images/BreakoutBoard_DI.png'


The AutomatePro comes with 10x digital inputs for checking the binary state of external systems. It is designed to work with a wide range of different sensors and switches.
### Connector Pinout

<Tabs>
  <TabItem value="Connector" label="Connector" default>

    <img src={AutomatePro_DIN} style={{width: '100%'}}/>

</TabItem>
  <TabItem value="Development Breakout Board" label="Development Breakout Board">

    <img src={BreakoutBoard_DIN} style={{width: '100%'}}/>

  </TabItem>
</Tabs>

import Digital_Input from './images/DIN_x.svg';

### Digital Input Specifications
<div style={{ columnCount: 2, columnGap: '0px' }}>
  <p>
    <strong></strong><br />
        | Parameter       | Value         |
        |-----------------|---------------|
        | High Voltage State      | 5-24V  |
        | Low Voltage State      | &lt;2V  |
        | Input Impedance      | 2kΩ  |
        | Sample Rate  | 33 Hz  |
        | Number of Inputs        | 10          |

    <strong></strong><br />
  <Digital_Input style={{width: '400px', height: 'auto'}}/>

  </p>
</div>
<br />




## ROS API

### Publishers

| Topic | Type | Description |
|-------|------|-------------|
|`/io/din` | [`automatepro_interfaces/msg/DigitalIn`](https://github.com/Lemvos/automatepro_interfaces/blob/master/msg/DigitalIn.msg) | Contains the states of the digital inputs. <br/> Published once when the IO controller starts, then only on state change or when requested. <br/> AutomatePro supports 10 digital input pins. Each input pin is referred to as `din_XX`, where `XX` is the pin number, ranging from `01` to `10`. <br/> <br/> Input Pins: `din_01`-`din_10` <br/> DataType: `bool` <br/> Inputs are checked approximately every 30 ms. |

### Services

|Service | Type | Description  |
|---------|---------|---------|
|`/io/din/request` |  [`automatepro_interfaces/srv/ReqDigitalIn`](https://github.com/Lemvos/automatepro_interfaces/blob/master/srv/ReqDigitalIn.srv) | Request to send the current state of the digital inputs. When requested, current states will be published to `/io/din`. |
|`/io/config` | [`automatepro_interfaces/srv/IOConfig`](https://github.com/Lemvos/automatepro_interfaces/blob/master/srv/IOConfig.srv) | Configure digital input parameters such as state inversion. Written values are saved to the IO controller flash and persist across power cycles. <br/> <br/> **Request Parameters:** <br/> `flag`: <br/> DataType: `uint8` <br/> `0` for read, `1` for write <br/> `key`: <br/> DataType: `uint16` <br/> Key associated with the value to be changed (0-65535) <br/> `val`: <br/> DataType: `float32` <br/> Corresponding value for the key <br/> <br/> **Response Parameters:** <br/> `ret_code`: <br/> DataType: `uint16` <br/> `0` on success, `1` on failure or an invalid key or flag <br/> `ret_val`: <br/> DataType: `float32` <br/> Returns the set value if successful |

### Configuration Keys

The digital input configuration uses keys in the format `3XXY` where:
- `XX` is the digital input index (01-10)
- `Y` is the parameter type:
    - `0`: State Inversion

#### Configuration Parameters

**Set State Inversion:**
- Key: `3XX0` where XX is the DIN index (01-10)
- Value: 0 for non-inverted, 1 for inverted
- Example: Key `3010` sets inversion for DIN_01

:::tip
It is recommended to request the states of the digital inputs by calling the service,
immediately after subscribing to `/io/din` to ensure you have the most up-to-date information.
:::


## Example

This example requests the current state of the digital inputs through the `/io/din/request` service and prints each change by subscribing to the `/io/din` topic.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`digital_in.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/io/digital_in.py)

    ```python
    import rclpy
    from rclpy.executors import ExternalShutdownException
    from rclpy.node import Node
    from rclpy.signals import SignalHandlerOptions
    from automatepro_interfaces.msg import DigitalIn
    from automatepro_interfaces.srv import ReqDigitalIn


    class DigitalInSubscriber(Node):

        def __init__(self):
            super().__init__('digital_in_subscriber')
            self.subscription = self.create_subscription(
                DigitalIn,
                '/io/din',
                self.listener_callback,
                10)
            self.client = self.create_client(ReqDigitalIn, '/io/din/request')

        def listener_callback(self, msg):
            self.get_logger().info('Received DigitalIn message: %s' % str([
                msg.din_01, msg.din_02, msg.din_03, msg.din_04, msg.din_05,
                msg.din_06, msg.din_07, msg.din_08, msg.din_09, msg.din_10]))

        def request_state(self):
            while not self.client.wait_for_service(timeout_sec=1.0):
                self.get_logger().info('service not available, waiting again...')
            request = ReqDigitalIn.Request()
            self.future = self.client.call_async(request)
            self.future.add_done_callback(self.service_callback)

        def service_callback(self, future):
            try:
                response = future.result()
                self.get_logger().info('Service response received: success=%s' % response.success)
            except Exception as e:
                self.get_logger().info('Service call failed %r' % (e,))


    def main(args=None):
        rclpy.init(args=args, signal_handler_options=SignalHandlerOptions.SIGINT)
        node = DigitalInSubscriber()
        try:
            node.request_state()
            rclpy.spin(node)
        except (KeyboardInterrupt, ExternalShutdownException):
            pass
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials digital_in_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`digital_in.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/io/digital_in.cpp)

    ```cpp
    #include <rclcpp/rclcpp.hpp>
    #include <automatepro_interfaces/msg/digital_in.hpp>
    #include <automatepro_interfaces/srv/req_digital_in.hpp>

    class DigitalInSubscriber : public rclcpp::Node
    {
    public:
      DigitalInSubscriber()
      : Node("digital_in_subscriber")
      {
        subscription_ = this->create_subscription<automatepro_interfaces::msg::DigitalIn>(
          "/io/din", 10,
          std::bind(&DigitalInSubscriber::listener_callback, this, std::placeholders::_1));

        client_ = this->create_client<automatepro_interfaces::srv::ReqDigitalIn>("/io/din/request");
        request_state();
      }

    private:
      void listener_callback(const automatepro_interfaces::msg::DigitalIn::SharedPtr msg) const
      {
        RCLCPP_INFO(
          this->get_logger(), "Received DigitalIn message: %d %d %d %d %d %d %d %d %d %d",
          msg->din_01, msg->din_02, msg->din_03, msg->din_04, msg->din_05,
          msg->din_06, msg->din_07, msg->din_08, msg->din_09, msg->din_10);
      }

      void request_state()
      {
        while (!client_->wait_for_service(std::chrono::seconds(1))) {
          if (!rclcpp::ok()) {
            return;
          }
          RCLCPP_INFO(this->get_logger(), "service not available, waiting again...");
        }

        auto request = std::make_shared<automatepro_interfaces::srv::ReqDigitalIn::Request>();
        using ServiceResponseFuture =
          rclcpp::Client<automatepro_interfaces::srv::ReqDigitalIn>::SharedFuture;
        auto response_received_callback = [this](ServiceResponseFuture future) {
            auto response = future.get();
            if (response->success) {
              RCLCPP_INFO(
                this->get_logger(), "Service response received: success= %d", response->success);
            } else {
              RCLCPP_ERROR(this->get_logger(), "Service call failed");
            }
          };

        auto result = client_->async_send_request(request, response_received_callback);
      }

      rclcpp::Subscription<automatepro_interfaces::msg::DigitalIn>::SharedPtr subscription_;
      rclcpp::Client<automatepro_interfaces::srv::ReqDigitalIn>::SharedPtr client_;
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<DigitalInSubscriber>();
      if (rclcpp::ok()) {
        rclcpp::spin(node);
      }
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials digital_in_node
    ```
  </TabItem>
</Tabs>


# --- flashing.mdx ---

---
sidebar_position: 3
description: Access the flashing port and reflash the AutomatePro firmware.
---

# Flashing

## Accessing and Reinstalling the Breather Vent

import AMP_Flash_INSTALL from './images/AMP-Flashing.PNG'
import Debugger from './images/Debugger.png'

<figure style={{ textAlign: 'center' }}>
  <img src={AMP_Flash_INSTALL} alt="AutomatePro Flashing Process" style={{ width: '60%' }} />
  <figcaption>Accessing Flashing Port</figcaption>
</figure>

1. To access the flashing port, the breather vent (1) must first be removed. To remove it, turn the breather vent by hand until it is fully detached.
2. Once removed, insert the small adapter PCB.
3. Flash the AutomatePro image by following the NVIDIA [Flashing Support](https://docs.nvidia.com/jetson/archives/r36.5/DeveloperGuide/SD/FlashingSupport.html) guide for Jetson Linux 36.5 (JetPack 6.2.2).
4. After flashing is complete, ensure there is sufficient grease on the breather vent O-ring.
5. Reinstall the breather vent by hand-tightening it.

:::info
AutomatePro needs its own flash image, because the image for the NVIDIA developer kit does not configure the AutomatePro pins. The adapter PCB is a cable for the serial connection with reset and recovery buttons. Contact Lemvos for the AutomatePro flash image and the adapter PCB cable.

<figure style={{ textAlign: 'center' }}>
  <img src={Debugger} alt="Flashing adapter PCB with serial connector, RX/TX/RESET pads and pin header" style={{ width: '45%' }} />
  <figcaption>Flashing adapter PCB</figcaption>
</figure>
:::

:::tip
To put a running AutomatePro into recovery mode from the command line, run:

```bash
sudo reboot --force forced-recovery
```
:::


# --- estop.mdx ---

---
sidebar_position: 1
description: E-STOP hardware paths and how to verify emergency-stop behavior on the device.
---

# E-STOP
## Hardware

The AutomatePro features an onboard E-STOP input, allowing it to read the state of an external E-STOP.
While the E-STOP state disables the Digital Drives, its primary function is as an input and it has not
been designed to meet any functional safety standards.

The E-STOP input is located on Pin A5 (main connector A) and requires an input voltage ranging from 5-24VDC.
If the E-STOP pin does not need to be sensed, it must be connected to the onboard 12V_IO supply.

import EstopHardwareDiagram from './images/estop-hardware-diagram.png'

<figure style={{ textAlign: 'center' }}>
  <img src={EstopHardwareDiagram} alt="E-STOP hardware signal path" style={{ width: '90%' }} />
  <figcaption>E-STOP signal path: the external button and the Jetson software E-STOP are ANDed before gating the digital drives</figcaption>
</figure>

## Software Interface

E-STOP is a hardware function: the `E_STOP` signal gates the digital-drive drivers directly.

- **Release E-STOP**:

  ```bash
  sudo gpioset --mode=exit $(sudo gpiofind n_e_stop)=1
  ```

  `automatepro-io-agent.service` releases the software E-STOP each time it starts.

- **Read E-STOP status**:

  ```bash
  sudo gpioget $(sudo gpiofind n_e_stop-fb)
  ```

  Returns `0` when the E-STOP is active (button pressed, digital drives disabled) and `1` when the E-STOP is released (digital drives enabled).


# --- io-controller.mdx ---

---
sidebar_position: 2
description: IO controller diagnostics — onboard voltage and current monitoring, message fields, and firmware fault codes.
---

# IO Controller
## Hardware
The AutomatePro is equipped with comprehensive onboard current and voltage monitoring systems.
This reduces the need for external sensors and enables effective downstream monitoring,
facilitating early detection of potential issues. The monitored power supply diagram is shown below.

import AutomatePro_Hardware_Diagram_PSU from '../../images/system-overview/AutomatePro_Hardware_Diagram_PSU.png'

<img src={AutomatePro_Hardware_Diagram_PSU} alt="AutomatePro power supply diagram" style={{width: '100%'}}/>

## ROS API

#### Node: `io_controller`

The IO controller topics and services use the default reliable QoS.

### Publishers
| Topic | Type | Description |
|-------|------|-------------|
| `/diagnostic/io_controller_hw` | [`automatepro_interfaces`<br/>`/msg/IOControllerDiagnostic`](https://github.com/Lemvos/automatepro_interfaces/blob/master/msg/IOControllerDiagnostic.msg) | Hardware and board diagnostics, including rail voltages and currents, power-good states, digital-drive faults, and board temperature. Published every second; the values are smoothed with an exponential moving average (factor 0.8). |
| `/diagnostic/io_controller_fw` | [`automatepro_interfaces`<br/>`/msg/IOFirmwareDiagnostic`](https://github.com/Lemvos/automatepro_interfaces/blob/master/msg/IOFirmwareDiagnostic.msg) | Firmware diagnostics, including controller uptime and fault codes. |

`IOControllerDiagnostic` publishes these fields:

| Field | Type | Description |
|-------|------|-------------|
| `header` | `std_msgs/Header` | Message timestamp; the frame ID is `io`. |
| `vbatt_voltage_monitor` | `float32` | Battery voltage in V. |
| `v12_io_smps_current_monitor` | `float32` | 12V IO SMPS current in A. |
| `v12_io_smps_voltage_monitor` | `float32` | 12V IO SMPS voltage in V. |
| `main_sbc_smps_current_monitor` | `float32` | Main SBC SMPS current in A. |
| `main_sbc_smps_voltage_monitor` | `float32` | Main SBC SMPS voltage in V. |
| `v5_io_smps_voltage_monitor` | `float32` | 5V IO SMPS voltage in V. |
| `v5_io_smps_current_monitor` | `float32` | 5V IO SMPS current in A. |
| `amp_total_power_monitor` | `float32` | Main SBC power (main SBC SMPS voltage times current) in W. |
| `v12_io_power_good` | `bool` | 12V IO rail power-good state. |
| `v5_io_power_good` | `bool` | 5V IO rail power-good state. |
| `v3_3_io_power_good` | `bool` | 3.3V IO rail power-good state. |
| `main_sbc_power_good` | `bool` | Main SBC rail power-good state. |
| `v5_sbc_power_good` | `bool` | 5V SBC rail power-good state. |
| `v3_3_sbc_power_good` | `bool` | 3.3V SBC rail power-good state. |
| `v1_8_sbc_power_good` | `bool` | 1.8V SBC rail power-good state. |
| `digital_drive_fault_1` | `bool` | Digital-drive fault 1 state. |
| `digital_drive_fault_2` | `bool` | Digital-drive fault 2 state. |
| `digital_drive_fault_3` | `bool` | Digital-drive fault 3 state. |
| `digital_drive_fault_4` | `bool` | Digital-drive fault 4 state. |
| `board_temp` | `int8` | Board temperature in degrees Celsius. |

`IOFirmwareDiagnostic` publishes these fields:

| Field | Type | Description |
|-------|------|-------------|
| `header` | `std_msgs/Header` | Message timestamp; the frame ID is `io`. |
| `uptime` | `uint32` | IO controller firmware uptime in seconds. |
| `fault_code` | `uint8[10]` | Firmware fault-code array. |

### Parameters

All parameters are read-only and report the hardware and firmware of the IO controller.

| Parameter | Type | Description |
|-----------|------|-------------|
| `hardware.version.major` | int | Hardware major version. |
| `hardware.version.minor` | int | Hardware minor version. |
| `hardware.uuid_1` to `hardware.uuid_4` | int | Hardware unique ID, in four parts. |
| `hardware.config` | int | Hardware configuration. |
| `firmware.version.major` | int | Firmware major version. |
| `firmware.version.minor` | int | Firmware minor version. |
| `firmware.version.patch` | int | Firmware patch version. |

<details>
  <summary>Developer Notes: IO controller CLI</summary>

The installer provides `/usr/sbin/io-controller`, which controls the IO controller MCU from the compute module. Every command needs root: without it, the command exits with status `77` and changes nothing. `io-controller --help` works for any user and prints the usage.

| Command | Action |
|---------|--------|
| `io-controller reset` | Resets the IO controller MCU. `automatepro-io-agent.service` runs it before each start. |
| `io-controller normal-mode` | Sets the MCU to normal mode and resets it. |
| `io-controller flashing-mode` | Sets the MCU to flashing mode. |
| `io-controller flash <path/to/hex> [options]` | Sets flashing mode, writes the firmware hex file over UART, and returns the MCU to normal mode, also when writing fails. Without options, it runs `rfp-cli` with `-p -v` (program, then verify); options you give replace them. |
| `io-controller install <path/to/tgz>` | Installs the Renesas flash programmer CLI from a `.tgz` archive into `/opt/automatepro/bin`. |

The reset line depends on the hardware version. `io-controller` gets it from `automatepro-info --hw-version`, which reads the carrier board EEPROM and then `/etc/opt/automatepro/automatepro.conf`. When neither gives a version, `io-controller` uses version 1.1 and prints `HW_VER_MAJOR and HW_VER_MINOR are not set; using hardware version 1.1.` `HW_VER_MAJOR` and `HW_VER_MINOR` set in the environment of the command take precedence. An unsupported version, or only one of the two variables, makes `io-controller` exit with status `1` before it touches a GPIO line. When the version in use differs from the version in a valid carrier board EEPROM, `io-controller` prints a warning and logs it to the journal; read it with `journalctl -t io-controller -p warning`. `automatepro-io-agent.service` removes both variables from its environment, so the EEPROM and then the configuration file decide there.

Exit status:

| Status | Meaning |
|--------|---------|
| `0` | The command finished, or `--help` printed the usage. |
| `1` | No command, an unknown command, `flash` or `install` without a file, or an unsupported hardware version. |
| `77` | Not run as root. |

`flash` otherwise exits with the status of `rfp-cli`, `install` with the status of `tar`, and `reset`, `normal-mode`, and `flashing-mode` with the status of their last `gpioset`.

</details>

## Example

This example prints diagnostic information about the IO controller by subscribing to the `/diagnostic/io_controller_hw` topic.
The tutorial package is available in the [AutomatePro tutorials repository](https://github.com/Lemvos/automatepro_tutorials), and its README explains how to [build and run the examples](https://github.com/Lemvos/automatepro_tutorials#installation).

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

<Tabs>
  <TabItem value="Python" label="Python" default>
    **Source:** [`io_controller.py`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_python_tutorials/automatepro_python_tutorials/diagnostics/io_controller.py)

    ```python
    import rclpy
    from rclpy.executors import ExternalShutdownException
    from rclpy.node import Node
    from automatepro_interfaces.msg import IOControllerDiagnostic


    class IOControllerDiagnosticSubscriber(Node):

        def __init__(self):
            super().__init__('io_controller_diagnostic_subscriber')
            self.subscription = self.create_subscription(
                IOControllerDiagnostic,
                '/diagnostic/io_controller_hw',
                self.listener_callback,
                10)

        def listener_callback(self, msg):
            self.get_logger().info('Received IOControllerDiagnostic message:')
            self.get_logger().info(f'Battery Voltage: {msg.vbatt_voltage_monitor:.3f} V')
            self.get_logger().info(f'12V IO SMPS Current: {msg.v12_io_smps_current_monitor:.3f} A')
            self.get_logger().info(f'12V IO SMPS Voltage: {msg.v12_io_smps_voltage_monitor:.3f} V')
            self.get_logger().info(f'Main SBC SMPS Current: {msg.main_sbc_smps_current_monitor:.3f} A')
            self.get_logger().info(f'Main SBC SMPS Voltage: {msg.main_sbc_smps_voltage_monitor:.3f} V')
            self.get_logger().info(f'5V IO SMPS Voltage: {msg.v5_io_smps_voltage_monitor:.3f} V')
            self.get_logger().info(f'5V IO SMPS Current: {msg.v5_io_smps_current_monitor:.3f} A')
            self.get_logger().info(f'Main SBC Power: {msg.amp_total_power_monitor:.3f} W')
            self.get_logger().info(f'12V IO Power Good: {msg.v12_io_power_good}')
            self.get_logger().info(f'5V IO Power Good: {msg.v5_io_power_good}')
            self.get_logger().info(f'3.3V IO Power Good: {msg.v3_3_io_power_good}')
            self.get_logger().info(f'Main SBC Power Good: {msg.main_sbc_power_good}')
            self.get_logger().info(f'5V SBC Power Good: {msg.v5_sbc_power_good}')
            self.get_logger().info(f'3.3V SBC Power Good: {msg.v3_3_sbc_power_good}')
            self.get_logger().info(f'1.8V SBC Power Good: {msg.v1_8_sbc_power_good}')
            self.get_logger().info(f'Motor Drive Fault 1: {msg.digital_drive_fault_1}')
            self.get_logger().info(f'Motor Drive Fault 2: {msg.digital_drive_fault_2}')
            self.get_logger().info(f'Motor Drive Fault 3: {msg.digital_drive_fault_3}')
            self.get_logger().info(f'Motor Drive Fault 4: {msg.digital_drive_fault_4}')
            self.get_logger().info(f'Board Temperature: {msg.board_temp} °C')


    def main(args=None):
        rclpy.init(args=args)
        node = IOControllerDiagnosticSubscriber()
        try:
            rclpy.spin(node)
        except (KeyboardInterrupt, ExternalShutdownException):
            pass
        finally:
            node.destroy_node()
            rclpy.try_shutdown()


    if __name__ == '__main__':
        main()
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_python_tutorials io_controller_diagnostic_node
    ```
  </TabItem>
  <TabItem value="C++" label="C++">
    **Source:** [`io_controller.cpp`](https://github.com/Lemvos/automatepro_tutorials/blob/v1.1.1/automatepro_cpp_tutorials/src/diagnostics/io_controller.cpp)

    ```cpp
    #include <rclcpp/rclcpp.hpp>
    #include <automatepro_interfaces/msg/io_controller_diagnostic.hpp>

    class IOControllerDiagnosticSubscriber : public rclcpp::Node
    {
    public:
      IOControllerDiagnosticSubscriber()
      : Node("io_controller_diagnostic_subscriber")
      {
        subscription_ = this->create_subscription<automatepro_interfaces::msg::IOControllerDiagnostic>(
          "/diagnostic/io_controller_hw", 10,
          std::bind(&IOControllerDiagnosticSubscriber::listener_callback, this, std::placeholders::_1));
      }

    private:
      void listener_callback(const automatepro_interfaces::msg::IOControllerDiagnostic::SharedPtr msg)
      const
      {
        RCLCPP_INFO(this->get_logger(), "Received IOControllerDiagnostic message");
        RCLCPP_INFO(this->get_logger(), "Battery Voltage: %.3f V", msg->vbatt_voltage_monitor);
        RCLCPP_INFO(
          this->get_logger(), "12V IO SMPS Current: %.3f A",
          msg->v12_io_smps_current_monitor);
        RCLCPP_INFO(
          this->get_logger(), "12V IO SMPS Voltage: %.3f V",
          msg->v12_io_smps_voltage_monitor);
        RCLCPP_INFO(
          this->get_logger(), "Main SBC SMPS Current: %.3f A", msg->main_sbc_smps_current_monitor);
        RCLCPP_INFO(
          this->get_logger(), "Main SBC SMPS Voltage: %.3f V", msg->main_sbc_smps_voltage_monitor);
        RCLCPP_INFO(this->get_logger(), "5V IO SMPS Voltage: %.3f V", msg->v5_io_smps_voltage_monitor);
        RCLCPP_INFO(this->get_logger(), "5V IO SMPS Current: %.3f A", msg->v5_io_smps_current_monitor);
        RCLCPP_INFO(this->get_logger(), "Main SBC Power: %.3f W", msg->amp_total_power_monitor);
        RCLCPP_INFO(this->get_logger(), "12V IO Power Good: %d", msg->v12_io_power_good);
        RCLCPP_INFO(this->get_logger(), "5V IO Power Good: %d", msg->v5_io_power_good);
        RCLCPP_INFO(this->get_logger(), "3.3V IO Power Good: %d", msg->v3_3_io_power_good);
        RCLCPP_INFO(this->get_logger(), "Main SBC Power Good: %d", msg->main_sbc_power_good);
        RCLCPP_INFO(this->get_logger(), "5V SBC Power Good: %d", msg->v5_sbc_power_good);
        RCLCPP_INFO(this->get_logger(), "3.3V SBC Power Good: %d", msg->v3_3_sbc_power_good);
        RCLCPP_INFO(this->get_logger(), "1.8V SBC Power Good: %d", msg->v1_8_sbc_power_good);
        RCLCPP_INFO(this->get_logger(), "Motor Drive Fault 1: %d", msg->digital_drive_fault_1);
        RCLCPP_INFO(this->get_logger(), "Motor Drive Fault 2: %d", msg->digital_drive_fault_2);
        RCLCPP_INFO(this->get_logger(), "Motor Drive Fault 3: %d", msg->digital_drive_fault_3);
        RCLCPP_INFO(this->get_logger(), "Motor Drive Fault 4: %d", msg->digital_drive_fault_4);
        RCLCPP_INFO(this->get_logger(), "Board Temperature: %d °C", msg->board_temp);
      }

      rclcpp::Subscription<automatepro_interfaces::msg::IOControllerDiagnostic>::SharedPtr
        subscription_;
    };

    int main(int argc, char * argv[])
    {
      rclcpp::init(argc, argv);
      auto node = std::make_shared<IOControllerDiagnosticSubscriber>();
      rclcpp::spin(node);
      rclcpp::shutdown();
      return 0;
    }
    ```

    Run the node using the following command:

    ```bash
    ros2 run automatepro_cpp_tutorials io_controller_diagnostic_node
    ```
  </TabItem>
</Tabs>


# --- software-services.mdx ---

---
description: Install, update, and manage AutomatePro packages and services.
---
# Software Management

AutomatePro software is managed with Debian packages, systemd services, Docker Compose stacks, and ROS 2 configuration files in `/etc/opt/automatepro`.

## Install or Update AutomatePro

AutomatePro systems are normally installed from the Lemvos AutomatePro package registry.

:::info
Registry access may require a Cloudsmith API key provided by Lemvos.
:::

1. Add the AutomatePro package repository:

   ```bash
   curl -1sLf 'https://dl.cloudsmith.io/API_KEY/lemvos/automatepro/setup.deb.sh' | sudo -E bash
   ```

2. Install the base package together with the GMSL2 camera package of your camera board. On a unit with the four-camera board, run:

   ```bash
   sudo apt update
   sudo apt install automatepro-installer automatepro-gmsl2-quad-$(uname -r)
   ```

   On a unit with the two-camera board, run:

   ```bash
   sudo apt update
   sudo apt install automatepro-installer automatepro-gmsl2-dual-$(uname -r)
   ```

The base `automatepro-installer` package depends on `automatepro-installer-connectivity`, which lets NetworkManager and ModemManager manage the 5G modem; see [5G](../connectivity/5g.mdx). It also depends on one GMSL2 camera package, `automatepro-gmsl2-quad-<kernel>` for the four-camera board or `automatepro-gmsl2-dual-<kernel>` for the two-camera board, where `<kernel>` is the running kernel that `uname -r` prints. Both packages satisfy that dependency and apt does not promise which one it picks, so name the package of your board. The base package also recommends `automatepro-l4t-patches-r36.5.0`, the patched GStreamer camera elements that the camera driver uses.

To update an installed system, run:

```bash
sudo automatepro-upgrade
```

The command upgrades every installed package from the AutomatePro package registry, together with the new dependencies they need, and leaves ROS, Ubuntu, and NVIDIA packages as they are. It runs as the transient `automatepro-upgrade` service and follows the journal of that service, so the upgrade continues when your SSH session drops, and Ctrl+C stops following the journal, not the upgrade. A second upgrade is refused while one runs.

Check whether an upgrade is running and how the last one ended:

```bash
sudo automatepro-upgrade --status
```

For the first upgrade from an older release, follow the steps in the [Software Changelog](../../release-notes/software-changelog.mdx).

`/etc/opt/automatepro/automatepro.conf` and the ROS parameter files in `/etc/opt/automatepro/ros` are configuration files of the package. An update installs a new default over a file you have not edited and keeps a file you have edited. When you have edited a file whose default also changed, the update asks what to do, and an unattended update such as `automatepro-upgrade` keeps your file. To return a file to the packaged default, copy the default from `/opt/automatepro/defconfig` over it, for example:

```bash
sudo cp /opt/automatepro/defconfig/ros/imu_params.yaml /etc/opt/automatepro/ros/
```

## Service Overview

The main services are:

| Service | Purpose |
|---------|---------|
| `automatepro-io-agent.service` | Starts the micro-ROS Agent container for the IO controller MCU. Each start resets the MCU and releases the E-STOP. |
| `automatepro-core-driver.service` | Starts the core ROS 2 driver container for GNSS, IMU, cameras, and RTK correction clients. |
| `automatepro-foxglove-bridge.service` | Starts the host-side Foxglove Bridge on the configured bridge port. |
| `automatepro-viz.service` | Runs the AutomatePro model and IMU transform publishers on the host for visualization. The base package enables and starts it. |
| `automatepro-can0.service` | Brings the `can0` interface up when the `can0` device appears, with the `CAN0_*` values below, 500 kbps by default. Stopping it takes `can0` down. |
| `automatepro-ros-log-monitor.timer` | Runs `automatepro-ros-log-monitor.service` 15 minutes after boot and then hourly. |
| `automatepro-ros-log-monitor.service` | Removes the oldest ROS launch directories and node log files from `AUTOMATEPRO_LOG_DIR` while it uses more than `AUTOMATEPRO_LOG_MAX_BYTES`. It keeps files a process has open. |

The GMSL2 kernel drivers set the cameras up. Reset the cameras by hand with `sudo gmsl2-reset`.

For IO controller diagnostic topics and message fields, see [IO Controller](/automatepro/manual/diagnostics/io-controller).

Check the current status of all AutomatePro services:

```bash
systemctl list-units --all 'automatepro-*'
```

Healthy services show `active` and `running`. The one-shot service `automatepro-can0` shows `exited`, `automatepro-ros-log-monitor.timer` shows `waiting`, and `automatepro-ros-log-monitor` stays `inactive` between runs.

## Start, Stop, and Restart Services

Start, stop, or restart one service by name:

```bash
sudo systemctl start automatepro-core-driver
sudo systemctl stop automatepro-core-driver
sudo systemctl restart automatepro-core-driver
```

Show the status of one service:

```bash
systemctl status automatepro-core-driver
```

### Start Limit

The four services below restart on their own after a failure. So that a service that fails at every start does not restart in a loop, systemd allows each one a limited number of starts:

| Service | Starts allowed |
|---------|----------------|
| `automatepro-io-agent.service` | 5 in 10 minutes |
| `automatepro-core-driver.service` | 5 in 10 minutes |
| `automatepro-foxglove-bridge.service` | 5 in 5 minutes |
| `automatepro-viz.service` | 5 in 5 minutes |

Every start counts, including the automatic restarts and your own `start` and `restart` commands. A start beyond the limit is refused: the service stays stopped, `systemctl status` shows `failed (Result: start-limit-hit)`, and the journal shows `Start request repeated too quickly.` systemd then refuses to start it until the time window has passed. After you fix the cause (see [Logs](#logs)), clear the counter and start the service:

```bash
sudo systemctl reset-failed automatepro-core-driver
sudo systemctl start automatepro-core-driver
```

## Logs

The services and their containers log to the system journal. Read a service's log with `sudo journalctl -u <service>`, for example `sudo journalctl -u automatepro-core-driver`.

Show when the ROS log monitor last ran and when it runs next:

```bash
systemctl list-timers automatepro-ros-log-monitor.timer
```

## Configuration Files

Runtime configuration lives under `/etc/opt/automatepro`. Packaged defaults live under `/opt/automatepro/defconfig`.

| Path | Purpose |
|------|---------|
| `/etc/opt/automatepro/automatepro.conf` | Enables or disables drivers, sets ROS 2 environment values, and sets the `can0` and ROS log limit values. |
| `/etc/opt/automatepro/ros/camera_params.yaml` | Camera driver parameters. |
| `/etc/opt/automatepro/ros/gnss_position_params.yaml` | GNSS position receiver parameters. |
| `/etc/opt/automatepro/ros/gnss_heading_params.yaml` | GNSS heading receiver parameters. |
| `/etc/opt/automatepro/ros/imu_params.yaml` | IMU driver parameters. |
| `/etc/opt/automatepro/ros/rtk_params.yaml` | Parameters of both RTK correction clients, NTRIP and SPARTN, and which of them is active. |
| `/etc/opt/automatepro/ros/core_driver_bringup_params.yaml` | Respawn delay and log level of each core driver group. |
| `/etc/opt/automatepro/ros/foxglove_bridge_launch.xml` | Foxglove Bridge launch configuration used by `automatepro-foxglove-bridge.service`. |
| `/etc/opt/automatepro/secrets/` | The NTRIP and SPARTN login files. |
| `/etc/opt/automatepro/docker-compose-core.override.yaml`, `/etc/opt/automatepro/docker-compose-io-agent.override.yaml` | Optional container overrides. The package never creates them. |
| `/opt/automatepro/defconfig/` | Packaged defaults of these files, installed by the package. |

After changing files in `/etc/opt/automatepro/ros`, restart the service that uses them. For sensor driver changes, restart `automatepro-core-driver`.

## Enable or Disable Drivers

Edit `/etc/opt/automatepro/automatepro.conf` to control which core drivers start:

```bash
sudo nano /etc/opt/automatepro/automatepro.conf
```

Common flags:

| Variable | Default | Set to `1` to enable |
|----------|------------------|----------------------|
| `ROS_DRIVER_GNSS_POSITION` | `1` | GNSS position driver |
| `ROS_DRIVER_GNSS_HEADING` | `1` | GNSS heading driver |
| `ROS_DRIVER_GNSS_RTK_CORRECTION` | `1` | Both RTK correction clients. `correction_source` in `/etc/opt/automatepro/ros/rtk_params.yaml` selects the active one, `ntrip` or `spartn`; it ships empty, so both clients stay unconfigured until it names one and that client is configured and activated. See [RTK Correction](../sensors/gnss/correction.mdx#select-the-correction-client). |
| `ROS_DRIVER_IMU` | `1` | IMU driver |
| `ROS_DRIVER_CAM_1` | `1` | Camera 1 driver |
| `ROS_DRIVER_CAM_2` | `1` | Camera 2 driver |
| `ROS_DRIVER_CAM_3` | `1` | Camera 3 driver, started only on a four-camera board |
| `ROS_DRIVER_CAM_4` | `1` | Camera 4 driver, started only on a four-camera board |

Apply changes:

```bash
sudo systemctl restart automatepro-core-driver
```

Other values in `/etc/opt/automatepro/automatepro.conf`:

| Variable | Default | Purpose |
|----------|------------------|---------|
| `ROS_DOMAIN_ID` | `0` | ROS 2 domain ID of the AutomatePro services. |
| `XRCE_DOMAIN_ID_OVERRIDE` | `0` | ROS 2 domain ID the IO Agent uses for the IO controller topics. Keep it equal to `ROS_DOMAIN_ID`. |
| `MICROROS_DISABLE_SHM` | `1` | Set to `1` to turn the Fast DDS shared-memory transport off for the IO Agent. |
| `ROS_DISABLE_SHM` | `1` | Set to `1` to turn the Fast DDS shared-memory transport off for the core driver. |
| `AUTOMATEPRO_LOG_DIR` | `/home/admin/.ros/log` | ROS log directory, which the core driver container mounts and the log monitor limits. |
| `AUTOMATEPRO_ROS_UNDERLAY_SETUP` | `/opt/ros/humble/setup.bash` | ROS environment that the host services source. |
| `HW_VER_MAJOR`, `HW_VER_MINOR` | not set | Hardware version of a unit whose carrier board EEPROM holds none. |
| `AUTOMATEPRO_LOG_MAX_BYTES` | not set | Disk usage in bytes of `AUTOMATEPRO_LOG_DIR` above which the log monitor removes the oldest ROS logs; 2 GiB when not set. |
| `CAN0_BITRATE` | not set | `can0` bitrate in bit/s, 1 to 1000000; 500000 when not set. |
| `CAN0_RESTART_MS` | not set | Delay in milliseconds before `can0` restarts after bus-off; 0, the default, turns automatic restart off. |
| `CAN0_TXQUEUELEN` | not set | `can0` transmit queue length in frames; 1000 when not set. |

A value outside its range makes `automatepro-can0.service` fail before it changes `can0`. Apply a change with `sudo systemctl restart automatepro-can0`.

## Change the ROS Domain ID

Set the same domain ID for `ROS_DOMAIN_ID` and `XRCE_DOMAIN_ID_OVERRIDE`. Nothing derives one from the other, so changing only `ROS_DOMAIN_ID` leaves the IO Agent on the old domain and the IO controller topics do not appear. This example sets domain `7`:

```bash
sudo sed -i -e "s/^ROS_DOMAIN_ID=.*/ROS_DOMAIN_ID=7/" \
            -e "s/^XRCE_DOMAIN_ID_OVERRIDE=.*/XRCE_DOMAIN_ID_OVERRIDE=7/" \
            /etc/opt/automatepro/automatepro.conf
```

Restart the services that read the value:

```bash
sudo systemctl restart automatepro-io-agent automatepro-core-driver automatepro-foxglove-bridge automatepro-viz
```

The services read the domain ID from `/etc/opt/automatepro/automatepro.conf`, but `ros2` commands in your terminal use `ROS_DOMAIN_ID` from your shell. Keep the two values equal, or those commands do not see the AutomatePro nodes and topics. Set the value in `~/.bashrc` for every new terminal:

```bash
sed -i '/^export ROS_DOMAIN_ID=/d' ~/.bashrc
echo 'export ROS_DOMAIN_ID=7' >> ~/.bashrc
source ~/.bashrc
```

Check the new value:

```bash
grep ROS_DOMAIN_ID ~/.bashrc
```

Other open terminals keep the old value until you run `source ~/.bashrc` in them or open a new one.

To take the values of `automatepro.conf` into one terminal instead, together with the ROS environment:

```bash
. /opt/automatepro/scripts/ros-env.sh && automatepro_source_ros
```

`/etc/opt/automatepro/automatepro.conf` keeps your edits across package upgrades.

## Set the RTK Correction Login

The NTRIP and SPARTN logins are four files in `/etc/opt/automatepro/secrets/`, one value each: `ntrip_username`, `ntrip_password`, `spartn_username`, and `spartn_password`. An empty file means no login. The core driver container reads them as Compose secrets, so they are not set in `automatepro.conf` or `rtk_params.yaml`.

1. Write the user name and the password into their files. Type each value and press Enter; the password is not shown as you type it. This example sets the NTRIP login; use `spartn_username` and `spartn_password` for SPARTN:

   ```bash
   IFS= read -rp 'User name: ' user && printf '%s' "$user" | sudo tee /etc/opt/automatepro/secrets/ntrip_username >/dev/null; unset user
   IFS= read -rsp 'Password: ' pw && printf '%s' "$pw" | sudo tee /etc/opt/automatepro/secrets/ntrip_password >/dev/null; unset pw; echo
   ```

   `tee` keeps the owner and mode of each file, and the values stay out of the shell history. Check the files without printing their values:

   ```bash
   sudo stat -c '%n %U %a %s bytes' /etc/opt/automatepro/secrets/{ntrip,spartn}_{username,password}
   ```

2. Restart the core driver:

   ```bash
   sudo systemctl restart automatepro-core-driver
   ```

## Override a Container Setting

To add environment variables, volumes, or devices to a container, create `/etc/opt/automatepro/docker-compose-core.override.yaml` for the core driver or `/etc/opt/automatepro/docker-compose-io-agent.override.yaml` for the IO Agent. When the file exists, the service passes it to Docker Compose as a second file for `up` and `down`, and the package never changes or deletes it. Use absolute paths in the file. Restart the service after you change it:

```bash
sudo systemctl restart automatepro-core-driver
```

## Change a Service Unit

The package installs the units in `/lib/systemd/system` and replaces them on every upgrade. Change a unit with a drop-in, which survives upgrades:

```bash
sudo systemctl edit automatepro-core-driver.service
```

Show the unit together with its drop-ins:

```bash
systemctl cat automatepro-core-driver.service
```

## Check the Unit Identity

`automatepro-info` prints the ID, the production date, and the hardware version of the unit from the carrier board EEPROM. The command only reads the EEPROM. Show the unit identity:

```bash
sudo automatepro-info
```

The hardware version comes from the first of these sources that gives one: `HW_VER_MAJOR` and `HW_VER_MINOR` in the environment of the command, the EEPROM, and `HW_VER_MAJOR` and `HW_VER_MINOR` in `/etc/opt/automatepro/automatepro.conf`. Check that the sources agree:

```bash
sudo automatepro-info --check
```

The login message shows the ID, the production date, and the hardware version, and warns when the sources disagree or give none.

## Verify ROS 2 After Changes

To check the drivers after a change, follow [Verify the System](/automatepro/quick-start-guide#verify-the-system) in the Quick Start Guide.


# --- desktop.mdx ---

---
description: Ubuntu desktop environment accessed over remote desktop (XRDP).
---
# Desktop Environment

AutomatePro comes with a generic Ubuntu desktop environment. This allows users to interact with the system using a graphical user interface (GUI).
Currently, the desktop environment is only available on the remote desktop.

## Remote Desktop

AutomatePro comes pre-installed with the XRDP server, which allows users to establish a remote desktop connection using the RDP protocol.

To use the remote desktop feature, you need an RDP client on your computer. Any client software that supports the RDP protocol should work.

Here are our recommendations:

### Linux:

#### Remmina
Remmina is a remote desktop client that supports multiple protocols, including RDP. It is usually
pre-installed on Ubuntu systems and a few other distributions.

If it is not installed, follow this [guide](https://remmina.org/how-to-install-remmina/) to install.

Once installed, follow these steps to connect to AutomatePro:
1. Click "+" (New Connection).
2. Set Protocol to RDP - Remote Desktop Protocol.
3. Enter AutomatePro's IP address in the Server field.
4. Enter the credentials:
        - Username: `admin`
        - Password: `password` or the password you set during the setup.
5. Click Save and Connect.

### Windows:

You can use the pre-installed Remote Desktop software to access AutomatePro.

1. Open Remote Desktop Connection (`mstsc` in the Run dialog).
2. Enter AutomatePro’s IP address and click Connect.
3. Enter the credentials:
    - Username: `admin`
    - Password: `password` or the password you set during the setup.
4. Click OK to access AutomatePro’s desktop.


:::info
The XRDP server on AutomatePro runs on port `3389`. Ensure that your firewall settings allow traffic through this port.
:::

## Troubleshooting

If you encounter issues, please contact support for further assistance. When contacting support, include the following log files.

```bash
~/.xsessionrc
~/.xsession-errors
```

# --- din-rail-mount.mdx ---

---
description: 35 mm DIN rail mounting bracket for the AutomatePro, supplied with rubber stand-offs and fasteners.
---
# DIN Rail Mount

import DIN_Rail_Plate from './images/din-rail-mount-plate.png'
import DIN_Rail_Exploded from './images/din-rail-mount-exploded.png'

<div style={{ display: 'flex', gap: '20px', alignItems: 'flex-start' }}>
  <div style={{ flex: 1 }}>
    | **Parameter**       | **Value**                                                          |
    |---------------------|--------------------------------------------------------------------|
    | Part Number         | AMP-1005                                                           |
    | DIN Rail            | 35 mm top-hat rail (EN 60715)                                      |
    | Kit Contents        | DIN rail mounting plate<br />4x Rubber stand-offs<br />4x M6 nuts<br />4x M6x16 socket head cap screws |
    | Mounting            | AutomatePro bolts to the stand-offs on the plate<br />Assembly clips onto the DIN rail |
    | Orientation         | Any orientation<br />Y+ axis upward recommended                    |
    | Heat Sink Clearance | 6 mm minimum to mounting surface                                   |
    | Installation        | [DIN Rail Installation](../manual/hardware-installation/mechanical.mdx#din-rail-installation) |
  </div>
  <div style={{ flex: 1, textAlign: 'center' }}>
    <img src={DIN_Rail_Plate} style={{width: '45%'}}/>
    <br />
    <img src={DIN_Rail_Exploded} style={{width: '70%'}}/>
  </div>
</div>
<br />

The rubber stand-offs isolate the AutomatePro from vibration and keep the heat sink clear of the mounting plate. In high-vibration environments, use a threadlocker or wedge washers on the fasteners.


# --- gmsl2-camera.mdx ---

---
description: Sony ISX031 GMSL2 monocular camera for the AutomatePro.
sidebar_position: 1
---
# Sony ISX031 GMSL2 Monocular Camera

import gmsl2_cam from './images/camera-ISX031.png'

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | **Parameter**   | **Value**                                                                 |
    |-----------------|--------------------------------------------------------------------------|
    | Part Number     | AMP-1003-60F (60° FOV)<br />AMP-1003-100F (100° FOV)<br />AMP-1003-118F (118° FOV)<br />AMP-1003-196F (196° FOV) |
    | FOV             | 60°/100°/118°/196°                                                       |
    | ISP             | Built-in - with integrated HDR for improved low light performance        |
    | Image Sensor    | SONY 2.95MP ISX031 RGGB                                                  |
    | Power           | Power Over Coax (PoC)                                                    |
    | Output Data     | YUV422@8bit                                                              |
    | Frame Rate      | 1920*1536@30fps                                                          |
    | Connector       | FAKRA Z Coded                                                            |
    | Operating temperature range | -40 to +85 °C                                           |
    | Ingress Rating  | IP67                                                                     |
    | Dimensions      | 25mm x 25mm x 18.6mm                                                     |


    <strong></strong><br />

    <img src={gmsl2_cam} style={{width: '80%'}}/>

  </p>
</div>
<br />

[Device Datasheet](./datasheets/SG3S-ISX031C-GMSL2F.pdf)


# --- camera-mount-feedthrough-shade.mdx ---

---
description: Panel feed-through mount with sun shade for the AutomatePro GMSL2 camera.
sidebar_position: 2
---
# Camera Mount / Feed-Through / Shade

import Camera_Mount_Assembled from './images/camera-mount-assembled.png'
import Camera_Mount_Exploded from './images/camera-mount-exploded.png'

<div style={{ display: 'flex', gap: '20px', alignItems: 'flex-start' }}>
  <div style={{ flex: 1 }}>
    | **Parameter**       | **Value**                                                          |
    |---------------------|--------------------------------------------------------------------|
    | Part Number         | AMP-1011                                                           |
    | Compatible Camera   | [GMSL2 Monocular Camera](./gmsl2-camera.mdx) (AMP-1003)            |
    | Function            | Panel feed-through camera mount with sun shade and camera heat sink |
    | Kit Contents        | Feed-through base with camera bracket<br />Shade cover<br />Panel gasket<br />Mounting hardware |
    | Mounting            | 4x screws through panel, sealed with gasket                        |
    | Cable Routing       | Camera FAKRA cable passes through the base into the enclosure      |
    | Installation        | [Camera Mounting](../../manual/hardware-installation/camera-mounting.mdx) |
  </div>
  <div style={{ flex: 1, textAlign: 'center' }}>
    <img src={Camera_Mount_Assembled} style={{width: '55%'}}/>
    <br />
    <img src={Camera_Mount_Exploded} style={{width: '45%'}}/>
  </div>
</div>
<br />


# --- m12-m12-cable.mdx ---

---
description: M12 X-coded to M12 X-coded cable for AutomatePro Ethernet.
---
# M12x to M12x Cable

import M12x_M12x_Cable from './images/M12X-to-M12X.jpg'

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | **Parameter**  | **Value**                |
    |----------------|--------------------------|
    | Part Number    | AMP-1006-X2M (Cable Length 2m +-0.15m)<br />AMP-1006-X3M (Cable Length 3m +-0.15m) |
    | Connector 1    | M12 X-coded<br />IP67 Connector |
    | Connector 2    | M12 X-coded<br />IP67 Connector |
    | Cable Length   | 2m or 3m                 |
    | Cable Type     | Cat5e                    |

    <strong></strong><br />

    <img src={M12x_M12x_Cable} style={{width: '100%'}}/>

  </p>
</div>


# --- m12-rj45-cable.mdx ---

---
description: M12 X-coded to RJ45 cable for AutomatePro Ethernet.
---
# M12x to RJ45 Cable

import M12x_Cable from './images/M12X-to-RJ45.jpg'

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | **Parameter**  | **Value**                |
    |----------------|--------------------------|
    | Part Number    | AMP-1006-2M (Cable Length 2m +-0.15m)           |
    | Connector 1    | M12 X-coded<br />IP67 Connector |
    | Connector 2    | RJ45 |
    | Cable Length   | 2m                       |
    | Cable Type     | Cat5e                    |

    <strong></strong><br />

    <img src={M12x_Cable} style={{width: '100%'}}/>

  </p>
</div>

# --- main-connector-crimp-kit.mdx ---

---
description: Mating TE Leavyseal connectors and crimp contacts for the AutomatePro main connectors.
---
# Main Connector and Crimp Kit

import Crimp_Kit from './images/amp-connector-crimp-kit.jpg'

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | **Parameter**       | **Value**                                                       |
    |---------------------|-----------------------------------------------------------------|
    | Part Number         | AMP-1009                                                        |
    | Connector Series    | TE Leavyseal                                                    |
    | Mates With          | AutomatePro main Connector A and Connector B<br />62 pins each  |
    | Kit Contents        | Mating connector housings<br />Crimp contacts                   |
    | Ingress Protection  | IP67 when mated                                                 |

    <strong></strong><br />

    <img src={Crimp_Kit} style={{width: '100%'}}/>

  </p>
</div>
<br />

Use this kit to build a production wiring harness once development on the breakout board is complete. The pin allocation for both connectors is listed in the [Connector Pin Map](../../system-overview.mdx#connector-pin-map--functions).

If you need a complete harness solution for your application, talk to Lemvos about having it manufactured for you.


# --- fakra-z-cables.mdx ---

---
description: FAKRA Type Z cables for connecting GMSL2 cameras.
---
# FAKRA Type Z Camera Cables

import FAKRA_Cable from './images/FAKRA-cable.jpg'

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | **Parameter** | **Value** |
    |---------------|-----------|
    | Part Number   | AMP-1007-15M (Cable Length 15m +-0.15m)<br />AMP-1007-05M (Cable Length 5m +-0.15m)<br />AMP-1007-02M (Cable Length 2m +-0.15m) |
    | Connector 1   | FAKRA Type Z - Water Blue<br />IP67 Connector |
    | Connector 2   | FAKRA Type Z - Water Blue<br />IP67 Connector |
    | Cable Type    | Dacar302-4 or Dacar302-3 |

    <strong></strong><br />

    <img src={FAKRA_Cable} style={{width: '100%'}}/>

  </p>
</div>








# --- breakout-board.mdx ---

---
icon: images/breakout_board.png
description: Development breakout board that stacks on the AutomatePro and brings its I/O, power, and communications out to terminal blocks.
---
# AutomatePro Dev Breakout Board

import AutomatePro_Breakout_Board from './images/automatepro+breakout-board.png'
import Breakout_board from './images/breakout-board.png'

The development board is designed to be placed directly on top of the AutomatePro via the 124-pin connector, breaking out the I/O, Power, and Communications into a set of terminal blocks. This setup speeds up development time by eliminating the need to create cable harnesses during the initial development phase.

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | **Parameter**     | **Value**                                                                 |
    |-------------------|---------------------------------------------------------------------------|
    | Part Number       | AMP-1004                                                                  |
    | Interface         | AutomatePro 124-pin main connector (Connector A + B)                      |
    | Mounting          | Stacks directly on the AutomatePro<br />4x M3 x 30 bolts                  |
    | Installation      | [Dev Breakout Board Mounting Instructions](../../manual/hardware-installation/breakout-board-mounting-instructions.mdx) |
    | Terminal Blocks   | Power<br />Digital-Ins<br />Digital-Outs<br />Digital-Drives<br />Analog-Inputs<br />Comms & Misc |
    | Power             | VBATT max 58 VDC<br />ACTU_PWR max 42 VDC / 25 A                           |
    | I/O Broken Out    | 10x Digital In<br />12x Digital Out<br />12x Digital Drive half-bridges<br />14x Analog In<br />E-STOP, warning lights, buzzer |
    | Communications    | 1x CAN<br />1x RS485                                                      |
    | Prototyping       | Connector A and B header footprints                                       |

    <strong></strong><br />

    <img src={Breakout_board} style={{width: '100%'}}/>

    <img src={AutomatePro_Breakout_Board} style={{width: '100%'}}/>

  </p>
</div>
<br />


# --- 7in1-antenna.mdx ---

---
description: 7-in-1 combination antenna covering GNSS, Wi-Fi, and cellular bands.
---
# 7-in-1 Combination Antenna
import combo_antenna from './images/multi-antenna.png'

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | Parameter            | Value                                                                 |
    |----------------------|-----------------------------------------------------------------------|
    | Part Number          | AMP-1001-3M                                                           |
    | Number of Antennas   | 7                                                                     |
    | 5G Connector         | 4x FAKRA Type D - Claret Violet<br />IP67 Connector                   |
    | GNSS Connector       | 1x FAKRA Type C - Signal Blue<br />IP67 Connector                     |
    | Wi-Fi/BLE Connector  | 2x FAKRA Type I - Beige<br />IP67 Connector                           |
    | Mounting Type        | Screw (through hole panel)                                            |
    | Cable Length         | 3m                                                                    |
    | Ingress Protection   | IP67                                                                  |



    <strong></strong><br />

    <img src={combo_antenna} style={{width: '90%'}}/>

  </p>
</div>
<br />


[Device Datasheet](https://www.taoglas.com/datasheets/MA1559.A.001.pdf) or [Device Datasheet](https://www.quectel.com/content/uploads/2024/03/Preliminary_Quectel_Antenna_YEMN926J1A_Datasheet_V1.0_20230531.pdf)



# --- rtk-gnss-antenna.mdx ---

---
description: RTK GNSS antenna for high-precision positioning.
---
# RTK GNSS Antenna

import RTK_GNSS_Antenna from './images/rtk-gnss-antenna.png'

<div style={{ columnCount: 2, columnGap: '20px' }}>
  <p>
    <strong></strong><br />
    | Parameter            | Value                                                                 |
    |----------------------|-----------------------------------------------------------------------|
    | Part Number          | AMP-1002-3M                                                           |
    | Number of Antennas   | 1x GNSS only                                                          |
    | GNSS Connector       | 1x FAKRA Type C - Signal Blue<br />IP67 Connector                     |
    | Mounting Type        | Screw (through hole panel)                                            |
    | Cable Length         | 3m                                                                    |
    | Ingress Protection   | IP67                                                                  |




    <strong></strong><br />

    <img src={RTK_GNSS_Antenna} style={{width: '55%'}}/>

  </p>
</div>
<br />
[Device Datasheet](https://cdn.taoglas.com/datasheets/MA850.A.LBICG.001.pdf) or [Device Datasheet](https://www.quectel.com/content/uploads/2026/03/Quectel_GNSS_Antenna_YEGN010L1AM_Datasheet_V1.0.pdf)

# --- micro-usv.mdx ---

---
sidebar_position: 1
description: Reference architecture for a micro USV using AutomatePro as the central compute, navigation and vehicle-control platform.
toc_max_heading_level: 4
draft: true
---

# Micro USV

{/* One or two paragraphs: what the platform is, and which AutomatePro functions it uses. */}

{/* Overview diagram: the highest-level picture, AutomatePro in the middle with the connected hardware around it. Cap square images at about 750px wide. */}

## Overview

### Features

{/* Bullet list of what the platform supports. */}

### Resources

- [AutomatePro System Overview](../system-overview.mdx)
- [Quick Start Guide](../quick-start-guide.mdx)
- [Accessories](/automatepro/category/accessories)

## Key System Specifications

{/* Platform-level specs, not AutomatePro specs: type, size, propulsion, power, navigation, cameras, payload, communications, speed and endurance. */}

| Parameter | Value |
| --- | --- |
| Platform type | TBD |

## System Overview

### Block Diagram

{/* Architecture diagram: integrated AutomatePro functions inside the boundary, platform hardware outside. */}

### AutomatePro Resources Used

{/* Table of each AutomatePro interface: available, used, and what it is used for. Shows the spare capacity. */}

{/* One ### section per subsystem: propulsion, payload, cameras, navigation and connectivity, power, software architecture, optional extensions. Use #### for detail within a subsystem. */}

## System Components

### Lemvos Products

{/* Every Lemvos product used, with part number, quantity and role, each linked to its page. AutomatePro goes first. */}

| Product | Part number | Qty | Role in this design |
| --- | --- | --- | --- |

### Third-Party Components

{/* Every other component, described by type and requirement rather than by brand. */}

| Component | Requirement | Qty |
| --- | --- | --- |

## Related Documentation


# --- medium-usv.mdx ---

---
sidebar_position: 3
description: Reference architecture for a medium USV using AutomatePro as the central compute, navigation and vehicle-control platform.
toc_max_heading_level: 4
draft: true
---

# Medium USV

{/* One or two paragraphs: what the platform is, and which AutomatePro functions it uses. */}

{/* Overview diagram: the highest-level picture, AutomatePro in the middle with the connected hardware around it. Cap square images at about 750px wide. */}

## Overview

### Features

{/* Bullet list of what the platform supports. */}

### Resources

- [AutomatePro System Overview](../system-overview.mdx)
- [Quick Start Guide](../quick-start-guide.mdx)
- [Accessories](/automatepro/category/accessories)

## Key System Specifications

{/* Platform-level specs, not AutomatePro specs: type, size, propulsion, power, navigation, cameras, payload, communications, speed and endurance. */}

| Parameter | Value |
| --- | --- |
| Platform type | TBD |

## System Overview

### Block Diagram

{/* Architecture diagram: integrated AutomatePro functions inside the boundary, platform hardware outside. */}

### AutomatePro Resources Used

{/* Table of each AutomatePro interface: available, used, and what it is used for. Shows the spare capacity. */}

{/* One ### section per subsystem: propulsion, payload, cameras, navigation and connectivity, power, software architecture, optional extensions. Use #### for detail within a subsystem. */}

## System Components

### Lemvos Products

{/* Every Lemvos product used, with part number, quantity and role, each linked to its page. AutomatePro goes first. */}

| Product | Part number | Qty | Role in this design |
| --- | --- | --- | --- |

### Third-Party Components

{/* Every other component, described by type and requirement rather than by brand. */}

| Component | Requirement | Qty |
| --- | --- | --- |

## Related Documentation


# --- ugv.mdx ---

---
sidebar_position: 4
title: UGV
description: Reference architecture for a remotely operated electric UGV using AutomatePro as the central compute, navigation and vehicle-control platform, shown with an agricultural spraying payload.
toc_max_heading_level: 4
---

# UGV

import UGVExample from './images/ugv-example.jpg';

<figure style={{ float: 'right', width: '45%', maxWidth: '420px', margin: '0 0 12px 20px', textAlign: 'center' }}>
  <img src={UGVExample} alt="Example four-wheel UGV with LiDAR, GNSS antennas, beacon and a boom sprayer" style={{ width: '100%', height: 'auto', borderRadius: '12px' }} />
  <figcaption style={{ fontSize: '0.8em' }}>Example UGV with a spraying payload</figcaption>
</figure>

This reference design shows how **AutomatePro** can be used as the central compute, navigation and vehicle-control platform for an electric unmanned ground vehicle (UGV). The example uses a four-wheel skid-steer vehicle with RTK positioning and wheel-tick dead reckoning, differential GNSS heading, two 196° GMSL2 cameras for 360° coverage and a 3D LiDAR. The vehicle is operated remotely over 5G from an operator station, with onboard autonomy and obstacle detection supporting the operator.

To show how AutomatePro handles a working payload, the example vehicle carries an agricultural boom sprayer, with flow-based rate control, GNSS section control and wind monitoring all run by AutomatePro. The same approach applies to other payloads, such as mowing, inspection or material transport.

The design is intentionally kept simple. It is intended to show a practical starting architecture rather than prescribe a specific chassis, motor controller, sprayer or sensor manufacturer. Component ratings, protection and regulatory requirements should be verified for the final vehicle.

import ZoomableImage from '@site/src/components/ZoomableImage';
import ZoomableDiagram from '@site/src/components/ZoomableDiagram';
import UGVReferenceArchitecture from './images/ugv-reference-architecture.png';

{/* System overview illustration still to come, matching the Small USV page. */}

<div style={{ clear: 'both' }} />

## Overview

### Features

The example vehicle is intended to support:

<div style={{ columnCount: 2, columnGap: '40px' }}>

- Four-wheel skid-steer electric drive
- Remote operation over 5G with live camera video
- Supervised autonomous spraying along planned paths
- RTK GNSS positioning
- GNSS dead reckoning from the wheel tick and direction inputs
- Differential GNSS heading, available at standstill
- Spray rate control from flow and ground speed
- GNSS section control for five boom sections
- Boom height control above the crop
- Tank level and spray pressure monitoring
- Wind monitoring to limit spray drift
- Full 360° camera coverage from two 196° GMSL2 cameras
- Onboard segmentation and classification on the camera streams
- 3D LiDAR obstacle detection
- E-STOP buttons, safety bumpers and link-loss stop
- Warning beacon, remote-operation status light and buzzer
- Front and rear work lights
- 48 V nominal vehicle power system (could also be a 24 V system)

</div>

The main objective is to minimize the number of separate compute, communications and I/O modules required in the vehicle by using the functions already integrated into AutomatePro. In this design, AutomatePro also replaces a separate sprayer rate controller.

### Resources

- [AutomatePro System Overview](../system-overview.mdx)
- [Quick Start Guide](../quick-start-guide.mdx)
- [Accessories](/automatepro/category/accessories)

## Key System Specifications

| Parameter | Value |
| --- | --- |
| Vehicle type | Four-wheel skid-steer electric UGV with a boom sprayer |
| Size | At least 1 m long, so the two GNSS antennas can be mounted 1 m or more apart |
| Drive | 4 × electric wheel motors on 2 × dual-channel CANopen motor controllers |
| Spray system | Tank, 24 V electric pump with flow-based rate control, boom with 5 sections and height control |
| Power system | 48 V nominal battery with CAN BMS, a 24 V DC/DC converter for the Digital Drives and the pump, and the AutomatePro onboard 12 V and 5 V outputs for sensors |
| Navigation | RTK GNSS with wheel tick dead reckoning, 9-axis IMU, differential GNSS heading |
| Cameras | 2 × 196° GMSL2, forward and rear, for full 360° coverage |
| LiDAR | 3D LiDAR over Ethernet |
| Operation | Remote operation over 5G from an operator station; local driving over Wi-Fi |
| Communications | 5G / 4G, Wi-Fi, and Bluetooth |
| Safety and warning | E-STOP buttons, front and rear safety bumpers, link-loss stop, beacon, status light, buzzer |
| Speed | Set by the drivetrain and the spray application; limit speed to suit stopping distance, video latency, sensor range and site rules |
| Endurance | Set by battery capacity and tank volume; AutomatePro draws 10–200 W depending on the connected loads |

## System Overview

### Block Diagram

The diagram shows the functions integrated into AutomatePro inside the blue boundary and the vehicle hardware outside it.

<figure style={{ textAlign: 'center', margin: '20px 0 30px 0' }}>
  <ZoomableImage
    src={UGVReferenceArchitecture}
    alt="UGV reference architecture showing integrated AutomatePro functions, connected vehicle and sprayer hardware, power distribution and the hardwired safety path"
    style={{ width: '100%', height: 'auto' }}
  />
  <figcaption style={{ fontSize: '0.85em' }}>Click the diagram to enlarge it.</figcaption>
</figure>

### AutomatePro Resources Used

The table shows which AutomatePro interfaces this design uses and how many remain free for additions. Channel assignments can be changed in software and in the vehicle harness. For the full product specification, see the [AutomatePro System Overview](../system-overview.mdx).

| Interface | Available | Used | Used for |
| --- | --- | --- | --- |
| GMSL2 camera inputs | 2 | 2 | Forward and rear 196° cameras |
| CAN | 1 | 1 | Motor controllers (2), battery BMS |
| 1GbE Ethernet | 1 | 1 | 3D LiDAR |
| RS485 | 1 | 1 | Wind speed and direction sensor |
| Digital Drives | 12 half-bridges | 10 | Boom section valves (5), main spray valve (1), boom height actuator as one full bridge (2), front and rear work lights (2) |
| Digital Inputs | 10 | 4 | Front and rear bumper status (2), boom limit switches (2) |
| Digital Outputs | 12 | 1 | Pump speed, as a PWM signal to the pump driver |
| Analog Inputs | 14 | 4 | Flow meter, spray pressure, tank level, boom height |
| Warning outputs | 2 lights, 1 buzzer | 3 | Amber beacon, remote-operation status light, buzzer |
| E-STOP input | 1 | 1 | E-STOP chain monitoring |
| RTK GNSS and IMU | Integrated | Yes | Position and motion sensing |
| Differential GNSS heading | Integrated | Yes | Heading, using the second GNSS antenna |
| Wheel tick and direction inputs | Optional | Yes | Wheel speed and direction into the GNSS receiver for dead reckoning |
| 5G, Wi-Fi and Bluetooth | Integrated | Yes | Remote operation link, local driving and commissioning |
| 12 V and 5 V outputs | 12 V 8 A, 5 V 3 A | Yes | LiDAR, sensors and warning devices |

### Drive System

The reference vehicle uses four electric wheel motors in a skid-steer arrangement. Two dual-channel motor controllers each drive the front and rear motor on one side, and connect to AutomatePro via CANopen. Turning is done by driving the two sides at different speeds, so no steering actuator is needed.

The motor controllers use the wheel motor encoders for speed control. Wheel speed for navigation goes to the dedicated AutomatePro wheel tick and direction inputs instead, as described in [Position, Heading and Connectivity](#position-heading-and-connectivity).

See [CAN Bus](../manual/connectivity/can-bus.mdx) for wiring and interface configuration.

#### Shared CAN Bus

AutomatePro has one CAN bus, which this design shares between the two motor controllers and the battery BMS:

- All devices must use the same bit rate. AutomatePro brings `can0` up at 500 kbps by default.
- Every device needs a unique node ID, and the message IDs used by the BMS must not clash with the CANopen IDs of the motor controllers.
- AutomatePro has an integrated 120 Ω termination resistor, so it should sit at one end of the bus, with a terminator at the other end.
- Check the bus load from the motor controller process data and the BMS at their configured rates.

#### E-STOP and Safe Torque Off

The E-STOP buttons and the safety bumpers should act on the motor controllers' safe torque off (STO) inputs through a hardwired safety circuit, independent of AutomatePro and its software. Fit at least one E-STOP button on each side of the vehicle, so one can be reached from any direction. When people work next to the vehicle, for example during commissioning or tank filling, a safety-rated wireless E-STOP can be added to the same circuit.

The state of the E-STOP chain is also wired to the AutomatePro E-STOP input so that software can monitor it, and each bumper reports its state to a Digital Input, for example through an auxiliary contact on its safety relay.

:::warning[Functional safety]
The AutomatePro E-STOP connection is an input and is **not a safety-rated function**. It should not be used as the only safety mechanism for stopping the drive or the sprayer. Design the safety functions to the risk assessment and the standards that apply to the application, such as ISO 13849-1 and ISO 18497 for highly automated agricultural machines, using the safety inputs of the selected motor controllers.
:::

When the AutomatePro E-STOP input is low, AutomatePro also disables its Digital Drive outputs. With normally closed valves, this closes the main valve and all boom sections, and stops the boom height actuator. The Digital Outputs are not disabled, so the E-STOP circuit must also act on the enable input of the pump driver. See [E-STOP](../manual/diagnostics/estop.mdx) and [Digital Drive Out](../manual/io/digital-drive-out.mdx).

### Remote Operation

The vehicle is normally driven by a remote operator, with no one on site. The operator station sends driving commands and spray missions to AutomatePro over 5G, and receives live video from the cameras, the vehicle position on a map, the spray status, and alarms. The GMSL2 camera driver already publishes H.264 compressed video, which keeps the video stream within the bandwidth of a cellular link.

- **Link monitoring:** the operator station sends a heartbeat with its commands. If the heartbeat stops, for example because of a coverage gap, Vehicle Control stops the vehicle, the Spray Controller closes the main valve, and the Vehicle Manager raises an alarm.
- **Hold-to-drive:** the operator holds a button or pedal to drive. Releasing it stops the vehicle.
- **Assisted driving:** obstacle detection keeps running during remote driving, so the vehicle can slow down or stop for an obstacle the operator has not seen.
- **Speed limits:** limit remote-driving speed to suit the video latency of the link, so the vehicle can stop within the distance the operator can see.
- **Supervised autonomy:** the operator can hand over to autonomous path following for spraying passes, and take back control at any time.
- **Local driving:** a gamepad or tablet connected over Wi-Fi can drive the vehicle on site, for example to load it onto a trailer, fill the tank or commission the vehicle.

Vehicle Control selects one command source at a time, so remote, autonomous and local commands never drive the motors together. Check 5G coverage across the fields to be sprayed; satcom can be added where coverage is poor.

:::warning[Remote stop]
The stop command from the operator station passes through the network and the AutomatePro software, so it is **not a safety-rated function**. The E-STOP buttons, the safety bumpers and the link-loss stop must work without it. Where the risk assessment requires a safety-rated remote stop, use a dedicated safety-rated wireless system wired into the hardwired E-STOP circuit.
:::

### Spray System

The sprayer consists of a tank, a 24 V electric pump, a main spray valve and a boom with five sections, each with its own valve and nozzles. AutomatePro measures flow, pressure, tank level and boom height on its Analog Inputs, drives the valves and the boom actuator from its Digital Drives, and sets the pump speed through the pump driver.

#### Rate Control

The Spray Controller keeps the application rate constant as the vehicle speed changes. It calculates the target flow from the application rate, the ground speed from GNSS and the width of the open boom sections:

> Target flow (L/min) = application rate (L/ha) × speed (km/h) × open boom width (m) ÷ 600

For example, 200 L/ha at 6 km/h over a 3 m boom needs 6 L/min. The controller compares the target with the flow meter reading and adjusts the pump speed, with a PWM signal from a Digital Output to the pump driver.

The flow meter and the pressure sensor connect to Analog Inputs, using sensors with a 0–10 V output. Inputs for 4–20 mA sensors are available on request. The Analog Inputs sample at 33 Hz, which is enough for a rate-control loop running at a few hertz. The pressure reading is also used to detect blocked nozzles, an empty tank or a failed pump.

See [Analog Input](../manual/io/analog-in.mdx) and [Digital Out](../manual/io/digital-out.mdx).

#### Section Control

Each boom section has a normally closed 24 V valve on a Digital Drive, behind a main spray valve on another Digital Drive. Using the RTK position and the boom geometry, the Spray Controller closes a section where it would overlap an area that is already sprayed, or cross into an area that must not be sprayed, such as a field edge, a buffer zone next to water, or a headland. It also records an as-applied map for the operator.

The AutomatePro outputs have a software response time of up to 200 ms, and each valve needs time to open or close. At 6 km/h, 200 ms is about 33 cm of travel. The Spray Controller should therefore switch each section ahead of the boundary, by the measured output and valve delay at the current speed.

Each Digital Drive supplies up to 5 A, which suits typical section valves. See [Digital Drive Out](../manual/io/digital-drive-out.mdx).

#### Boom Height

A reversible 24 V linear actuator raises and lowers the boom, and an ultrasonic sensor on the boom measures its height above the crop on an Analog Input. The Spray Controller holds the boom at the height the nozzles need, which keeps the spray pattern even and reduces drift. Upper and lower limit switches on Digital Inputs stop the actuator at the ends of its travel. The boom is raised for transit and on headland turns.

#### Tank and Wind Monitoring

A tank level sensor on an Analog Input lets the Spray Controller estimate the remaining sprayable area, and warn the operator before the tank runs empty. An ultrasonic wind sensor on the RS485 bus, typically using Modbus RTU, measures wind speed and direction. The Spray Controller pauses spraying and alerts the operator when the wind is above the limit set by the product label or local rules.

See [RS485](../manual/connectivity/rs485.mdx).

### Lighting and Warning

AutomatePro has dedicated warning outputs for two lights and a buzzer:

- Amber beacon — shows that the vehicle is powered and may move
- Remote-operation status light — shows when the vehicle is being driven remotely or autonomously
- Buzzer — sounds before the vehicle starts moving and before spraying starts

The warning outputs switch their loads to ground and are suitable for 12 V devices supplied from the onboard 12 V output. See [Warning Systems](../manual/io/warning-systems.mdx).

Front and rear LED work lights run from Digital Drives, so the software can switch them on for spraying at dusk or at night, when wind is often lower, and when the cameras need more light.

### Cameras and Perception

The reference design uses two 196° GMSL2 cameras connected directly to AutomatePro, one facing forward and one aft. Together, they give the remote operator a full 360° view, and provide the coverage for obstacle detection and recording.

Mount the cameras high enough to see over the crop and the boom, with unobstructed views and overlapping coverage on both sides of the vehicle. For remote driving, include part of the vehicle in the forward view so the operator can judge clearances.

Segmentation and classification models can run directly on the NVIDIA Jetson in AutomatePro to detect people, animals, vehicles, obstacles and crop rows onboard.

GMSL2 provides a robust, low-latency connection with Power over Coax.

See [GMSL2 Camera](../manual/sensors/gmsl2-camera.mdx).

### LiDAR

A 3D LiDAR connects directly to the AutomatePro 1GbE port. It gives accurate range to obstacles in all lighting conditions, and its detections are fused with the camera detections into the obstacle map used for navigation. Check that the selected LiDAR provides a Linux or ROS 2 driver, and mount it where spray mist and dirt are least likely to reach the window.

The AutomatePro Ethernet port does not provide PoE, so the LiDAR needs its own power supply. It can be supplied from the onboard 12 V output when the power budget permits. Use the [M12x to RJ45 Cable](../accessories/cables-connectors/m12-rj45-cable.mdx) for a LiDAR with an RJ45 interface box, or the [M12x to M12x Cable](../accessories/cables-connectors/m12-m12-cable.mdx) for a LiDAR with an M12 X-coded connector.

AutomatePro has one Ethernet port. To connect more Ethernet devices, such as a second LiDAR, add an IP67 Ethernet switch. See [Ethernet](../manual/connectivity/eth.mdx) for the network interface specification.

### Position, Heading and Connectivity

RTK GNSS, IMU, cellular and local wireless connectivity can be integrated directly in AutomatePro, reducing the number of separate modules that need to be packaged and wired in the vehicle.

For this reference design:

- RTK GNSS provides global position for navigation and section control.
- The integrated IMU provides angular-rate and acceleration measurements.
- Differential GNSS heading gives the vehicle's heading even when it is standing still, so the vehicle knows which way it faces before it starts moving. It also avoids relying on the magnetometer, which the drive motors and a steel chassis can disturb.
- The two GNSS antennas are mounted at least 1 m apart, for example along the vehicle centerline, with a clear view of the sky and away from the LiDAR.
- A wheel speed sensor connects to the AutomatePro wheel tick and direction inputs, which feed the RTK GNSS receiver directly. The receiver combines wheel speed with GNSS for dead reckoning, so it keeps a position estimate through short GNSS outages, for example under tree lines or next to buildings. Skid-steer wheels slip when turning, so dead-reckoning accuracy is lower in tight turns.
- The wheel tick and direction inputs are a non-standard option that uses the u-blox F9R receiver. Contact Lemvos when ordering.
- RTK correction data is received from a correction service over the cellular or Wi-Fi connection.
- 5G provides the remote operation link, carrying commands, video and telemetry.
- Wi-Fi provides local driving, commissioning and service.

Related documentation:

- [GNSS Position](../manual/sensors/gnss/position.mdx)
- [GNSS Heading](../manual/sensors/gnss/heading.mdx)
- [RTK Correction](../manual/sensors/gnss/correction.mdx)
- [IMU](../manual/sensors/imu.mdx)
- [5G](../manual/connectivity/5g.mdx)
- [Wi-Fi](../manual/connectivity/wifi.mdx)

### Power Architecture

The reference vehicle uses a **48 V nominal battery** with a battery management system (BMS) that reports its state over CAN.

AutomatePro accepts a recommended supply range of **15.5–58 VDC**, so the maximum charge voltage of the battery must stay within this range. For example, a 15-cell LiFePO4 pack (54.75 V maximum) or a 13-cell lithium-ion pack (54.6 V maximum) fits, but a 16-cell LiFePO4 pack (58.4 V maximum) exceeds the recommended range.

A practical power arrangement is:

| Rail | Typical loads |
| --- | --- |
| 48 V nominal drive bus | Motor controllers, through the main fuse and contactor |
| AutomatePro main input | Direct from the 48 V bus, through its own fuse |
| 24 V from a DC/DC converter | Spray pump through the pump driver, and `ACTU_PWR` for all Digital Drive loads: section valves, main valve, boom height actuator and work lights |
| AutomatePro onboard 12 V output | LiDAR, warning devices, and 12 V sensors and electronics, up to 8 A in total |
| AutomatePro onboard 5 V output | 5 V sensors and electronics, up to 3 A |

The 48 V battery is above the recommended `ACTU_PWR` range of 7–42 V, so the Digital Drives get their own 24 V supply. Size the DC/DC converter for the pump, the valves, the boom actuator stall current and the work lights together, and keep each Digital Drive within its 5 A limit.

:::info[Diagram simplification]
The block diagram intentionally omits individual fuses, precharge circuits, isolation, distribution blocks and protective devices to keep the reference architecture readable. These must be sized and added for the final vehicle design.
:::

### Software Architecture

A simple ROS 2 software structure for this vehicle could separate the system into the following main functions:

<figure style={{ textAlign: 'center', margin: '20px 0 30px 0' }}>
<ZoomableDiagram label="ROS 2 software architecture for the UGV">

```mermaid
flowchart TD
    %% The dashed group keeps the wheel tick input beside the GNSS receiver it feeds,
    %% and the borderless group keeps the camera and LiDAR branches side by side.
    subgraph DR [GNSS dead reckoning]
        direction LR
        WT[Wheel tick and direction] --> GNSS[RTK GNSS receiver]
    end
    DR --> LOC[Localization]
    HDG[GNSS heading] --> LOC
    IMU[IMU] --> LOC
    subgraph PER [" "]
        CAM[GMSL2 cameras] --> SEG[Segmentation and classification]
        LIDAR[3D LiDAR] --> LDET[LiDAR obstacle detection]
    end
    ESTOP[E-STOP state] --> VM[Vehicle Manager]
    BUMP[Safety bumpers] --> VM
    BMS[Battery state over CAN] --> VM
    LINK[Operator link over 5G] --> VM
    SEG --> FUS[Obstacle fusion and costmap]
    LDET --> FUS
    LOC --> FUS
    LOC --> NAV[Navigation & Autonomy]
    FUS --> NAV
    OP[Remote Operator Station] --> NAV
    VM -->|Alarms| OP
    VM -->|Stop and speed limits| VC
    VM --> WARN[Beacon, status light and buzzer]
    VM --> LIGHTS[Work lights]
    VM --> DIAG[System diagnostics]
    NAV -->|Missions and spray rates| SC["Spray Controller<br/>reads flow, pressure,<br/>tank level and wind"]
    SC --> PUMP[Pump rate control]
    SC --> SEC[Section valves]
    SC --> BOOM[Boom height]
    NAV --> VC[Vehicle Control]
    OP -->|Remote driving| VC
    VC --> CAN[CAN Motor Controllers]
    CAN --> MOT[Wheel motors]
    style PER fill:none,stroke:none
    style DR fill:none,stroke-dasharray:5 5
```

</ZoomableDiagram>
  <figcaption style={{ fontSize: '0.85em' }}>Click the diagram to enlarge it.</figcaption>
</figure>

- **Localization** fuses the dead-reckoned RTK GNSS position, GNSS heading and IMU, for example with an extended Kalman filter.
- **Obstacle fusion** combines the camera and LiDAR detections with the vehicle position into a costmap.
- **Navigation & Autonomy** plans and follows spraying passes through the costmap, for example with Nav2, and passes the planned application rates to the Spray Controller.
- **Spray Controller** runs rate control, section control and boom height control, pauses spraying in high wind, and records the as-applied map.
- **Vehicle Control** turns velocity commands into left and right wheel speeds, selects between remote, autonomous and local commands, and stops the vehicle if the operator link is lost.
- **Vehicle Manager** watches the E-STOP, bumpers, battery and operator link, limits speed or stops the vehicle when needed, drives the warning devices and raises alarms to the operator. It works alongside the hardwired safety circuit, not instead of it.

AutomatePro includes ROS 2 drivers for supported onboard sensors and I/O, allowing application software to interact with the system without implementing low-level hardware drivers from scratch.

### Optional Extensions

The architecture can be expanded without changing the basic system concept. Examples include:

- Camera-based spot spraying, with downward-facing cameras over the boom on Ethernet
- Additional LiDARs or Ethernet cameras through an IP67 Ethernet switch
- Individual nozzle control, using the spare Digital Drives and Digital Outputs or a CAN nozzle controller
- Tank rinse and agitation control
- Ultrasonic or radar proximity sensors over CAN
- Higher compute options for heavier perception models
- Satcom, such as Starlink or Eutelsat OneWeb
- Docking, automatic charging and automatic tank filling
- Safety-rated wireless E-STOP for on-site work

For larger vehicles or higher-power sprayers, external contactors, motor drives and protected power-distribution modules should be used, with AutomatePro providing commands, sensing and supervisory control.

To discuss any of these extensions or a higher-power configuration for your vehicle, contact Lemvos.

## System Components

### Lemvos Products

| Product | Part number | Qty | Role in this design |
| --- | --- | --- | --- |
| [AutomatePro](../system-overview.mdx) | AMP10-NO08-5G1-WIFI1-GMSLA-SSD1-RTKH-AIN1-NA | 1 | Central compute, navigation, vehicle control and spray control; order with the wheel tick and direction option |
| [Sony ISX031 GMSL2 Monocular Camera](../accessories/cameras/gmsl2-camera.mdx) | AMP-1003-196F | 2 | Forward and rear 196° cameras for 360° coverage |
| [Camera Mount / Feed-Through / Shade](../accessories/cameras/camera-mount-feedthrough-shade.mdx) | AMP-1011 | 2 | Sealed camera mounting through the body panels |
| [FAKRA Type Z Camera Cables](../accessories/cables-connectors/fakra-z-cables.mdx) | AMP-1007 | 2 | Camera connections to the GMSL2 inputs |
| [7-in-1 Combination Antenna](../accessories/antennas/7in1-antenna.mdx) | AMP-1001-3M | 1 | 5G, Wi-Fi, Bluetooth and RTK GNSS positioning |
| [RTK GNSS Antenna](../accessories/antennas/rtk-gnss-antenna.mdx) | AMP-1002-3M | 1 | Second GNSS antenna for differential heading |
| [M12x to RJ45 Cable](../accessories/cables-connectors/m12-rj45-cable.mdx) | AMP-1006-2M | 1 | Ethernet connection to the LiDAR |
| [Main Connector and Crimp Kit](../accessories/cables-connectors/main-connector-crimp-kit.mdx) | AMP-1009 | 1 | Vehicle wiring harness |

### Third-Party Components

Third-party components are described by type, so the design can be adapted to different vehicle sizes and suppliers. Lemvos can help you narrow down and select suitable components for your application. Contact Lemvos to discuss your requirements.

| Component | Requirement | Qty |
| --- | --- | --- |
| Motor controllers | Dual-channel CANopen motor controller with encoder feedback and safe torque off input | 2 |
| Wheel motors | Electric wheel motors with encoders, matched to the motor controllers | 4 |
| Wheel speed sensor | Pulse output for wheel ticks and a direction signal, 5–24 V, for example from a wheel-mounted encoder | 1 |
| Vehicle battery | 48 V nominal with CAN BMS, with maximum charge voltage within the AutomatePro input range | 1 |
| Main fuse and contactor | Rated for the drive current, with precharge where the motor controllers need it | 1 |
| DC/DC converter | 48 V to 24 V, rated for the pump and the Digital Drive loads | 1 |
| 3D LiDAR | Ethernet LiDAR with a Linux or ROS 2 driver | 1 |
| Emergency stop buttons | Latching E-STOP buttons, at least one on each side, wired to the safety circuit and the AutomatePro E-STOP input | 2 |
| Safety bumpers | Front and rear safety edges with a safety relay acting on the motor controller STO inputs | 2 |
| Operator station | PC with driving controls, video display and network access to the vehicle over 5G | 1 |
| Spray tank | Sized to the vehicle payload, with fill, drain and agitation provisions | 1 |
| Spray pump | 24 V electric diaphragm pump, rated for the required flow and pressure | 1 |
| Pump driver | 24 V DC motor driver with a PWM speed input and an enable input wired to the E-STOP circuit | 1 |
| Flow meter | 0–10 V output, or 4–20 mA with the matching AutomatePro input option | 1 |
| Pressure sensor | 0–10 V output, rated for the spray line pressure | 1 |
| Tank level sensor | 0–10 V output, hydrostatic or ultrasonic | 1 |
| Main spray valve | 24 V normally closed valve, within the 5 A Digital Drive limit | 1 |
| Boom section valves | 24 V normally closed valves, within the 5 A Digital Drive limit | 5 |
| Spray boom | Boom with nozzles in 5 sections | 1 |
| Boom height actuator | 24 V reversible linear actuator | 1 |
| Boom limit switches | Upper and lower limit switch or proximity sensor | 2 |
| Boom height sensor | Ultrasonic distance sensor with 0–10 V output | 1 |
| Wind sensor | Ultrasonic wind speed and direction sensor with RS485 Modbus RTU | 1 |
| Work lights | 24 V LED, front and rear | 2 |
| Warning beacon | 12 V amber beacon | 1 |
| Status light | 12 V light showing remote or autonomous operation | 1 |
| Buzzer | 12 V warning buzzer | 1 |

## Related Documentation

- [System Overview](../system-overview.mdx)
- [Quick Start Guide](../quick-start-guide.mdx)
- [CAN Bus](../manual/connectivity/can-bus.mdx)
- [RS485](../manual/connectivity/rs485.mdx)
- [Ethernet](../manual/connectivity/eth.mdx)
- [GMSL2 Camera](../manual/sensors/gmsl2-camera.mdx)
- [Digital Drive Out](../manual/io/digital-drive-out.mdx)
- [Digital Input](../manual/io/digital-in.mdx)
- [Digital Output](../manual/io/digital-out.mdx)
- [Analog Input](../manual/io/analog-in.mdx)
- [Warning Systems](../manual/io/warning-systems.mdx)
- [E-STOP](../manual/diagnostics/estop.mdx)
- [GNSS Position](../manual/sensors/gnss/position.mdx)
- [GNSS Heading](../manual/sensors/gnss/heading.mdx)
- [RTK Correction](../manual/sensors/gnss/correction.mdx)
- [IMU](../manual/sensors/imu.mdx)
- [5G](../manual/connectivity/5g.mdx)
- [Wi-Fi](../manual/connectivity/wifi.mdx)


# --- _reference-design-template.mdx ---

{/* Reference design template. Copy this file to start a new reference design, and keep the headings
   in this order so every design reads the same way. Files starting with an underscore are not published. */}

---
sidebar_position: 1
description: One sentence describing the platform and how AutomatePro is used.
toc_max_heading_level: 4
---

# Platform Name

{/* One or two paragraphs: what the platform is, and which AutomatePro functions it uses. */}

{/* Overview diagram: the highest-level picture, AutomatePro in the middle with the connected hardware around it. Cap square images at about 750px wide. */}

## Overview

### Features

{/* Bullet list of what the platform supports. */}

### Resources

- [AutomatePro System Overview](../system-overview.mdx)
- [Quick Start Guide](../quick-start-guide.mdx)
- [Accessories](/automatepro/category/accessories)

## Key System Specifications

{/* Platform-level specs, not AutomatePro specs: type, size, propulsion, power, navigation, cameras, payload, communications, speed and endurance. */}

| Parameter | Value |
| --- | --- |
| Platform type | TBD |

## System Overview

### Block Diagram

{/* Architecture diagram: integrated AutomatePro functions inside the boundary, platform hardware outside. */}

### AutomatePro Resources Used

{/* Table of each AutomatePro interface: available, used, and what it is used for. Shows the spare capacity. */}

{/* One ### section per subsystem: propulsion, payload, cameras, navigation and connectivity, power, software architecture, optional extensions. Use #### for detail within a subsystem. */}

## System Components

### Lemvos Products

{/* Every Lemvos product used, with part number, quantity and role, each linked to its page. AutomatePro goes first. */}

| Product | Part number | Qty | Role in this design |
| --- | --- | --- | --- |

### Third-Party Components

{/* Every other component, described by type and requirement rather than by brand. End the intro sentence with the offer of Lemvos support for selecting components. */}

| Component | Requirement | Qty |
| --- | --- | --- |

## Related Documentation


# --- small-autonomous-survey-usv.mdx ---

---
sidebar_position: 2
title: Small USV
description: Reference architecture for a small twin-hull electric USV using AutomatePro as the central compute, navigation and vehicle-control platform.
toc_max_heading_level: 4
---

# Small USV

import SmallUSVExample from './images/small-usv-example.jpg';

<figure style={{ float: 'right', width: '45%', maxWidth: '420px', margin: '0 0 12px 20px', textAlign: 'center' }}>
  <img src={SmallUSVExample} alt="Example of a small twin-hull USV" style={{ width: '100%', height: 'auto', borderRadius: '12px' }} />
  <figcaption style={{ fontSize: '0.8em' }}>Example small USV</figcaption>
</figure>

This reference design shows how **AutomatePro** can be used as the central compute, navigation and vehicle-control platform for a small electric USV. The example uses a twin-thruster catamaran with RTK positioning, two 196° GMSL2 cameras for 360° coverage, a marine radar, a deployable multibeam sonar, remote connectivity and basic vessel-management functions.

The design is intentionally kept simple. It is intended to show a practical starting architecture rather than prescribe a specific hull, motor controller, radar or sensor manufacturer. Component ratings, protection and regulatory requirements should be verified for the final vessel.

import ZoomableImage from '@site/src/components/ZoomableImage';
import ZoomableDiagram from '@site/src/components/ZoomableDiagram';
import USVReferenceSystem from './images/small-usv-reference-system.png';
import USVReferenceArchitecture from './images/small-usv-reference-architecture.png';

<div style={{ clear: 'both' }} />

## Overview

### Features

The example vessel is intended to support:

<div style={{ columnCount: 2, columnGap: '40px' }}>

- Differential-thrust electric propulsion
- Autonomous waypoint navigation and station keeping
- RTK GNSS positioning
- Differential GNSS heading (included in this example; optional on AutomatePro)
- Full 360° camera coverage from two 196° GMSL2 cameras
- Onboard segmentation and classification on the camera streams
- 5G / Wi-Fi remote connectivity
- Ethernet-connected marine radar
- Multibeam sonar on a dedicated sonar PC
- Powered sonar lift and deployment mechanism
- Port and starboard bilge monitoring and pumping
- Navigation lights
- External emergency-stop circuit
- 48 V nominal vessel power system (could also be a 24 V system)

</div>

The main objective is to minimize the number of separate compute, communications and I/O modules required in the vessel by using the functions already integrated into AutomatePro.

<figure style={{ clear: 'both', textAlign: 'center', margin: '30px 0' }}>
  <p style={{ fontWeight: 'bold', fontSize: '1.1em', marginBottom: '12px' }}>USV Compute and Control System Overview</p>
  <ZoomableImage
    src={USVReferenceSystem}
    alt="USV compute and control system overview"
    style={{ width: '90%', height: 'auto' }}
  />
  <figcaption style={{ fontSize: '0.85em' }}>Click the diagram to enlarge it.</figcaption>
</figure>

### Resources

- [AutomatePro System Overview](../system-overview.mdx)
- [Quick Start Guide](../quick-start-guide.mdx)
- [Accessories](/automatepro/category/accessories)

## Key System Specifications

| Parameter | Value |
| --- | --- |
| Vessel type | Twin-hull electric catamaran |
| Propulsion | 2 × electric thrusters with differential thrust, CAN motor controllers |
| Power system | 48 V nominal battery, with the AutomatePro onboard 12 V and 5 V outputs for auxiliary loads |
| Navigation | RTK GNSS, 9-axis IMU, differential GNSS heading |
| Cameras | 2 × 196° GMSL2, forward and rear, for full 360° coverage |
| Radar | Ethernet marine radar |
| Survey payload | Multibeam sonar on a powered lift, run by a dedicated sonar PC |
| Communications | 5G / 4G, Wi-Fi, and Bluetooth |
| Vessel management | Port and starboard bilge monitoring and pumps, navigation lights, external E-STOP |

## System Overview

### Block Diagram

The diagram shows the functions integrated into AutomatePro inside the blue boundary and the vessel hardware outside it.

<figure style={{ textAlign: 'center', margin: '20px 0 30px 0' }}>
  <ZoomableImage
    src={USVReferenceArchitecture}
    alt="Small USV reference architecture showing integrated AutomatePro functions and connected vessel hardware"
    style={{ width: '100%', height: 'auto' }}
  />
  <figcaption style={{ fontSize: '0.85em' }}>Click the diagram to enlarge it.</figcaption>
</figure>

### AutomatePro Resources Used

The table shows which AutomatePro interfaces this design uses and how many remain free for additions. Channel assignments can be changed in software and in the vessel harness. For the full product specification, see the [AutomatePro System Overview](../system-overview.mdx).

| Interface | Available | Used | Used for |
| --- | --- | --- | --- |
| GMSL2 camera inputs | 2 | 2 | Forward and rear 196° cameras |
| CAN | 1 | 1 | Port and starboard motor controllers |
| 1GbE Ethernet | 1 | 1 | Marine radar |
| RS485 | 1 | 0 | Spare |
| Digital Drives | 12 half-bridges | 6 | Bilge pumps (2), navigation lights (2), sonar lift actuator as one full bridge (2) |
| Digital Inputs | 10 | 4 | High-water switches (2), sonar lift limit switches (2) |
| Digital Outputs | 12 | 0 | Spare |
| Analog Inputs | 14 | 1 | Sonar lift position feedback |
| E-STOP input | 1 | 1 | External E-STOP monitoring |
| RTK GNSS and IMU | Integrated | Yes | Position and motion sensing |
| Differential GNSS heading | Integrated | Yes | Heading, using the second GNSS antenna |
| 5G, Wi-Fi and Bluetooth | Integrated | Yes | Remote link and local commissioning |
| 12 V and 5 V outputs | 12 V 8 A, 5 V 3 A | Yes | 12 V to `ACTU_PWR` for the Digital Drives, plus sensors and electronics |

### Propulsion

The reference vessel uses two independently controlled electric thrusters, with each motor controller connected to AutomatePro via CANopen. Differential thrust provides both propulsion and yaw control without a separate rudder.

See [CAN Bus](../manual/connectivity/can-bus.mdx) for wiring and interface configuration.

#### Propulsion E-STOP

The external E-STOP should be wired directly into the propulsion-controller safety or inhibit circuit where supported. The same E-STOP state can also be connected to AutomatePro so that software can monitor the vessel state.

:::warning[Functional safety]
The AutomatePro E-STOP connection is an input and is **not a safety-rated function**. It should not be used as the only safety mechanism for propulsion shutdown. Use the safety inputs and architecture required by the selected motor controllers and vessel risk assessment.
:::

When the AutomatePro E-STOP input is low, AutomatePro also disables its Digital Drive outputs. See [E-STOP](../manual/diagnostics/estop.mdx) and [Digital Drive Out](../manual/io/digital-drive-out.mdx).

### Payload

#### Multibeam Sonar

The multibeam sonar runs on a dedicated sonar PC, keeping survey software separate from vessel control. AutomatePro controls deployment and retraction using the sonar lift.

#### Sonar Lift

A reversible linear actuator deploys and retracts the sonar. AutomatePro uses:

- Digital Drive — actuator direction and speed
- Digital Inputs — upper and lower limit switches
- Analog Input — continuous position feedback

The sonar is normally retracted during launch and transit, deployed for survey operations, and retracted before returning to transit mode.

See [Analog Input](../manual/io/analog-in.mdx) for position feedback configuration.

### Bilge System

Each hull has a high-water switch and a bilge pump. The pump can be activated in two ways:

- Automatically: the high-water switch directly activates the corresponding bilge pump
- From AutomatePro: the control system can command the pump through a Digital Drive

AutomatePro also monitors the high-water switches through Digital Inputs, allowing it to raise warnings and remote alarms.

This means the bilge pumps can still respond directly to rising water, while remaining controllable and monitorable by the vessel software.

If the pumps must remain operational during an E-STOP, the automatic bilge circuit should be independent of the AutomatePro Digital Drives.

:::warning[Digital Drive supply]
The onboard 12 V supply feeds `ACTU_PWR` for the sonar lift, bilge pumps and navigation lights. All connected 12 V loads share its 8 A limit, and each Digital Drive has a 5 A limit. Size the loads for simultaneous operation, including pump starting current and actuator stall current. If these limits cannot be met, use a suitably rated external 12 V supply and, where necessary, an external actuator drive.
:::

See [Digital Drive Out](../manual/io/digital-drive-out.mdx) for configuration.

### Cameras and Perception

The reference design uses two 196° GMSL2 cameras connected directly to AutomatePro, one facing forward and one aft. Together, they provide full 360° coverage for navigation, docking, situational awareness and remote operation.

Mount the cameras with unobstructed views and overlapping coverage on both sides of the vessel.

Segmentation and classification models can run directly on the NVIDIA Jetson in AutomatePro to detect vessels, buoys, obstacles and shoreline features onboard.

GMSL2 provides a robust, low-latency connection with Power over Coax.

See [GMSL2 Camera](../manual/sensors/gmsl2-camera.mdx).

### Radar

A marine radar connects directly to the AutomatePro 1GbE port and feeds the perception and collision-avoidance software on the Jetson, alongside the cameras. Check that the selected radar provides a Linux or ROS 2 driver.

The AutomatePro Ethernet port does not provide PoE, so the radar needs its own power supply. See [Ethernet](../manual/connectivity/eth.mdx) for the network interface specification.

### Position, Heading and Connectivity

RTK GNSS, IMU, cellular and local wireless connectivity can be integrated directly in AutomatePro, reducing the number of separate modules that need to be packaged and wired in the vessel.

For this reference design:

- RTK GNSS provides global position for navigation.
- The integrated IMU provides angular-rate and acceleration measurements.
- This example includes the optional differential GNSS heading receiver and a second antenna, with at least 1 m separation between the GNSS antennas.
- RTK correction data is received from a correction service over the cellular or Wi-Fi connection.
- 5G provides the primary near-shore remote communications link where network coverage is available.
- Wi-Fi provides local commissioning, service and short-range communications.

Related documentation:

- [GNSS Position](../manual/sensors/gnss/position.mdx)
- [GNSS Heading](../manual/sensors/gnss/heading.mdx)
- [RTK Correction](../manual/sensors/gnss/correction.mdx)
- [5G](../manual/connectivity/5g.mdx)
- [Wi-Fi](../manual/connectivity/wifi.mdx)

### Power Architecture

The reference vessel uses a **48 V nominal propulsion battery**.

AutomatePro supports a wide DC input range; the current product documentation specifies a recommended supply range of **16–58 VDC**. The actual maximum charging voltage of the selected 48 V battery chemistry must therefore be checked against the AutomatePro input limits.

A practical power arrangement is:

| Rail | Typical loads |
| --- | --- |
| 48 V nominal propulsion bus | Propulsion controllers, main vessel power |
| AutomatePro main input | Direct from vessel bus where the full battery voltage remains within specification |
| AutomatePro onboard 12 V output, to `ACTU_PWR` | All Digital Drive loads: sonar lift actuator, bilge pumps and navigation lights, plus 12 V sensors and electronics, up to 8 A in total |
| AutomatePro onboard 5 V output | 5 V sensors and electronics, up to 3 A |

The onboard 12 V output can supply the auxiliary loads without a separate converter where the power budget permits. All Digital Drive loads and 12 V sensors share its 8 A limit. Check simultaneous loads, pump starting current and actuator stall current against this limit and the 5 A limit of each Digital Drive; use an external supply or drive where required.

:::info[Diagram simplification]
The system illustration intentionally omits fuses, contactors, DC/DC converters, isolation, distribution blocks and protective devices to keep the reference architecture readable. These must be sized and added for the final vessel design.
:::

### Software Architecture

A simple ROS 2 software structure for this vessel could separate the system into the following main functions:

<figure style={{ textAlign: 'center', margin: '20px 0 30px 0' }}>
<ZoomableDiagram label="ROS 2 software architecture for the small USV">

```mermaid
flowchart TD
    %% The borderless group keeps the camera and radar branches side by side.
    subgraph PER [" "]
        CAM[GMSL2 cameras] --> SEG[Segmentation and classification]
        RADAR[Marine radar] --> RT[Radar target tracking]
    end
    GNSS[RTK GNSS] --> LOC[Sensor fusion localization]
    IMU[IMU] --> LOC
    ESTOP[E-STOP state] --> VM[Vessel Manager]
    HW[High-water switches] --> VM
    SEG --> FUS[Obstacle avoidance]
    RT --> FUS
    LOC --> FUS
    LOC --> NAV[Navigation & Autonomy]
    FUS --> NAV
    OP[Mission / Remote Operator] --> NAV
    VM -->|Alarms| OP
    VM --> BILGE[Bilge pumps]
    VM --> LIGHTS[Navigation lights]
    VM --> DIAG[System diagnostics]
    NAV --> VC[Vehicle Control]
    VC --> CAN[CAN Motor Drivers]
    CAN --> THR[Port / Starboard Thrusters]
    NAV --> PM[Payload Manager]
    PM --> LIFT[Sonar lift]
    style PER fill:none,stroke:none
```

</ZoomableDiagram>
  <figcaption style={{ fontSize: '0.85em' }}>Click the diagram to enlarge it.</figcaption>
</figure>

AutomatePro includes ROS 2 drivers for supported onboard sensors and I/O, allowing application software to interact with the system without implementing low-level hardware drivers from scratch.

### Optional Extensions

The architecture can be expanded without changing the basic system concept. Examples include:

- LiDAR over Ethernet
- AIS receiver
- NMEA 2000 marine instruments over CAN
- Serial sensors and instruments over RS485
- Additional warning beacons or buzzers
- Satcom, such as Starlink or Eutelsat OneWeb
- DockMaster integration for autonomous docking and charging

For larger vessels or higher-power auxiliaries, external contactors, motor drives and protected power-distribution modules should be used, with AutomatePro providing commands, sensing and supervisory control.

To discuss any of these extensions or a higher-power configuration for your vessel, contact Lemvos.

## System Components

### Lemvos Products

| Product | Part number | Qty | Role in this design |
| --- | --- | --- | --- |
| [AutomatePro](../system-overview.mdx) | AMP10-NO08-5G1-WIFI1-GMSLA-SSD1-RTKH-AIN1-NA | 1 | Central compute, navigation and vehicle control |
| [Sony ISX031 GMSL2 Monocular Camera](../accessories/cameras/gmsl2-camera.mdx) | AMP-1003-196F | 2 | Forward and rear 196° cameras for 360° coverage |
| [Camera Mount / Feed-Through / Shade](../accessories/cameras/camera-mount-feedthrough-shade.mdx) | AMP-1011 | 2 | Sealed camera mounting through the deck or hull |
| [FAKRA Type Z Camera Cables](../accessories/cables-connectors/fakra-z-cables.mdx) | AMP-1007 | 2 | Camera connections to the GMSL2 inputs |
| [7-in-1 Combination Antenna](../accessories/antennas/7in1-antenna.mdx) | AMP-1001-3M | 1 | 5G, Wi-Fi, Bluetooth and RTK GNSS positioning |
| [RTK GNSS Antenna](../accessories/antennas/rtk-gnss-antenna.mdx) | AMP-1002-3M | 1 | Second GNSS antenna for differential heading |
| [M12x to RJ45 Cable](../accessories/cables-connectors/m12-rj45-cable.mdx) | AMP-1006-2M | 1 | Ethernet connection to the marine radar |
| [Main Connector and Crimp Kit](../accessories/cables-connectors/main-connector-crimp-kit.mdx) | AMP-1009 | 1 | Vessel wiring harness |

### Third-Party Components

Third-party components are described by type, so the design can be adapted to different vessel sizes and suppliers. Lemvos can help you narrow down and select suitable components for your application. Contact Lemvos to discuss your requirements.

| Component | Requirement | Qty |
| --- | --- | --- |
| Motor controllers | CANopen electric motor controller | 2 |
| Electric thrusters | Matched to the motor controllers | 2 |
| Marine radar | Ethernet radar with a Linux or ROS 2 driver | 1 |
| Bilge pumps | 12 V DC pump | 2 |
| High-water switches | Float or solid-state level switch | 2 |
| Navigation lights | 12 V LED, port and starboard | 2 |
| Sonar lift actuator | 12 V reversible linear actuator | 1 |
| Sonar lift limit switches | Upper and lower limit switch or proximity sensor | 2 |
| Sonar lift position sensor | 0–10 V position transducer | 1 |
| Multibeam sonar | Multibeam survey sonar | 1 |
| Sonar PC | Dedicated computer running the sonar acquisition software | 1 |
| Emergency stop | Latching external E-STOP, wired to the propulsion inhibit and the AutomatePro E-STOP input | 1 |
| Vessel battery | 48 V nominal, with maximum charge voltage within the AutomatePro input range | 1 |

## Related Documentation

- [System Overview](../system-overview.mdx)
- [Quick Start Guide](../quick-start-guide.mdx)
- [CAN Bus](../manual/connectivity/can-bus.mdx)
- [Ethernet](../manual/connectivity/eth.mdx)
- [GMSL2 Camera](../manual/sensors/gmsl2-camera.mdx)
- [Digital Drive Out](../manual/io/digital-drive-out.mdx)
- [Digital Input](../manual/io/digital-in.mdx)
- [Digital Output](../manual/io/digital-out.mdx)
- [Analog Input](../manual/io/analog-in.mdx)
- [E-STOP](../manual/diagnostics/estop.mdx)
- [GNSS Position](../manual/sensors/gnss/position.mdx)
- [GNSS Heading](../manual/sensors/gnss/heading.mdx)
- [RTK Correction](../manual/sensors/gnss/correction.mdx)
- [5G](../manual/connectivity/5g.mdx)


# --- software-changelog.mdx ---

---
description: What changed in each AutomatePro software release, grouped by area, and what each breaking change breaks.
---

# Software Changelog

Each section is a software release, newest first. [Release Notes](../release-notes.mdx) shows which documentation and hardware versions belong with each release. A box titled Important marks a change that breaks an existing setup and says what breaks.

Find your installed release with `dpkg-query -W automatepro-installer`. The first upgrade from 2.1.0 needs the command in the 3.0.2 section; later upgrades use `sudo automatepro-upgrade`.

## Software 3.0.2 (2026-11-30)

### Installation & Upgrade

:::warning[Important]
The upgrade from 2.1.0 replaces the cellular packages: it removes `automatepro-installer-wwan` and hands the modem to NetworkManager and ModemManager. Cellular drops while the upgrade runs, and so does any SSH or VPN session over cellular. Run the first upgrade detached from your session, as a transient systemd unit that keeps edited configuration files without a prompt, and follow it in the journal. The command installs `automatepro-l4t-patches-r36.5.0` first, so a unit that cannot take the patches stops before cellular changes, and it names the GMSL2 camera package of your camera board. On a unit with the four-camera board, run:

```bash
sudo systemd-run --unit=automatepro-upgrade --collect --setenv=DEBIAN_FRONTEND=noninteractive sh -c 'apt-get update && apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold install automatepro-l4t-patches-r36.5.0 && apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold install automatepro-installer automatepro-gmsl2-quad-$(uname -r)'
```

On a unit with the two-camera board, run:

```bash
sudo systemd-run --unit=automatepro-upgrade --collect --setenv=DEBIAN_FRONTEND=noninteractive sh -c 'apt-get update && apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold install automatepro-l4t-patches-r36.5.0 && apt-get -y -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold install automatepro-installer automatepro-gmsl2-dual-$(uname -r)'
```

Follow the upgrade in the journal:

```bash
journalctl -fu automatepro-upgrade
```

`apt-get upgrade` keeps this release back because it installs one package and removes another. Install `automatepro-installer` by name, as above.
:::

- The new command `automatepro-upgrade` runs every later upgrade detached the same way. `sudo automatepro-upgrade` upgrades every installed package from the AutomatePro repository, the `ros-humble-automatepro-*` packages included, and nothing from the ROS, Ubuntu, or NVIDIA repositories. It follows the journal, and Ctrl+C stops following the journal, not the upgrade. `automatepro-upgrade --status` shows whether an upgrade is running and how the last one ended, and a second upgrade is refused while one runs.

:::warning[Important]
Going back to 2.1.0 is a downgrade that swaps the cellular packages back, so cellular drops the same way, and it removes the GMSL2 package, which does not work with 2.1.0. Run it detached as well:

```bash
sudo systemd-run --unit=automatepro-rollback --collect --setenv=DEBIAN_FRONTEND=noninteractive sh -c 'apt-get update && apt-get -y --allow-downgrades -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold install automatepro-installer=2.1.0 automatepro-installer-wwan=1.2.0 automatepro-installer-connectivity- automatepro-gmsl2-dual-5.15.185-rt-tegra-'
journalctl -fu automatepro-rollback
```

On a unit with the four-camera board, write `automatepro-gmsl2-quad-5.15.185-rt-tegra-` in place of `automatepro-gmsl2-dual-5.15.185-rt-tegra-`.

The downgrade stops both Docker stacks and removes their containers first, so 2.1.0 can create them again. When Docker does not answer, it warns for each stack and names the commands that remove its container. For each stack it stopped whose unit is disabled, it names `sudo systemctl start <unit>`, because 2.1.0 does not start that stack again.

2.1.0 then starts with its default `.env` and parameter files. Your settings stay in `/etc/opt/automatepro`; copy them back by hand before you reboot.

The upgrade back to 3.0.2 carries a restored `/opt/automatepro/.env` and an edited `ntrip_params.yaml` or `spartn_params.yaml` in `/opt/automatepro/config/ros` again, over the values in `/etc/opt/automatepro`. To keep the values in `/etc/opt/automatepro` instead, delete the three files right before that upgrade:

```bash
sudo rm -f /opt/automatepro/.env /opt/automatepro/config/ros/ntrip_params.yaml /opt/automatepro/config/ros/spartn_params.yaml
```
:::

- The installer depends on `automatepro-gmsl2-driver`, which both GMSL2 packages provide: `automatepro-gmsl2-quad-5.15.185-rt-tegra` for the four-camera board and `automatepro-gmsl2-dual-5.15.185-rt-tegra` for the two-camera board. On a device that has neither, apt does not promise which one it picks, so the commands above name the package of the board. A device that has one keeps it, and `sudo automatepro-upgrade` upgrades it.
- The installer recommends `automatepro-l4t-patches-r36.5.0`, the patched camera elements that the cameras use. `apt` installs it with the installer on Jetson Linux R36.5.0. Removing it leaves the installer in place, and the cameras then run on NVIDIA's own elements.
- When the camera element is installed, upgraded, or removed, the installer prints that `sudo systemctl restart automatepro-core-driver.service` loads it, and restarts nothing itself. That restart also stops the cameras, GNSS, and the IMU, so do it when the system is in a safe state.

### Configuration

:::warning[Important]
What belongs to the unit moves to `/etc/opt/automatepro`, and `/opt/automatepro` holds only what the package ships. The default of `/etc/opt/automatepro/<path>` is `/opt/automatepro/defconfig/<path>`. The upgrade moves `/opt/automatepro/config/ros` to `/etc/opt/automatepro/ros` with every file in it, including the files you edited or added, and never overwrites a file already there.
:::

:::warning[Important]
`/opt/automatepro/.env` becomes `/etc/opt/automatepro/automatepro.conf`. The upgrade writes every active value of an edited `.env` into the new file and keeps the edited `.env` as `/opt/automatepro/.env.dpkg-bak` until purge. These keys are not carried: `GMSL2_CAM_TYPE`, `ROS_DRIVER_MANAGER`, `NTRIP_USERNAME`, and `NTRIP_PASSWORD`. A value with a single quote or a trailing backslash is not carried either, and a warning names its key.
:::

:::warning[Important]
The NTRIP and SPARTN logins are the files `ntrip_username`, `ntrip_password`, `spartn_username`, and `spartn_password` in `/etc/opt/automatepro/secrets/`. An empty file means no login. The upgrade moves the NTRIP login from `.env` and the SPARTN login from `spartn_params.yaml`. A login that stays in `.env.dpkg-bak` or in an old copy of `spartn_params.yaml` is warned about at every configure. Set a login by writing it into its files, here the NTRIP login. Type each value and press Enter; the password is not shown as you type it:

```bash
IFS= read -rp 'User name: ' user && printf '%s' "$user" | sudo tee /etc/opt/automatepro/secrets/ntrip_username >/dev/null; unset user
IFS= read -rsp 'Password: ' pw && printf '%s' "$pw" | sudo tee /etc/opt/automatepro/secrets/ntrip_password >/dev/null; unset pw; echo
```

Restart the core driver:

```bash
sudo systemctl restart automatepro-core-driver.service
```
:::

- The ROS parameter files in `/etc/opt/automatepro/ros` and `automatepro.conf` are kept with `ucf`. A file nobody edited takes the new default silently, and an edited file is kept. `ucf` asks only when an edited file's default changed, and an unattended upgrade keeps the edited file. A new default that was not installed is left beside the file with the suffix `.ucf-dist`. `ucfq automatepro-installer` lists the managed files.

:::warning[Important]
The upgrade no longer asks whether to replace the parameter files with the packaged defaults (`automatepro-installer/override_cfg`), and it no longer writes the backup `/opt/automatepro/config.dpkg-old`. `ucf` asks instead, only when an edited file's default changed, and keeps the `.ucf-old` and `.ucf-dist` copies. A backup an earlier release wrote stays until the package is purged.
:::

- `/etc/opt/automatepro/docker-compose-core.override.yaml` and `/etc/opt/automatepro/docker-compose-io-agent.override.yaml` are added to Docker Compose when they exist. The package never ships, creates, or deletes them.
- Only the variables each compose file lists reach a container, and no login reaches the IO Agent.
- `core_driver_bringup_params.yaml` sets a respawn delay and a log level for each driver group, including the RTK correction clients. A kept file without the new keys runs with the same values.

### Network & Cellular

- Cellular connectivity is provided by the `automatepro-installer-connectivity` package, which replaces `automatepro-installer-wwan`. NetworkManager and ModemManager manage the modem instead of a connection service. See the upgrade warning above.

### Cameras

:::warning[Important]
The GMSL2 kernel drivers set the cameras up themselves, load from the device tree through udev, and apply the sensor settings at probe. The scripts `start-gmsl2.sh`, `stop-gmsl2.sh`, `unload-gmsl2.sh`, and `reload-gmsl2.sh`, the units `automatepro-gmsl2.service`, `automatepro-gmsl2-ipc.path`, `automatepro-gmsl2-reactor.service`, and `automatepro-gmsl2-reload.service`, and `/opt/automatepro/ipc` are removed, and the upgrade stops and disables the units. `sudo gmsl2-reset` replaces `systemctl restart automatepro-gmsl2-reload` as the way to reset the cameras by hand. It comes with the GMSL2 package, together with the udev rule that names each camera `/dev/automatepro/gmsl2-cam<N>`. Replace `<N>` with the camera number, 1 to 4.
:::

:::warning[Important]
`GMSL2_CAM_TYPE` and `ROS_DRIVER_MANAGER` are removed, and the driver manager is gone from the core driver. Nothing reads them.
:::

:::warning[Important]
The shipped `camera_params.yaml` has one block for each of four cameras, keyed by the node's full name, `/automatepro_cam<N>_node`, and uses renamed parameters: `supervisor.stall_timeout_s`, `supervisor.cycle_time_s`, `logging.throttle_s`, `sensor.presence_check.timeout_s`, `sensor.frame_rate_hz`, `compression.frame_rate_hz`, `image.qos_*`, and `compression.rtp.*`. `logging.level` is gone, since the core driver launch sets the level. The upgrade renames the blocks of an edited file to the full node names. A parameter it still sets under an old name, one of `compression.rtp.*` included, is ignored, and the driver's default applies. Cameras 3 and 4 exist only on a four-camera board. An edited file gets no blocks for them; the new default beside it, `camera_params.yaml.ucf-dist`, has them. Replace `<N>` with the camera number, 1 to 4.
:::

:::warning[Important]
The shipped `frame_id` values of the cameras are `automatepro_cam1` to `automatepro_cam4` instead of `cam1` to `cam4`. A kept file keeps its `frame_id`.
:::

:::warning[Important]
The `~/disable_camera_inputs` service of the camera nodes, of type `std_srvs/srv/SetBool`, is removed.
:::

:::warning[Important]
`image_raw` is published only while `raw.enable` is `true`, and the shipped file sets it to `false` for every camera. An edited file that does not set `raw.enable` no longer gets `image_raw`.
:::

- Each camera has a stable path, `/dev/automatepro/gmsl2-cam<N>`, and the shipped `sensor.device` uses it. A kept file that names `/dev/video0` or `/dev/video1` keeps them. The stable path follows the camera's port after a camera is set up again, while a `/dev/video` number can change then. Replace `<N>` with the camera number, 1 to 4.
- A camera that is unplugged or loses its link is waited for and starts again by itself when its link is set up again.
- The shipped `compression.bitrate_kbps` is `2000` instead of `5000`, so an unedited `camera_params.yaml` takes the lower H.264 bitrate. A file you edited keeps its own value.
- The core driver container joins the host's `render` group, so a camera that publishes H.264 on a module without a hardware H.264 encoder no longer crashes and restarts every 30 s.
- The shipped file sets `compression.rtp.enable` to `false` and `compression.rtp.ip` to `127.0.0.1`.
- Frame sync of a four-camera board is set in `/etc/modprobe.d/automatepro-gmsl2.conf`; see [GMSL2 Camera](../manual/sensors/gmsl2-camera.mdx#frame-sync-on-the-four-camera-board).

### GNSS & RTK

:::warning[Important]
`rtk_params.yaml` replaces `ntrip_params.yaml` and `spartn_params.yaml`, and `ROS_DRIVER_GNSS_RTK_CORRECTION` in `automatepro.conf` replaces `ROS_DRIVER_GNSS_RTK_CORRECTION_NTRIP` and `ROS_DRIVER_GNSS_RTK_CORRECTION_SPARTN`. The switch starts both correction clients, and `correction_source` in `rtk_params.yaml` picks the active one, `ntrip` or `spartn`. When one old switch is `1`, the upgrade sets `correction_source` to its client; with both on, it picks `ntrip` and prints a warning. An edited old file is saved in `/var/opt/automatepro`, and only the settings changed in it are carried into its client's block of `rtk_params.yaml`. A changed GGA interval, `gga_refresh_interval_s` (NTRIP) or `gga_interval` (SPARTN), is carried under `gga_interval_s`.
:::

:::warning[Important]
The correction clients start by default: `automatepro.conf` ships `ROS_DRIVER_GNSS_RTK_CORRECTION=1`, and `rtk_params.yaml` ships an empty `correction_source`. With both old switches at `0`, their 2.1.0 default, the upgrade keeps these values, so both clients run, stay unconfigured, and report an error until `correction_source` names `ntrip` or `spartn` and that client is configured and activated; see [RTK Correction](../manual/sensors/gnss/correction.mdx#select-the-correction-client).
:::

:::warning[Important]
The SPARTN default is PointPerfect over TLS on port 2102. A SPARTN block carried over by the upgrade keeps `port` and `use_https` only where your 2.1.0 file changed them from the 2.1.0 defaults, port 2101 without TLS; otherwise it takes port 2102 with TLS. When the carried `host` is not PointPerfect, the upgrade names the `port` and `use_https` that the block then sets, which that caster may not serve. Without TLS, the login is sent unencrypted.
:::

:::warning[Important]
The shipped GNSS parameter files are keyed by the node's full name, `/automatepro_gnss_position_node` and `/automatepro_gnss_heading_node`, and their `frame_id` values are `automatepro_gnss_position` and `automatepro_gnss_heading`. A kept file keeps its `frame_id`.
:::

:::warning[Important]
The shipped `gnss_heading_params.yaml` sets `publish.fix_velocity` to `false`, so a unit that takes this file no longer publishes `/sensor/gnss/heading/fix_velocity`.
:::

- The position receiver takes the RTK corrections and passes them to the heading receiver (`subscribe.rtcm`). Both receivers publish `fix`, and only the position receiver publishes `fix_velocity`.
- A heading receiver with a fix and corrections but no heading for 60 s is reset automatically, at most three times in a row with growing waits, and its diagnostic warns after 5 s and reports an error after 60 s without a valid heading. `heading_recovery` in `gnss_heading_params.yaml` sets this.

### IMU

:::warning[Important]
The shipped `imu_params.yaml` is keyed by the node's full name, `/automatepro_imu_driver`, with `frame_id` `automatepro_imu_link` instead of `lm450_imu_link`, and drops `log_level`, which the core driver launch sets. It turns `rotation_vector_stabilized` on. A kept file keeps its own `frame_id`, which then differs from the `automatepro_imu_link` of the robot model.
:::

:::warning[Important]
`/sensor/imu/data` is now published in the AutomatePro frame (z up) instead of the chip frame (z down), because the driver always applies the chip's upside-down mounting. A site that carries the chip flip in `orientation.*` or in the joint of the IMU frame in its robot description gets it twice, and the data reads upside down.
:::

:::warning[Important]
The IMU driver ignores a key it does not declare and logs nothing, so a kept `imu_params.yaml` that still holds old keys runs with no mounting orientation and the default rates. `tare.orientation.enabled`, `roll_deg`, `pitch_deg`, and `yaw_deg` are now `orientation.enabled`, `roll_deg`, `pitch_deg`, and `yaw_deg`. `publish.imu.rate` and `publish.magnetic_field.rate` are now `publish.imu.rate_hz` and `publish.magnetic_field.rate_hz`. `tare.orientation.use_quaternion`, `tare.orientation.qx` to `qw`, and `publish.imu.orientation_offset.*` are removed. Roll and pitch of `orientation` also follow a corrected convention.
:::

:::warning[Important]
The shipped `tare.use_persisted` is `true` instead of `false`. A tare record saved by the earlier driver holds the whole reorientation, heading included, so on a unit with such a record the heading is off by a fixed angle after every restart.
:::

:::warning[Important]
The `ImuAccuracy` message changed: `orientation_heading_accuracy_deg` is removed, leaving `orientation_heading_accuracy_rad`, and the accelerometer, gyroscope, and magnetometer accuracy levels moved to the new `ImuCalibrationStatus` message, published on `/sensor/imu/calibration_status` when `calibration.publish_status` is `true`. Packages built against the earlier `ImuAccuracy` do not match it.
:::

- `/sensor/imu/save_calibration` checks the calibration with the unit at rest before saving it, and refuses one that fails. Set the unit down still before calling it. `calibration.save_unverified` saves anyway, with a warning.
- `/sensor/imu/clear_calibration` deletes the stored calibration and restarts the sensor without one, to start a calibration from scratch.
- `/diagnostics` reports the IMU health at 1 Hz.

### CAN

:::warning[Important]
`automatepro-start-can0.service` is renamed `automatepro-can0.service`, with no old name kept. The systemd unit is bound to the `can0` device, so a late or repeated driver probe applies the settings again, and a device without CAN hardware never starts or fails it. The upgrade keeps it enabled or disabled as it was and moves a drop-in folder `automatepro-start-can0.service.d/` to the new name unless that exists. The old unit keeps `can0` up until the next boot.
:::

### Services & Units

:::warning[Important]
The core driver and IO Agent stacks each run as a Docker Compose project of their own, `automatepro-core-driver` and `automatepro-io-agent`, instead of sharing the project `automatepro`. The container names stay the same, so `docker logs` and `docker exec` work as before.
:::

:::warning[Important]
The systemd units are installed in `/lib/systemd/system` instead of `/etc/systemd/system`, and each unit stays enabled or disabled as it was. A unit file you edited in `/etc/systemd/system` is saved in `/var/opt/automatepro` with a warning, and the edit is not applied. A drop-in made with `sudo systemctl edit <unit>` survives upgrades. A full copy of a unit in `/etc/systemd/system` overrides the packaged unit, including later fixes, until `sudo systemctl revert <unit>` removes it.
:::

:::warning[Important]
`io_controller` is renamed `io-controller`, with no old name kept, and is installed as `/usr/sbin/io-controller` instead of `/usr/local/bin/io_controller`. It refuses to run without root and exits 77; `--help` works for any user. `io-controller flash` and `io-controller install` now exit non-zero when flashing or extracting fails.
:::

:::warning[Important]
The robot model is published on `/automatepro/robot_description` instead of `/robot_description`, and every frame carries the prefix `automatepro_`: `automatepro_world`, `automatepro_base_link`, and `automatepro_imu_link`.
:::

- The new command `automatepro-info` prints the unit's ID, production date, and hardware version from the carrier board EEPROM.
- The hardware version comes from `HW_VER_MAJOR` and `HW_VER_MINOR` set by hand, then the carrier board EEPROM, then `automatepro.conf`. `io-controller` uses 1.1 when none gives one and says so.
- The login message shows the unit's identity, a warning when the hardware version sources disagree or give none, and the installed versions of the installer and the GMSL2 package.
- `automatepro-info`, `io-controller`, and `automatepro-upgrade` print their usage with `--help`, since the units drop manual pages.
- `/run/automatepro/camera` is created at boot for the camera drivers' IPC sockets and mounted into the core driver.
- When Docker does not answer during the upgrade, the package warns for each stack and names the commands that move it to its own project.
- `automatepro-core-driver.service` and `automatepro-io-agent.service` pull a missing image without writing Docker's pull progress into the journal.

## Software 2.1.0 (2026-10-09)

### Configuration

- The respawn delay of each driver group is set in `core_driver_bringup_params.yaml`: camera 30 s, driver manager, GNSS, and IMU 10 s. An upgrade adds the file when it is missing.
- `gnss_position_params.yaml` and `gnss_heading_params.yaml` set `rate: 1.0`, which clears the permanent `Frequency too low.` diagnostic at the receivers' 1 Hz output. An existing configuration keeps its files on upgrade, and with them the diagnostic.
- `/opt/automatepro/.env` is grouped into commented sections. On a system whose `.env` was edited, the upgrade asks whether to keep it. The default keeps it and leaves the new file beside it as `.env.dpkg-dist`.

### GNSS & RTK

- The NTRIP client accepts whole RTCM 3 frames only, refreshes its position on a timer, accepts anonymous casters, and retries with a growing delay. It does not retry after a refused login or an unknown mountpoint.
- The GNSS driver flushes its input at startup and has a command watchdog.
- `ntrip_params.yaml` lists every NTRIP client parameter, including `reconnect_backoff_max_s` (60 s) and `reconnect_backoff_forbidden_max_s` (600 s). `host` and `mountpoint` stay empty until you set a caster.

### IMU

- The IMU covariances are published in every orientation mode, and the magnetic field is in tesla. A geomagnetic rotation vector mode is available.
- `imu_params.yaml` lists the covariance parameters at the driver defaults and turns accelerometer dynamic calibration on, the setting recommended with the game rotation vector.

### CAN

- The `can0` bitrate, bus-off restart delay, and transmit queue length are set with `CAN0_BITRATE`, `CAN0_RESTART_MS`, and `CAN0_TXQUEUELEN` in `/opt/automatepro/.env`, with the defaults 500000, 0, and 1000. A value out of range fails `automatepro-start-can0.service` before `can0` is touched.

### Services & Units

- GNSS and IMU nodes restart after a failure.
- New ROS log size limit: `automatepro-ros-log-monitor.timer` runs 15 minutes after boot and hourly, and removes the oldest ROS logs while the log directory uses more than `AUTOMATEPRO_LOG_MAX_BYTES` (default 2 GiB). It keeps anything a running process has open.
- `automatepro-core-driver.service` creates the ROS log directory before it starts, so the core driver comes up on a system where the directory did not exist yet.
- `automatepro-io-agent.service` allows five starts in 600 s, as the other restarting units do.

## Software 2.0.0 (2026-09-21)

### Installation & Upgrade

:::warning[Important]
Upgrading in place from 1.x is not supported. Purge the package, then install it.
:::

- The package installs the systemd units for the GMSL2 camera rail, the core driver stack, the IO Agent, the Foxglove Bridge, the visualization publishers, and the `can0` interface, the Docker Compose stacks of the containerized drivers, and the default ROS 2 parameter files.
- The units are enabled at install, and a unit you disabled stays disabled across upgrades. Removing the package leaves no unit enabled.

### Configuration

- `/opt/automatepro/.env` is a configuration file kept across upgrades. It sets the ROS domain, the drivers that start, the ROS environment, and the log directory.
- The default ROS 2 parameter files are copied into `/opt/automatepro/config` on first install.
- RTK corrections ship without a caster or credentials.

### Network & Cellular

- Cellular connectivity is provided by `automatepro-installer-wwan`.

### Cameras

- A camera unplugged and reconnected while the stack runs is recovered without a restart.
- Camera bring-up applies the 3 Gbps link as soon as the sensor module programs it, which removes the occasional dead camera after a reload.

### Services & Units

- The robot model and IMU transform publishers run on the host as `automatepro-viz.service`, next to the Foxglove Bridge, so Foxglove Studio draws the AutomatePro model.
- Every unit and container stop is bounded, a normal stop leaves a unit inactive rather than failed, and the IO Agent stops in about a second.

## Software 1.2.0 (2026-04-21)

### Installation & Upgrade

:::warning[Important]
The package is renamed `automatepro-installer`, and it does not replace `automatepro-manager`. Both packages install the same files, so apt refuses to install `automatepro-installer` while `automatepro-manager` is installed.
:::

- The installation also enables and starts `automatepro-gmsl2-ipc.path`, `automatepro-foxglove-bridge.service`, and `automatepro-wwan-manager.service`, and no longer enables or starts `automatepro-ros-utils.service`. A unit that cannot be enabled or started prints a warning instead of failing the installation.

### Configuration

- On a unit that already has `/opt/automatepro/config`, the installation adds each default parameter file that is missing there and leaves the others as they are, unless the configuration files are replaced at the install question.
- `ROS_DRIVER_GNSS_POSITION`, `ROS_DRIVER_GNSS_HEADING`, and `ROS_DRIVER_GNSS_RTK_CORRECTION_SPARTN` each switch their own driver, because the core driver passes them to its launch under the names the launch reads.
- `/opt/automatepro/.env` adds `ROS_DRIVER_MANAGER=1`, which starts the driver manager in the core driver.

### Network & Cellular

- The new `automatepro-wwan-manager.service` runs the Quectel connection manager, `quectel-CM`, installed in `/usr/local/bin`, for IPv4 and IPv6, and restarts it 5 s after it exits.

### Cameras

:::warning[Important]
The shipped `camera_params.yaml` publishes `h264/video` and `h264/calib` best effort instead of reliable, so a subscriber that asks for reliable delivery receives nothing from them.
:::

- A camera whose frames stop is restarted by its driver. When that does not bring it back, the driver manager pauses the other cameras, and `automatepro-gmsl2-ipc.path` and `automatepro-gmsl2-reactor.service` restart `automatepro-gmsl2.service`, which reloads the GMSL2 kernel modules. The cameras then start again. The `watchdog` and `recovery` settings in `camera_params.yaml` set the timing.
- The raw image and the H.264 stream have their own QoS settings in `camera_params.yaml`.
- The calibration of each camera is set under `camera_info` in `camera_params.yaml`: `distortion_model`, `d`, `k`, `r`, and `p`.
- `compression.bitrate` set to `0` derives the H.264 bitrate from the resolution, the frame rate, and `compression.bits_per_pixel`, and `publish_rate` limits how often frames are published.
- The raw image and H.264 messages carry the camera's `frame_id`.

### GNSS & RTK

- The shipped parameter files name the receivers by their `/dev/serial/by-id/` paths instead of `/dev/ttyACM0` and `/dev/ttyACM1`, and the core driver container mounts `/dev/serial/by-id`.
- The shipped `frame_id` of the position receiver is `gnss_position` instead of `gnss_heading`.

### IMU

:::warning[Important]
`/sensor/imu/data` and `/sensor/imu/magnetic_field` are published with the sensor-data QoS, best effort, instead of reliable, so a subscriber that asks for reliable delivery receives nothing from them.
:::

- The IMU driver runs as a lifecycle node.

### Services & Units

- Foxglove Bridge runs on the host as `automatepro-foxglove-bridge.service`, with the settings in `/opt/automatepro/config/ros/foxglove_bridge_launch.xml`, instead of in the `automatepro-ros-utils` container. That container's unit is still installed but not enabled, so the robot model is not published.
- The core driver and IO Agent containers log to the systemd journal, tagged `automatepro-core-driver` and `automatepro-io-agent`, and the core driver keeps its ROS logs on the host in `/home/admin/.ros/log`.

## Software 1.0.0 (2025-10-03)

### Installation & Upgrade

- The software is the `automatepro-manager` package, installed from the Lemvos Cloudsmith registry or from a `.deb` file.
- The installation asks two questions: whether to replace the existing configuration files with the defaults (default no), and the ROS domain ID, from 0 to 254 (default 0), which it writes to `ROS_DOMAIN_ID` and `XRCE_DOMAIN_ID_OVERRIDE` in `/opt/automatepro/.env`.
- The installation enables and starts `automatepro-gmsl2.service`, `automatepro-core-driver.service`, `automatepro-io-agent.service`, and `automatepro-ros-utils.service`, and recommends a reboot.
- Removing the package stops and disables the units. Purging it also deletes `/opt/automatepro`.

### Configuration

- `/opt/automatepro/.env` sets the ROS domain, the GMSL2 camera type (`GMSL2_CAM_TYPE`), and the driver switches (`ROS_DRIVER_*`).
- The default ROS 2 parameter files of the cameras, the GNSS receivers, the IMU, and the NTRIP and SPARTN clients are copied from `/opt/automatepro/defconfig` to `/opt/automatepro/config` at the first installation.

### Services & Units

- `automatepro-gmsl2.service` sets up the two GMSL2 cameras, `/dev/video0` and `/dev/video1`, at boot.
- `automatepro-core-driver.service` runs the camera, GNSS, IMU, and RTK correction drivers in the `automatepro-core-driver` container.
- `automatepro-io-agent.service` resets the IO controller and runs the micro-ROS Agent that connects it, in the `automatepro-io-agent` container.
- `automatepro-ros-utils.service` runs Foxglove Bridge and the robot model publisher in the `automatepro-ros-utils` container.
- `io_controller`, installed in `/usr/local/bin`, flashes and resets the IO controller on hardware versions 1.0 and 1.1.
