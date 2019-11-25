# SCADA 
SCADA (Supervisory Control and Data Acquisition), that is a front-end part of a constructed system is written in **WinCC OA** (WinCC Open Architecture) **Siemens** technology (previously called **PVSS**). However not pure WinccOA, but with the help of **JCOP** framework. JCOP (Joint COntrols Project) is a tool, used and developed at CERN by many experiments, with many commonly used templates and so called components, which for example set up an environment by creating necessary managers and connections with PLCs for example for CAEN (High/Low Voltage Power Supply).

## CMS_ECAL_IsolationVerifier component

### Description
For the project purpose new component called **CMS_ECAL_IsolationVerifier** was developed. Like for OPC UA Server launched with the help of Docker, component here simplifies setting up an environment and can be installed quickly using JCOP Installation Tool. Component sets up a configuration for OPC UA Client and have one widget/panel, which visualizes readouts from the sensors. 

### Panel
When a current readout exceeds a threshold of 3V (3.3V is a maximum), warning situation will occur (orange color) it means that a water could get into isolation, what subsequently means isolation brake. But only one readout, which exceeded a limit is not reliable possible problem detection, so more important and interesting value is a mean of 20 readouts. If the mean exceeds 3V threshold, danger situation will occur (red).
![widget](uploads/121d8e9edb8edd0ade0a27bfaabd4ab4/widget.png)

### Installation
To install component:
1.  Copy JCOP installation tool into a project
2.  Install fwCore and restart project
3.  Install CMS_ECAL_IsolationVerifier
4.  Change OPC UA Server IP to the Raspberry's one

Component will automatically proceed following actions:
1.  Installation script will append simulation and OPC UA client drivers with number 30 and start a simulation one. 
2.  JCOP tool will copy and install required DPs (data points) and DPTs (data point types) from component, that is OPC UA Server connection DPs, Subscriptions and Nodes, StmIsolationSensor DPT with 4 datapoints regarding readout, raw readout and the same for mean value.
3.  Post install script will build addresses for StmIsolationSensor DPs and launch OPC UA driver, previously by stopping simulation one. 

### Requirements
Component was tested under Wincc OA 3.16 Patch 15, JCOP 8.4.0 Beta version and Winc OA 3.15 Patch 13, JCOP version 8.1.0.
