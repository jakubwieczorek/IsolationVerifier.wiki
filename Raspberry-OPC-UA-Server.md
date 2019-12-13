# Raspberry OPC UA Server

## Introduction
**OPC UA** (Open Platform Communication, Unified Architecture) is an industrial protocol simplifies communication between devices. It is extensively exploited in a automation industry when **SCADA** (operational panels or HMI) is a client and receives readouts from **PLC** or exactly OPC server, which distributes for example sensor readouts previously wrapped in OPC UA format according to the protocol. The need of OPC UA utility in the project emerged from the need of transferring data between **STM32** microcontroller and **WinCC** **OA** Siemens SCADA, in order to visualize needles readouts in a panel or widget. 

## OPC UA server introduction
OPC UA API is implemented in C++, **Python**, Java and requires operating system where OPC server is running. STM32 is a mictrocontroller not a SoC with embedded Linux, thus it is impossible to deploy the server there. That is why **Raspberry** **PI** **4** is exploited. STM32 is connected to Raspberry PI through a USB. On the side of microcontroller and Nucleo Board, USB is shorted with one of the UARTs. He sends data ones per second, that is average from 20 readouts and current readout (value from 0 - 4095) and they converted values (voltage). On the side of Raspberry PI, OPC UA Server is running, which receives data from microcontroller and wraps them in OPC UA protocol.

## Raspberry OPC UA Server details
In order to allow simple and even very simple project set up, Docker software is utilized. On the Raspberry PI, **Raspbian** OS is flashed, on which **Ubuntu** Docker image is deployed and running as a **docker_opc_server_1** container. There OPC UA Python API is utilized, as a Python script, where ones per second, data from microcontroller are gathered and distributed using OPC UA API structures. 

## How to start
### Docker configuration
Raspbian has to have **docker** and **docker-compose** software installed. As a user, if you would like to set-up an environment, just go to opc/docker and type:

`docker-compose up`

docker-compose engine will read **Dockerfile** and **docker-compose.yml** and perform following actions:
1.  Downloads ubuntu image
2.  Installs **vim**, **telnet**, **wget**, **ping**, **python3** and libraries for OPC UA API
3.  Enables /dev/ttyACM0 virtual device to allow access to the USB socket within container
4.  Opens port 4840 - server running on container port 4840 is exposed and can be access outside container 
5.  Creates volume /fileswap, where files within that folder are automatically synchronized with opc/server folder in git folder outside Docker container. You can edit a file under that directory and it will be synchronized with the one in the container
6.  Copies files necessary to launch a server like Python scripts

During Raspberry restart container is up and running and ready to use. Only python script has to by manually launched.

### Server launch
To start a server type:

`docker exec -it docker_opc_server_1 Python3 /fileswap/src/server.py`  

Server listens on 4840 port. 

## Python OPC UA script:
On the script side class **OpcManager** is created which manages the logic of the application. He creates one namespace named parameters, where 4 nodes are added: ADC_CH1, ADC_CH1_RAW, ADC_CH1_MEAN, ADC_CH1_MEAN_RAW. **Serial** package is utilized to read data from USB port. OpcManager parses data and converts them into desired float and int type. Script is very simple and relatively short around several dozens lines

## Security
Currently security is disabled due to problems on the SCADA side to establish secured connection. Nevertheless certificate and private key is generated under opc/docker/server/fileswap/src/pem directory. 