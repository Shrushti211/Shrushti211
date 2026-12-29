<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=260&color=0:0F172A,50:4C1D95,100:0E7490&text=SHRUSHTI%20PANDEY&fontSize=52&fontColor=F8FAFC&fontAlignY=44&animation=fadeIn&stroke=22D3EE&strokeWidth=1&desc=ANALOG%20VLSI%20%7C%20MIXED-SIGNAL%20%7C%20EMBEDDED%20SYSTEMS&descSize=15&descAlignY=66" alt="Shrushti Pandey: Analog VLSI, Mixed-Signal, Embedded Systems"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=3000&pause=900&color=8B5CF6&center=true&vCenter=true&width=750&lines=Exploring+Analog+and+Mixed-Signal+IC+Design.;Understanding+Circuits+at+the+Transistor+Level.;Designing+Digital+Systems+with+Verilog.;Building+Intelligent+Embedded+Systems.;Engineering+Ideas+Into+Working+Systems." alt="Exploring analog and mixed-signal IC design"/>

<br/>

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-22D3EE?style=for-the-badge&labelColor=0F172A)](https://www.linkedin.com/in/shrushti-pandey)
[![GitHub](https://img.shields.io/badge/GITHUB-A78BFA?style=for-the-badge&logo=github&logoColor=white&labelColor=0F172A)](https://github.com/Shrushti211)

<br/>

**[⚡ About](#about)** &nbsp;•&nbsp; **[🚀 Projects](#projects)** &nbsp;•&nbsp; **[🧰 Arsenal](#arsenal)** &nbsp;•&nbsp; **[🔭 Exploring](#exploring)** &nbsp;•&nbsp; **[📊 Activity](#activity)**

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:22D3EE,50:A78BFA,100:FBBF24" alt=""/>

<a id="about"></a>

<h2 align="center">⚡ 01 / ABOUT ME</h2>

I'm an Electronics and Telecommunication Engineering **undergrad** interested in the intersection of **Analog VLSI, Mixed-Signal Design, Embedded Systems and Robotics.**

I enjoy exploring electronic systems from the transistor and circuit level to complete hardware implementations, combining theoretical understanding with practical engineering.

<table>
<tr>
<td width="50%" valign="top">

### 🔬 Analog
Exploring Analog CMOS Design, semiconductor devices and mixed-signal circuits.

</td>
<td width="50%" valign="top">

### 💻 Digital
Working with Verilog, FPGA and digital system design.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚙️ Embedded
Building embedded systems using microcontrollers, sensors and hardware-software integration.

</td>
<td width="50%" valign="top">

### 🤖 Robotics and AI
Interested in robotics, intelligent control systems and AI/ML applications.

</td>
</tr>
</table>

> [!NOTE]
> My goal is to develop a strong understanding of semiconductor circuits and electronic systems while building practical engineering solutions.

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:22D3EE,50:A78BFA,100:FBBF24" alt=""/>

<a id="projects"></a>

<h2 align="center">🚀 02 / SELECTED ENGINEERING PROJECTS</h2>

<p align="center"><i>Click a project to expand it.</i></p>

<details open>
<summary><h3>🦾 01. VAJRAHASTA: AI-Powered Smart Modular Prosthetic Hand</h3></summary>

An intelligent modular prosthetic system combining a tendon-driven mechanical architecture with multimodal AI, adaptive feedback and FPGA-based control.

The system explores the integration of multiple input modalities, sensor feedback and intelligent decision-making to enable responsive and adaptive prosthetic control.

```mermaid
flowchart LR
    A([EMG]) --> D{{Hybrid Decision Engine}}
    B([Computer Vision]) --> D
    C([Voice]) --> D
    D --> E[FPGA Control]
    E --> F[Tendon-Driven Fingers]
    F --> G[Sensor Feedback]
    G --> E
    classDef input fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef core fill:#4C1D95,stroke:#A78BFA,color:#fff
    classDef out fill:#92400E,stroke:#FBBF24,color:#fff
    class A,B,C input
    class D,E core
    class F,G out
```

**Key Engineering Components**

| Component | Details |
|:---|:---|
| 🔩 **Mechanical Architecture** | Tendon-driven finger actuation designed to reduce mechanical complexity, weight and motor requirements. |
| 🧠 **Multimodal AI** | Integration of EMG, computer vision and voice-based control inputs. |
| 🎯 **Hybrid Decision Engine** | A unified decision-making architecture designed to interpret multiple input modalities and coordinate prosthetic actions. |
| ✋ **Adaptive Feedback** | Sensor-based grip force regulation, object interaction monitoring and slip detection. |
| 🔲 **FPGA-Based Control** | Hardware control architecture for coordinating actuation, feedback and safety mechanisms. |
| 🛡️ **Safety Monitoring** | Fault detection, temperature monitoring, grip protection and emergency handling. |

`ROBOTICS` `MULTIMODAL AI` `FPGA` `EMBEDDED SYSTEMS` `SENSOR FUSION`

</details>

<details>
<summary><h3>🪖 02. SMART HELMET: Intelligent Rider Safety and Emergency Communication System</h3></summary>

An embedded rider-safety platform integrating helmet-side sensing, location tracking, GSM communication and a companion mobile application to support emergency detection and response.

Designed to connect real-world sensor inputs with mobile-based monitoring and emergency notifications.

```mermaid
flowchart LR
    A([Alcohol Sensor]) --> M{{STM32 Controller}}
    B([Accelerometer]) --> M
    C([GPS]) --> M
    M --> G[SIM800L GSM]
    G --> N[Emergency Contacts]
    M --> P[Mobile App and Maps]
    classDef input fill:#0E7490,stroke:#22D3EE,color:#fff
    classDef core fill:#4C1D95,stroke:#A78BFA,color:#fff
    classDef out fill:#92400E,stroke:#FBBF24,color:#fff
    class A,B,C input
    class M,G core
    class N,P out
```

**Key Engineering Components**

| Component | Details |
|:---|:---|
| 🧩 **Embedded Controller** | Microcontroller-based system coordinating sensor acquisition and safety-related operations. |
| 🍷 **Alcohol Detection** | Sensor-based monitoring to identify potential alcohol-related riding risks. |
| 💥 **Impact and Motion Detection** | Accelerometer-based monitoring for abnormal movement and accident-related events. |
| 📍 **GPS Integration** | Location tracking to support identification of the rider's location during emergencies. |
| 📡 **GSM Communication** | SIM800L-based communication for sending emergency notifications to registered contacts. |
| 📱 **Mobile Application** | Companion application for communicating system information and presenting rider-related updates. |
| 🗺️ **Location Visualization** | Map integration for displaying location information and supporting emergency awareness. |
| 🔗 **Hardware-Software Integration** | Coordination between embedded sensing, wireless communication and the mobile application. |

`STM32` `GSM`
