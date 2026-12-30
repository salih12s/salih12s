<p align="center"><a href="https://github.com/salih12s">Türkçe</a> &nbsp;·&nbsp; <strong>English</strong></p>

<h1 align="center">Hüseyin Salih Saydam</h1>

<p align="center">
  <strong>Computer Engineer</strong> &nbsp;·&nbsp; Robotics and Full-Stack Development
</p>

<p align="center">
  <a href="https://salihsydm.com/"><strong>Robotics portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/huseyin-salih-saydam/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/salih12s?tab=repositories"><strong>All repositories</strong></a>
</p>

<p align="center">
  <a href="https://github.com/salih12s/SSLift"><img width="32%" src="https://salihsydm.com/images/scenes/sslift.webp" alt="SSLift pallet handler"></a>
  <a href="https://github.com/salih12s/SSDrive"><img width="32%" src="https://salihsydm.com/images/scenes/ssdrive.webp" alt="SSDrive mobile robot"></a>
  <a href="https://salihsydm.com/#ssarm"><img width="32%" src="https://salihsydm.com/images/scenes/ssarm.webp" alt="SSArm robotic arm"></a>
</p>

<h2 align="center">About Me</h2>

I’m a computer engineering graduate from Tarsus University. I work on warehouse robots and build web applications for motorcycle dealerships and repair shops.

**In robotics**, I’m interested in how robots make decisions from sensor data. When SSLift approaches a pallet at an angle, it uses the fork position and approach angle to decide whether to move forward or back up and realign. I simulate this maneuver under different loads and floor conditions.

**As a freelance developer** since October 2025, I’ve built software for the full repair workflow, from opening a work order to deducting parts from inventory. I design the database, API and user interface and maintain the applications after launch.

<h2 align="center">SS Series &nbsp;·&nbsp; Warehouse Robots</h2>

<p align="center">All three projects are in design and simulation. Physical prototype testing is still ahead.</p>

<table>
<tr>
<td width="38%" align="center" valign="middle"><a href="https://github.com/salih12s/SSLift"><img src="https://raw.githubusercontent.com/salih12s/SSLift/main/docs/kosu.webp" width="330" alt="SSLift picks up and places a pallet"></a></td>
<td>

### [SSLift](https://github.com/salih12s/SSLift) · Autonomous pallet handling

A depth camera locates the pallet. If the forks are out of alignment, the robot backs up and tries again. It completed 100 randomized tasks in MuJoCo with a mean placement error of **11 mm**.

[Alignment code](https://github.com/salih12s/SSLift/blob/main/robot/sim/gorev.py#L134-L157) · [Tests and limitations](https://github.com/salih12s/SSLift/blob/main/robot/faz5.md) · [3D overview](https://salihsydm.com/#sslift)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/SSDrive"><img src="https://raw.githubusercontent.com/salih12s/SSDrive/main/docs/onizleme.webp" width="330" alt="SSDrive navigates around an obstacle"></a></td>
<td>

### [SSDrive](https://github.com/salih12s/SSDrive) · Autonomous mobile robot

This ROS 2 robot uses SLAM to map a warehouse and Nav2 to navigate around unexpected obstacles. In two Gazebo runs, one unloaded and one carrying **100 kg**, the maximum final position error was 12 cm.

[Design and tests](https://github.com/salih12s/SSDrive/blob/main/engineering/revg/README.md) · [Navigation test](https://github.com/salih12s/SSDrive/blob/main/tools/navigation/run_headless.sh) · [3D overview](https://salihsydm.com/#ssdrive)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://salihsydm.com/#ssarm"><img src="https://salihsydm.com/images/chapters/ssarm-1.webp" width="330" alt="SSArm grips a crate"></a></td>
<td>

### [SSArm](https://salihsydm.com/#ssarm) · Six-axis robotic arm

The arm transfers crates from a roller conveyor onto SSDrive. Its gripper supports the reinforced rim at four points. The design targets a gross crate weight of **15 kg**.

[3D model and video](https://salihsydm.com/#ssarm)

</td>
</tr>
</table>

<h2 align="center">Industrial Automation</h2>

<table>
<tr>
<td width="38%" align="center" valign="middle"><a href="https://salih12s.github.io/SSFactory/"><img src="https://raw.githubusercontent.com/salih12s/SSFactory/main/assets/plan.svg" width="330" alt="SSFactory · Beverage production line"></a></td>
<td>

### [SSFactory](https://github.com/salih12s/SSFactory) · Beverage production line

The simulation tracks two recipes on a Siemens S7-1500. Production data flows through MQTT into SQLite. The browser replay covers **124 samples** across two work orders.

[Replay production](https://salih12s.github.io/SSFactory/) · [Acceptance test](https://github.com/salih12s/SSFactory/blob/main/KABUL.md)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/SSRoboticCell"><img src="https://raw.githubusercontent.com/salih12s/SSRoboticCell/main/media/station.jpg" width="330" alt="SSRoboticCell · Robotic CNC tending"></a></td>
<td>

### [SSRoboticCell](https://github.com/salih12s/SSRoboticCell) · Robotic CNC tending

An ABB IRB 1200 loads a CNC machine and sorts processed parts by a simulated quality signal. PLC counts are checked against the **30-part** batch log.

[Batch log](https://github.com/salih12s/SSRoboticCell/blob/main/evidence/batch.csv) · [RAPID code](https://github.com/salih12s/SSRoboticCell/blob/main/rapid/PickPlaceControl.modx)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/SSPortal-Industrial-Automation"><img src="https://raw.githubusercontent.com/salih12s/SSPortal-Industrial-Automation/main/Screenshots/01_Main_Runtime.png" width="330" alt="SSPortal · Weight-based sorting"></a></td>
<td>

### [SSPortal](https://github.com/salih12s/SSPortal-Industrial-Automation) · Weight-based sorting

A simulated Siemens S7-1200 line diverts products outside the target weight range. Operators use **WinCC** to adjust limits and monitor counts and alarms.

[Test results](https://github.com/salih12s/SSPortal-Industrial-Automation/blob/main/Documentation/TestResults.md) · [System architecture](https://github.com/salih12s/SSPortal-Industrial-Automation/blob/main/Documentation/SystemArchitecture.md)

</td>
</tr>
</table>

<h2 align="center">Business Applications</h2>

<p align="center">Software for service, inventory and sales management<br><sub>React &nbsp;·&nbsp; TypeScript &nbsp;·&nbsp; Node.js &nbsp;·&nbsp; SQL</sub></p>

<table>
<tr>
<td width="38%" align="center" valign="middle"><a href="https://github.com/salih12s/KaynarMotor"><img src="https://raw.githubusercontent.com/salih12s/KaynarMotor/main/docs/demo/02-servis.gif" width="330" alt="Kaynar Motor service history demo"></a></td>
<td>

### [Kaynar Motor](https://github.com/salih12s/KaynarMotor) · Dealership and service management

Staff manage work orders, spare parts and used motorcycle sales in one dashboard. Customers scan a **QR code** linked to their license plate to view their motorcycle’s service history.

[Source code](https://github.com/salih12s/KaynarMotor) · [Service demo](https://github.com/salih12s/KaynarMotor/blob/main/docs/demo/02-servis.gif) · [Live site](https://kaynarmotor.com.tr)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/DemirkanMotorluAraclar"><img src="https://raw.githubusercontent.com/salih12s/DemirkanMotorluAraclar/main/docs/demo/01-stok-vitrin-senkronu.gif" width="330" alt="Demirkan sales and inventory demo"></a></td>
<td>

### [Demirkan Motorlu Araçlar](https://github.com/salih12s/DemirkanMotorluAraclar) · Sales and online storefront

An accessory sale updates both **inventory and the online storefront**. Staff use the same dashboard to track work orders, customer balances and payments.

[Source code](https://github.com/salih12s/DemirkanMotorluAraclar) · [Inventory demo](https://github.com/salih12s/DemirkanMotorluAraclar/blob/main/docs/demo/01-stok-vitrin-senkronu.gif) · [Live site](https://demirkanmotorluaraclar.com)

</td>
</tr>
<tr>
<td align="center" valign="middle"><a href="https://github.com/salih12s/BayiTeknikServisYonetimi"><img src="https://raw.githubusercontent.com/salih12s/BayiTeknikServisYonetimi/main/docs/screenshots/workshop-tracking.png" width="330" alt="Workshop tracking dashboard"></a></td>
<td>

### [Bayi Teknik Servis](https://github.com/salih12s/BayiTeknikServisYonetimi) · Workshop and field operations

Workshop and service teams see **real-time updates** from intake to delivery. Field technicians attach photos to records, and managers export PDF and Excel reports.

[Source code](https://github.com/salih12s/BayiTeknikServisYonetimi) · [Screenshots](https://github.com/salih12s/BayiTeknikServisYonetimi/tree/main/docs/screenshots) · [System architecture](https://github.com/salih12s/BayiTeknikServisYonetimi#sistem-mimarisi)

</td>
</tr>
</table>

<p align="center"><sub>All demos and screenshots use fictional customer data.</sub></p>

<details>
<summary><strong>More software projects and technologies</strong></summary>

[SSCommerce](https://github.com/salih12s/SSCommerce) · [RotaApp](https://github.com/salih12s/RotaApp)

| Area | Technologies used in my projects |
| --- | --- |
| Industrial automation | Siemens S7-1200, S7-1500, TIA Portal, SCL, LAD, PLCSIM, WinCC, MQTT |
| Robotics | ABB RobotStudio, RAPID, ROS 2, Nav2, SLAM Toolbox, Gazebo, Isaac Sim, MuJoCo |
| Embedded systems | STM32, C/C++, UART, PID, encoder, ros2_control |
| Software development | C#, ASP.NET Core, JavaScript, TypeScript, Python, React, Node.js, REST API |
| Databases | PostgreSQL, MySQL, MariaDB, EF Core, Prisma |
| Development tools | Git, GitHub, Linux, Docker, Cloudflare, Hostinger |

</details>

<h2 align="center">Experience and Education</h2>

- **Freelance Full-Stack Developer** — October 2025 – Present
- **Volta Motor** — IT Intern
- **Codlean Teknoloji** — Frontend Developer Intern
- **Tarsus University** — Computer Engineering

<p align="center">
  I’m open to opportunities in robotics software, industrial automation and full-stack development.<br>
  <a href="https://www.linkedin.com/in/huseyin-salih-saydam/"><strong>Connect with me on LinkedIn.</strong></a>
</p>
